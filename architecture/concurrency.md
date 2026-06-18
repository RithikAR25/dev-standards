# Architecture — Concurrency

Optimistic locking, Redis distributed locks, and retry patterns for concurrent data access.

---

## 1. Optimistic Locking with `@Version`

Any entity that multiple users can modify simultaneously must carry a `@Version` field.

```java
// InventoryRecord.java
@Entity
public class InventoryRecord {
    @Id
    private Long id;

    private int quantityAvailable;

    @Version  // ← Hibernate manages this automatically
    private Long version;
}
```

**How it works:** Hibernate appends `AND version = :expectedVersion` to every UPDATE. If another thread committed a change between your read and write, the expected version no longer matches → 0 rows updated → `OptimisticLockException`.

**Retry pattern:**
```java
private static final int MAX_RETRY = 3;

public void reserveInventory(Long variantId, int qty) {
    for (int attempt = 1; attempt <= MAX_RETRY; attempt++) {
        try {
            int updated = inventoryRepository.adjustQuantityWithOptimisticLock(variantId, qty, expectedVersion);
            if (updated == 0) {
                throw new ConflictException("Inventory update conflict — item may be out of stock.");
            }
            return; // ← success
        } catch (OptimisticLockException e) {
            if (attempt == MAX_RETRY) {
                throw new ConflictException("Unable to reserve inventory after " + MAX_RETRY + " attempts.");
            }
            log.warn("Optimistic lock conflict on attempt {} for variant: {}", attempt, variantId);
        }
    }
}
```

**Always `@Modifying(clearAutomatically = true)` on bulk UPDATE queries** — see `backend/persistence.md` for why this is critical to optimistic lock correctness.

---

## 2. Redis Distributed Locks (SETNX Pattern)

Use Redis locks when you need to prevent race conditions across multiple concurrent requests that cannot be resolved by optimistic locking alone — e.g. double-checkout of the last item.

### Lock Pattern

```java
// Key convention: lock:{resource-type}:{resource-id}
String lockKey = "lock:checkout:" + variantId;
String lockValue = UUID.randomUUID().toString(); // unique per lock-holder
Duration lockTtl = Duration.ofSeconds(10);       // always bounded TTL

Boolean acquired = redisTemplate.opsForValue()
    .setIfAbsent(lockKey, lockValue, lockTtl);   // SETNX + TTL in one atomic call

if (!Boolean.TRUE.equals(acquired)) {
    throw new ConflictException("Another request is processing this item. Please try again.");
}

try {
    // ← critical section: safe from concurrent access
    processCheckout(variantId);
} finally {
    // Release the lock — only if WE still hold it (prevent releasing another thread's lock)
    if (lockValue.equals(redisTemplate.opsForValue().get(lockKey))) {
        redisTemplate.delete(lockKey);
    }
}
```

### Rules

| Rule | Reason |
|---|---|
| Always set a bounded TTL | A crashed thread without TTL = permanent deadlock |
| Use a unique `lockValue` per acquisition | Prevents Thread A from releasing Thread B's lock |
| Check `lockValue` before deleting | Between `get` and `delete`, another thread may have acquired a new lock |
| SETNX + TTL must be **one atomic call** | Separate `SET` then `EXPIRE` creates a window where the lock exists without a TTL |

### Key Naming Convention

```
lock:{resource-type}:{identifier}

Examples:
  lock:checkout:variant:42
  lock:order:payment:99
  lock:user:profile-update:17
```

---

## 3. When to Use Which

| Scenario | Mechanism | Why |
|---|---|---|
| Two users update the same entity (e.g. admin edits same product) | `@Version` optimistic lock | Lightweight, DB-level, no external dependency |
| Two users buy the last item simultaneously | Redis SETNX + optimistic lock | Need to prevent double-reservation before the DB write |
| Bulk status update across many rows | `@Modifying(clearAutomatically=true)` JPQL | Single UPDATE touching many rows — optimistic lock impractical |
| High-throughput idempotent operations | Redis lock with short TTL | Prevent duplicate processing without DB overhead |

---

## 4. `@Modifying(clearAutomatically = true)` — The Required Pattern

Every bulk JPQL UPDATE must have `clearAutomatically = true` on `@Modifying`:

```java
@Modifying(clearAutomatically = true)   // ← clears Hibernate 1st-level cache after bulk update
@Query("UPDATE InventoryRecord i " +
       "SET i.quantityAvailable = i.quantityAvailable - :delta, " +
           "i.version = i.version + 1 " +
       "WHERE i.variantId = :variantId " +
         "AND i.version = :expectedVersion " +
         "AND i.quantityAvailable - :delta >= 0")
int adjustQuantityWithOptimisticLock(
    @Param("variantId") Long variantId,
    @Param("delta") int delta,
    @Param("expectedVersion") Long expectedVersion
);
```

Without `clearAutomatically = true`, Hibernate's first-level cache returns the pre-update entity on subsequent reads within the same `@Transactional` method. The version field appears unchanged, causing optimistic lock retries to always fail with 0 rows updated → eternal `409 Conflict` loop.
