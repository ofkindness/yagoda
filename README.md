# Yagoda

**Yagoda (Ягода — "berry" in Russian)** is a TypeScript-first logging library that makes the trade-off between performance and guarantees explicit at the API level.

No ambiguous return types. No hidden Promises. Just clear, type-safe methods for every use case.

---

## Core Design Philosophy

Separate APIs for separate concerns:

```ts
// 🚀 Fast, fire-and-forget logging (returns void)
logger.info('User logged in', { userId: 123 });

// ✅ Acknowledged, awaitable logging (returns Promise<void>)
await logger.infoAck('Payment processed', { amount: 99.95 });

// 📦 Fluent modifier
await logger.ack().info('Payment processed', { amount: 99.95 });
```

---

## Key Features

### 1. Dual API — Clear Type Signatures

```ts
interface YagodaLogger {
  info(message: string, meta?: Record<string, unknown>): void;
  error(message: string, meta?: Record<string, unknown>): void;
  debug(message: string, meta?: Record<string, unknown>): void;
  warn(message: string, meta?: Record<string, unknown>): void;

  infoAck(message: string, meta?: Record<string, unknown>): Promise<void>;
  errorAck(message: string, meta?: Record<string, unknown>): Promise<void>;
  debugAck(message: string, meta?: Record<string, unknown>): Promise<void>;
  warnAck(message: string, meta?: Record<string, unknown>): Promise<void>;

  ack(): AckYagodaLogger;
  flush(): Promise<void>;
}
```

---

### 2. Type-Safe Async Metadata

```ts
import { lazy } from 'yagoda';

await logger.debugAck('User context', {
  user: lazy(async () => await fetchUserFromDB(userId)),
  permissions: lazy(async () => await computePermissions(userId)),
  recentOrders: lazy(() => expensiveOrderQuery())
});
```

---

### 3. Smart Flush Control

```ts
await logger.flush();

const pending = await logger.hasPendingLogs();
if (pending) {
  await logger.flush();
}
```

---

### 4. Serverless Ready

```ts
await logger.infoAck('Handler completed successfully', { result });
await logger.flush();
```

---

### 5. Child Loggers

```ts
const childLogger = logger.child({
  requestId: crypto.randomUUID(),
  userId: 123
});

await childLogger.infoAck('Payment authorized');
```

---

### 6. Transport System

```ts
class RedisTransport extends Transport {
  log(info: LogInfo): void {
    this.redis.rpush(this.key, JSON.stringify(info));
  }

  async logAck(info: LogInfo): Promise<void> {
    await this.redis.rpush(this.key, JSON.stringify(info));
  }
}
```

---

### 7. Format System

```ts
const logger = createYagoda({
  format: format.combine(
    format.timestamp(),
    format.printf(({ level, message }) => `${level}: ${message}`)
  )
});
```

---

### 8. Performance Profiling

```ts
const profile = logger.profile('db-query');
await db.query('SELECT * FROM users');
await profile.done();
```

---

### 9. Testing Support

```ts
await logger.errorAck('Critical failure');
```

---

### 10. Conditional Logging

```ts
if (logger.isLevelEnabled('debug')) {
  logger.debug('Detailed metrics');
}
```

---

## Installation

```bash
npm install yagoda
```

```ts
import { createYagoda } from 'yagoda';
import { ConsoleTransport } from 'yagoda/transports';
```

---

## Why "Yagoda"?

Yagoda (Ягода) means *berry* in Russian — small, sweet, and packed with goodness.

Just like this logger: small footprint, clean API, and packed with TypeScript power.

