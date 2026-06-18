# Backend Standards — Persistence

JPA rules, transaction management, optimistic locking, and the transactional outbox pattern.

---

## 1. No Raw SQL

All database queries go through Spring Data JPA method signatures or parameterized `@Query` JPQL. Never write raw SQL strings in code.

```java
// ✅ JPA method signature
Optional<Order> findByIdAndUserId(Long id, Long userId);

// ✅ JPQL @Query — parameterized, safe
@Query("SELECT o FROM Order o WHERE (:status IS NULL OR o.status = :status)")
Page<Order> findAllByStatusFilter(@Param("status") OrderStatus status, Pageable pageable);

// ✗ Raw SQL — SQL injection risk + bypasses JPA abstraction
@Query(value = "SELECT * FROM orders WHERE user_id = " + userId, nativeQuery = true)
```

---

## 2. Transaction Management

```java
// ✅ Mutations — @Transactional
@Transactional
public OrderDetailResponse checkout(Long userId, CheckoutRequest request) { ... }

// ✅ Reads — @Transactional(readOnly = true)
// Tells Hibernate to skip dirty-checking. Improves performance.
@Transactional(readOnly = true)
public Page<ProductResponse> listProducts(Pageable pageable) { ... }
```

### The External HTTP Rule (CRITICAL)

**Never** call external HTTP services (Cloudinary, Razorpay, SendGrid, Elasticsearch) inside a `@Transactional` boundary.

```java
// ✗ WRONG — DB connection held open during Cloudinary HTTP call
@Transactional
public ImageResponse uploadImage(MultipartFile file) {
    cloudinaryService.upload(file); // ← HTTP call inside transaction!
    imageRepository.save(image);
    return toResponse(image);
}

// ✅ CORRECT — upload outside transaction, save inside
public ImageResponse uploadImage(MultipartFile file) {
    CloudinaryResult result = cloudinaryService.upload(file); // ← outside @Transactional
    return saveImageRecord(result); // ← this method is @Transactional
}

@Transactional
private ImageResponse saveImageRecord(CloudinaryResult result) {
    imageRepository.save(image);
    return toResponse(image);
}
```

**Why:** Holding a DB connection open during a multi-second HTTP call exhausts the connection pool under load. In production, this causes cascading failures.

---

## 3. The `@Modifying(clearAutomatically = true)` Rule

**All bulk UPDATE queries must have `clearAutomatically = true`.**

```java
// ✅ Correct
@Modifying(clearAutomatically = true)
@Query("UPDATE InventoryRecord i SET i.quantityAvailable = i.quantityAvailable - :delta, " +
       "i.version = i.version + 1 " +
       "WHERE i.variantId = :variantId AND i.version = :expectedVersion " +
       "AND i.quantityAvailable - :delta >= 0")
int adjustQuantityWithOptimisticLock(...);

// ✗ Without clearAutomatically — causes silent bugs
@Modifying
@Query("UPDATE InventoryRecord ...")
int adjustQuantityWithOptimisticLock(...);
```

**Why:** After a bulk JPQL UPDATE, Hibernate's first-level entity cache still holds the pre-update entity with the old `@Version` value. Any subsequent `findById()` in the same `@Transactional` boundary returns the stale entity. The optimistic lock `WHERE version = :expectedVersion` never matches → 0 rows updated on every retry → `409 Conflict` on every checkout. `clearAutomatically = true` flushes and evicts the cache after the bulk update, forcing a fresh DB read on next access.

---

## 4. `saveAndFlush()` vs `save()`

Use `saveAndFlush()` when the **same method** needs to read back generated values after the save.

```java
// ✅ saveAndFlush() — forces immediate DB round-trip
// @Id, @CreationTimestamp, @UpdateTimestamp, cascade child @Ids are all populated
Order savedOrder = orderRepository.saveAndFlush(order);
return toDetailResponse(savedOrder); // savedOrder.getId() is not null

// ✗ save() — values may not be populated until the transaction flushes naturally
Order savedOrder = orderRepository.save(order);
return toDetailResponse(savedOrder); // savedOrder.getId() may be null!
```

---

## 5. Bidirectional Relationship Wiring

Wire both sides of a bidirectional relationship **before** calling `save()`.

```java
// ✅ Correct — both sides wired before save
ProductVariant variant = new ProductVariant();
InventoryRecord inventory = new InventoryRecord();

variant.setInventoryRecord(inventory);   // parent → child
inventory.setVariant(variant);           // child → parent ← CRITICAL

variantRepository.save(variant); // CascadeType.ALL inserts both atomically

// ✗ Wrong — missing child → parent reference
variant.setInventoryRecord(inventory);
// inventory.setVariant(variant);  ← missing!
variantRepository.save(variant);  // TransientPropertyValueException
```

---

## 6. Optimistic Locking

Any entity subject to concurrent modification must carry `@Version`.

```java
@Entity
public class InventoryRecord {
    @Id
    private Long id;

    private int quantityAvailable;

    @Version  // ← Hibernate manages this. Concurrent updates will fail with OptimisticLockException.
    private Long version;
}
```

**Retry pattern:** Catch the optimistic lock exception, re-read the entity, and retry. Maximum 3 attempts before throwing `409 Conflict`.

---

## 7. Data Snapshots (Order Immutability)

When persisting orders, snapshot all variable data at the moment of checkout. Never reference live catalog data from historical orders.

```java
// OrderItem fields — captured at checkout time, immutable forever
String skuSnapshot;
String productNameSnapshot;
String variantLabelSnapshot;       // e.g. "Black / M"
String primaryImageUrlSnapshot;
BigDecimal unitPriceSnapshot;      // ← the price the user actually paid
```

**Price snapshot rule:** `unitPriceSnapshot` is written once at checkout and never updated — not even by admin. A future price change on the product must not retroactively alter the historical order. All refund calculations use the snapshot price, not the live price.

---

## 8. Transactional Outbox Pattern

For durable event delivery (e.g. Elasticsearch index sync), use the transactional outbox pattern instead of firing events directly:

1. Write an `outbox` record in the **same MySQL transaction** as the business write
2. A `@Scheduled` poller reads `PENDING` outbox records every N seconds
3. Poller processes each record (e.g. upserts to Elasticsearch), marks it `DONE`

**Why:** If the app crashes after the product write but before the event fires, the outbox record survives in MySQL and will be processed on next startup. Direct `ApplicationEvent` publishing does not survive crashes.
