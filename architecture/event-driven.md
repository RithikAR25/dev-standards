# Architecture — Event-Driven Async

Spring ApplicationEvent, `@Async` listeners, and the transactional outbox pattern.

---

## 1. Why Event-Driven?

Side effects of a business operation (sending emails, updating search indexes, pushing notifications) must not block the HTTP response thread. They also must not be coupled directly to the business logic.

```java
// ✗ Wrong — OrderService is coupled to 3 external systems, blocks the thread
@Transactional
public OrderResponse placeOrder(...) {
    Order order = createOrderRecord(...);
    emailService.sendConfirmation(order);      // ← blocks thread (SMTP)
    searchIndexService.updateAvailability(..); // ← blocks thread (Elasticsearch HTTP)
    notificationService.push(order);           // ← blocks thread (push API)
    return toResponse(order);
}

// ✅ Correct — OrderService publishes one event, side effects handle themselves
@Transactional
public OrderResponse placeOrder(...) {
    Order order = createOrderRecord(...);
    eventPublisher.publishEvent(new OrderPlacedEvent(order.getId(), order.getUserId()));
    return toResponse(order); // ← returns immediately
}
```

---

## 2. Spring ApplicationEvent

### Publishing

```java
// OrderPlacedEvent.java (in orders/event/)
public record OrderPlacedEvent(Long orderId, Long userId) {}

// OrderService.java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final ApplicationEventPublisher eventPublisher;

    @Transactional
    public OrderResponse placeOrder(...) {
        Order order = ...;
        eventPublisher.publishEvent(new OrderPlacedEvent(order.getId(), order.getUserId()));
        return toResponse(order);
    }
}
```

### Handling (Async)

```java
// OrderEventListener.java (in notification/ or a dedicated listener class)
@Component
@RequiredArgsConstructor
@Slf4j
public class OrderEventListener {
    private final EmailService emailService;

    @Async                          // ← runs in a separate thread from the thread pool
    @EventListener                  // ← Spring calls this when OrderPlacedEvent is published
    @TransactionalEventListener(    // ← fires AFTER the publishing transaction commits
        phase = TransactionPhase.AFTER_COMMIT
    )
    public void onOrderPlaced(OrderPlacedEvent event) {
        try {
            emailService.sendOrderConfirmation(event.orderId());
            log.info("Order confirmation email sent for order: {}", event.orderId());
        } catch (Exception e) {
            log.error("Failed to send order confirmation for order: {}", event.orderId(), e);
            // Do not rethrow — listener failures must not affect the caller
        }
    }
}
```

**Why `@TransactionalEventListener` with `AFTER_COMMIT`:** If the publisher's transaction rolls back, the event should not fire. `@EventListener` alone fires during the transaction, before commit — the order may not be in the DB yet when the listener runs.

---

## 3. `@Async` Configuration

```java
// Main application class
@SpringBootApplication
@EnableAsync   // ← required for @Async to work
public class Application { ... }
```

**Rules:**
- `@EnableAsync` goes on the main application class only
- `@Async` listeners must be in a **separate `@Component`** from the publisher — Spring creates the proxy on the component, not the method, so `@Async` on a method in the same class as the publisher is silently ignored
- Wrap listener bodies in try/catch — a listener failure must never propagate to the caller

---

## 4. Transactional Outbox Pattern

Use the outbox pattern when the side effect **must not be lost**, even if the app crashes.

### When to use it
- Syncing data to Elasticsearch (crash → ES goes out of sync)
- Sending durable notifications (crash → notification never sent)
- Triggering external systems that cannot replay (payment callbacks)

### How it works

```
Step 1: Business write + outbox record — one atomic MySQL transaction

@Transactional
public void updateProduct(Long id, UpdateRequest request) {
    Product product = ...;
    product.setName(request.name());
    productRepository.saveAndFlush(product);

    // Write outbox record in the SAME transaction
    SearchOutboxRecord outbox = new SearchOutboxRecord();
    outbox.setEntityType("PRODUCT");
    outbox.setEntityId(id);
    outbox.setOperation("UPSERT");
    outbox.setStatus(OutboxStatus.PENDING);
    outboxRepository.save(outbox);
}

Step 2: @Scheduled poller reads and processes PENDING records

@Scheduled(fixedDelay = 5000) // every 5 seconds
public void processOutbox() {
    List<SearchOutboxRecord> pending = outboxRepository.findByStatus(OutboxStatus.PENDING);
    for (SearchOutboxRecord record : pending) {
        try {
            searchIndexService.process(record);
            record.setStatus(OutboxStatus.DONE);
        } catch (Exception e) {
            record.setStatus(OutboxStatus.FAILED);
            log.error("Outbox processing failed for record: {}", record.getId(), e);
        }
        outboxRepository.save(record);
    }
}
```

### Resilience rules
- All Elasticsearch/external calls in the outbox poller are wrapped in try/catch — one failure must not stop processing of subsequent records
- `FAILED` records are retried on the next poll cycle, up to a max retry count
- ES sync failures fall back gracefully — the MySQL source of truth is always authoritative
