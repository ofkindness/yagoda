# Yagoda

**Yagoda (Ягода, "berry" in Russian)** is a TypeScript-first logging library that makes the trade-off between speed and delivery guarantees explicit at every call site.

Most log lines can be fire-and-forget. A few must be confirmed before the code moves on: the line that says a user is about to be deleted, or the last line before a function freezes. Yagoda gives both kinds of line the same API and says, in the type signature, which one you are using.

> **Status: design proposal.** Nothing is published yet. This README describes the intended API so it can be reviewed before implementation. What v1 leaves out is listed under [Scope of v1](#scope-of-v1).

---

## At a glance

```ts
import { createYagoda } from 'yagoda';
import { consoleTransport } from 'yagoda/console';

const logger = createYagoda({ transports: [consoleTransport()] });

// Fire-and-forget: returns void, never throws, never blocks.
logger.info('User logged in', { userId: 123 });

// Acknowledged: returns Promise<AckResult>, resolves once the transports
// have confirmed the record.
const intent = await logger.ack().info('Deleting user', { userId: 123 });
if (!intent.ok) {
  throw new Error('Audit log unavailable, nothing was deleted');
}
await deleteUser(123);
```

There is one way to log and one way to ask for confirmation: `logger.ack()`. It works with every level, on child loggers, and takes options.

### When to ack

- **Before an irreversible action.** Record the intent, then act. If the ack fails, you can still refuse to go on. This is where an ack changes what the code does.
- **Before the process goes away.** A serverless handler or a script about to exit. One `flush()` usually does this better than an ack on every line; see [Serverless and shutdown](#serverless-and-shutdown).
- **Rarely after the fact.** Once the payment is captured, a failed ack can only tell you the line is in doubt. The `onError` hook tells you the same for less.

### What an ack is not

- **Not exactly-once.** A transport that retries can deliver a record twice, and a `timeout` means the outcome is unknown. Every record carries an `id` so the receiver can drop duplicates.
- **Not a transaction.** The record and your own write are not atomic: a crash between the ack and the action leaves an intent with no action. A record that must be atomic with your data belongs in your database, in the same transaction.
- **Not persistent until it resolves.** The buffer is in memory.

---

## The ack contract

This is the part that makes Yagoda different, so it is defined precisely.

### Guarantee levels

Every transport declares the strongest guarantee it can confirm:

| Level | An ack means | Typical transports |
|---|---|---|
| `written` | The record was handed to the OS (the `write` callback fired). | console, stdout, file |
| `durable` | The record was flushed to stable storage (`fsync`). | file |
| `delivered` | The remote side confirmed receipt. | HTTP, Redis, Loki, OTLP |

`logger.ack()` waits for each transport's own guarantee. `logger.ack({ level })` asks every transport for that level instead:

- A transport whose own guarantee is weaker reports an `unsupported` failure instead of silently confirming less.
- A level below a transport's own lets it do less: `ack({ level: 'written' })` skips the `fsync` on a file.

A successful result carries `level`, the weakest level confirmed across the transports, so the code can tell `written` on a developer's console from `delivered` in production.

### Rules

1. **Ack is a barrier.** When an ack settles, no record the same root logger accepted before it is still pending on the transports the ack covers: each one was written, failed or dropped. Order is preserved per transport.
2. **An ack reports its own record.** Earlier records that failed or were dropped do not change the result. They go to `onError` and `stats()`.
3. **All transports must confirm.** With several transports, the ack resolves when each has confirmed or failed. Failures are listed per transport. `{ transports: ['audit'] }` limits the ack to the named transports; the record still goes to all of them. A name that matches no transport is an `unsupported` failure.
4. **Acks resolve; they do not reject.** Logging must never turn a successful operation into a failed one. The Promise resolves to an `AckResult`. Pass `{ throwOnFailure: true }` to get a rejected `YagodaAckError` instead.
5. **Acks time out; writes carry on.** The default timeout is 5 seconds; set `{ timeout }` per call or per logger. A timeout settles only that caller's promise, with the reason `timeout`, and means the outcome is unknown: the write is shared with other records, so it continues and the record may still arrive. The write itself is aborted only by the transport's `writeTimeoutMs` or by `close()`.
6. **Unavailable transports fail fast.** A transport that fails 5 writes in a row is marked unavailable. Acks that cover it get an `unavailable` failure at once instead of waiting out the timeout, so a dead log backend does not add seconds to every request. Records still queue for it, it keeps trying, and the first successful write makes it available again.
7. **Disabled levels resolve immediately.** `await logger.ack().debug(...)` with debug disabled resolves to `{ ok: true, skipped: true }` without touching any transport.

```ts
type Guarantee = 'written' | 'durable' | 'delivered';

type AckResult =
  | { ok: true; skipped: false; level: Guarantee }
  | { ok: true; skipped: true }
  | { ok: false; failures: TransportFailure[] };

interface TransportFailure {
  transport: string;
  reason: 'error' | 'timeout' | 'unsupported' | 'unavailable' | 'overflow' | 'closed';
  error?: unknown;
}

interface AckOptions {
  level?: Guarantee;
  transports?: string[];     // transport names, default: all
  timeout?: number;          // milliseconds, default 5000
  throwOnFailure?: boolean;  // default false
}
```

`flush()` and `close()` are acks without a record: they follow the same rules and report the writes they waited for. Failures from before the call are in `stats()`.

### Batching

Each transport has one write in flight at a time, which is what keeps records in order. An ack does not wait for `maxDelayMs`: it sends the pending batch on the next tick, and acks that arrive while a write is in flight share the next one. So 50 concurrent `ack()` calls share one write, and the cost of an ack is waiting, not an extra write per line.

### A dedicated audit logger

The object `ack()` returns can be kept and reused:

```ts
const audit = logger.ack({ transports: ['audit'], level: 'delivered', throwOnFailure: true });

await audit.info('Deleting user', { userId });
await deleteUser(userId);
```

---

## API

```ts
type Level = 'trace' | 'debug' | 'info' | 'warn' | 'error' | 'fatal';

// Call-site metadata: every field optional, any value may be lazy().
type Meta<M> = { [K in keyof M]?: M[K] | Lazy<M[K]> };

interface LogMethod<M, R> {
  (message: string, meta?: Meta<M>): R;
  (error: unknown, message?: string, meta?: Meta<M>): R;
}

interface Logger<M extends object = Record<string, unknown>> {
  trace: LogMethod<M, void>;
  debug: LogMethod<M, void>;
  info: LogMethod<M, void>;
  warn: LogMethod<M, void>;
  error: LogMethod<M, void>;
  fatal: LogMethod<M, void>;

  ack(options?: AckOptions): AckLogger<M>;
  child<C extends object = {}>(bindings: Partial<M & NoInfer<C>>): Logger<M & C>;
  isLevelEnabled(level: Level): boolean;
  startTimer(name: string, meta?: Meta<M>): Timer<M, void>;

  flush(options?: AckOptions): Promise<AckResult>;
  close(options?: AckOptions): Promise<AckResult>;
  stats(): Record<string, TransportStats>; // keyed by transport name
}

interface AckLogger<M extends object> {
  trace: LogMethod<M, Promise<AckResult>>;
  debug: LogMethod<M, Promise<AckResult>>;
  info: LogMethod<M, Promise<AckResult>>;
  warn: LogMethod<M, Promise<AckResult>>;
  error: LogMethod<M, Promise<AckResult>>;
  fatal: LogMethod<M, Promise<AckResult>>;
  startTimer(name: string, meta?: Meta<M>): Timer<M, Promise<AckResult>>;
}

interface Timer<M, R> {
  done(meta?: Meta<M>): R;                  // logs at info
  fail(error: unknown, meta?: Meta<M>): R;  // logs at error
}

interface TransportStats {
  pending: number;     // records queued or in flight
  dropped: number;     // records dropped by the overflow policy
  failed: number;      // records in writes that failed
  available: boolean;  // false while the transport fails fast
}
```

Child loggers share their root's transports and queues, so `flush()`, `close()` and the ack barrier on any of them cover the whole tree.

### Options

```ts
interface YagodaOptions<M extends object = Record<string, unknown>> {
  transports: Transport[];                      // names must be unique
  level?: Level;                                // minimum level, default 'info'
  context?: () => Partial<M> | undefined;       // merged into every record
  redact?: string[];                            // paths to mask
  onError?: (failure: TransportFailure) => void;
  buffer?: Partial<BufferOptions>;
  ack?: Pick<AckOptions, 'level' | 'timeout'>;  // defaults for ack(), flush(), close()
  handleSignals?: boolean;                      // default false
  handleCrashes?: boolean;                      // default false
  clock?: () => Date;
}

interface BufferOptions {
  maxRecords: number;      // per transport, default 10_000
  maxBytes: number;        // per transport, default 16 MiB
  overflow: 'drop-newest' | 'drop-oldest';
  maxPendingAcks: number;  // default 1_000
}
```

---

## Records

A record is what every transport and every `format` function receives.

```ts
interface LogRecord<M extends object = Record<string, unknown>> {
  id: string;           // unique: a per-process prefix plus a sequence number
  time: Date;
  level: Level;
  message: string;
  meta: Partial<M>;     // bindings, then context, then call-site metadata; later wins
  error?: unknown;      // a SerializedError, or the value itself if it was not an Error
  durationMs?: number;  // set by timers
}
```

The record is built at the call, not when the batch is sent. Metadata is copied, `lazy()` values are computed, errors are serialized and `redact` paths are masked. Changing an object after logging it does not change the log.

The copy is JSON-safe, so `JSON.stringify(record)` never throws in a transport:

- `BigInt` becomes a string.
- Circular references become `'[Circular]'`.
- Functions and symbols are left out.
- Nesting stops at a depth limit.

The same pass measures the record's approximate size, which is what `buffer.maxBytes` counts.

---

## Typed metadata

Metadata is `Record<string, unknown>` by default. Give the logger a shape to get it checked:

```ts
interface AppMeta {
  requestId: string;
  userId: number;
  amount: number;
}

const logger = createYagoda<AppMeta>({ transports: [consoleTransport()] });

const requestLogger = logger.child({ requestId: crypto.randomUUID() });
requestLogger.info('Payment authorized', { amount: 99.95 });   // ok
requestLogger.info('Payment authorized', { amout: 99.95 });    // type error: unknown field
requestLogger.info('Payment authorized', { amount: '99.95' }); // type error: wrong type
```

The shape lists the fields a record may carry and their types. Every field is optional at a call site, because bindings and the context hook supply some of them at run time. Yagoda checks names and types, not presence.

A child logger can add fields of its own. Name them explicitly, so a typo in a binding is still an error:

```ts
const orderLogger = requestLogger.child<{ orderId: string }>({ orderId: order.id });
orderLogger.info('Order shipped', { amount: 20 });
```

---

## Lazy metadata

Wrap expensive values in `lazy()`. They are computed only if the level is enabled, once, at call time, so timestamps and ordering stay correct. A lazy value is typed like the field it fills.

```ts
import { lazy } from 'yagoda';

logger.debug('Cart state', {
  items: lazy(() => cart.items.map(summarize)),
});
```

`lazy()` is synchronous on purpose. An async value would delay the record behind later ones, make the logger run database queries, and leave open which time the record carries. Resolve async data yourself and log the result.

---

## Context

Fields that belong to the current request, such as a request ID or a trace ID, come from a hook instead of a child logger passed through every function:

```ts
import { AsyncLocalStorage } from 'node:async_hooks';

const requestContext = new AsyncLocalStorage<{ requestId: string }>();

const logger = createYagoda<AppMeta>({
  transports: [consoleTransport()],
  context: () => requestContext.getStore(),
});

requestContext.run({ requestId: crypto.randomUUID() }, () => handle(request));
// Every record logged inside handle() carries requestId.
```

The hook runs on every enabled call, so keep it cheap. The core never imports `node:async_hooks`: you bring the storage, and the same hook can return OpenTelemetry trace and span IDs.

---

## Redaction

```ts
createYagoda({
  transports: [/* ... */],
  redact: ['password', 'card.number', '*.token'],
});
```

Paths use dots, and `*` matches one segment. They are matched against metadata, bindings and context included, and against the own fields of logged errors. The value is replaced with `'[redacted]'` when the record is built, so no transport ever sees it.

---

## Errors

Pass an error first; the message and metadata are optional.

```ts
try {
  await chargeCard(order);
} catch (err) {
  logger.error(err, 'Payment failed', { orderId: order.id });
}
```

The first argument is the message when it is a string and the second argument is not a string. In every other case it is the error:

```ts
logger.error('Payment failed', { orderId });      // message, metadata
logger.error(err, 'Payment failed', { orderId }); // error, message, metadata
logger.error(err);                                // error only
```

Two consequences:

- There is no metadata-first form. `logger.info({ userId: 1 })` compiles, because a caught value is `unknown`, and logs the object as an error.
- A thrown string passed alone is taken as the message. Pass a message after it to have it logged as the error.

The serializer records `name`, `message`, `stack`, own enumerable fields, the `cause` chain (depth-limited) and the members of an `AggregateError`, and it handles circular references. Non-`Error` values are logged as-is under `error`.

---

## When transports fail

A fire-and-forget call never throws, so failures go to a hook:

```ts
const logger = createYagoda({
  transports: [httpTransport({ url: 'https://logs.example.com/ingest' })],
  onError(failure) {
    metrics.increment('log_transport_failure', { transport: failure.transport });
  },
});
```

Without `onError`, Yagoda prints a rate-limited warning to stderr. A transport failure never becomes an unhandled rejection.

### Retries and duplicates

The core never retries. A write that rejects fails its whole batch: the records are counted in `stats()`, reported to `onError`, and their acks resolve with an `error` failure.

A transport that wants retries does them inside `write`, until its signal aborts. Because one write is in flight at a time, a retrying transport holds back its later batches. That keeps the order; the queue absorbs the wait, and the overflow policy applies if it fills.

`httpTransport` retries network errors and 429 and 5xx responses with backoff. Console and file do not retry. A retried batch can arrive twice, so a receiver that cares should deduplicate on `record.id`.

### Backpressure

Each transport has its own bounded queue, so a slow HTTP sink never makes the console drop records. When a transport cannot keep up, the overflow policy decides what is lost, and `stats()` counts it per transport.

```ts
const logger = createYagoda({
  transports: [/* ... */],
  buffer: {
    maxRecords: 10_000,          // per transport, default
    maxBytes: 16 * 1024 * 1024,  // per transport, default
    overflow: 'drop-newest',     // or 'drop-oldest'
    maxPendingAcks: 1_000,       // default
  },
});

logger.stats().http?.dropped; // records the http transport dropped
```

A queue is full when it reaches either limit. Records are shared between queues, so several transports do not multiply the memory.

Acked records are never dropped silently. They have their own limit, `maxPendingAcks`: past it, `ack()` does not enqueue the record and resolves at once with an `overflow` failure, so memory stays bounded and the caller knows the line was not written.

---

## Serverless and shutdown

Log fire-and-forget during the request and flush once before the runtime freezes. One flush is cheaper than an ack on every line.

```ts
// AWS Lambda
export const handler = async (event: APIGatewayProxyEvent) => {
  try {
    const result = await handle(event);
    logger.info('Handler completed', { status: result.statusCode });
    return result;
  } finally {
    await logger.flush();
  }
};
```

```ts
// Cloudflare Workers
export default {
  async fetch(request, env, ctx) {
    const response = await handle(request);
    logger.info('Handled request', { status: response.status });
    ctx.waitUntil(logger.flush());
    return response;
  },
};
```

### Long-running processes

Close the logger yourself, as the last step of your own shutdown:

```ts
process.once('SIGTERM', async () => {
  await stopServer();
  logger.info('Shut down cleanly');
  await logger.close();
  process.exit(0);
});
```

`process.exit()` waits for nothing, so buffered lines are lost. Before a deliberate exit, ack the last line or close the logger:

```ts
await logger.ack().fatal(err, 'Cannot start');
process.exit(1);
```

For scripts and simple services, `createYagoda({ handleSignals: true })` does it for you:

- On `SIGTERM` and `SIGINT` it closes the logger and then re-raises the signal, so the process exits the way it would have without Yagoda.
- On `beforeExit` it flushes, which covers a script that runs to its end, but not `process.exit()`.
- On runtimes without process signals it does nothing.

Do not combine it with your own signal handlers: the two race, and the logger can close before your last lines.

### Crashes

Buffered fire-and-forget records are lost when the process crashes, unless you opt in:

```ts
createYagoda({ transports: [fileTransport({ path: 'app.log' })], handleCrashes: true });
```

On an uncaught exception or unhandled rejection, Yagoda writes the queues synchronously to every transport that implements `writeSync` (console and file do; HTTP cannot). Records in a write that was in flight are written again, so a crash can duplicate them; their `id` shows it. It listens on `uncaughtExceptionMonitor`, so the process still crashes exactly as it would without Yagoda. It is off by default because a library should not change crash handling unasked. Lines that must survive a crash should be acked.

---

## Transports

A transport implements one method. Yagoda builds fire-and-forget, batching, ordering and acks on top of it, so a transport cannot behave differently in the two modes.

```ts
interface Transport {
  name: string;
  guarantee: Guarantee; // the strongest level it can confirm
  limits?: Partial<TransportLimits>;
  write(batch: readonly LogRecord[], context: WriteContext): Promise<void>;
  writeSync?(batch: readonly LogRecord[]): void; // used only by handleCrashes
  close?(): Promise<void>;
}

interface WriteContext {
  signal: AbortSignal;   // aborted by writeTimeoutMs or close()
  guarantee: Guarantee;  // the level this write must reach before it resolves
}

interface TransportLimits {
  maxBatchSize: number;      // default 100
  maxDelayMs: number;        // default 50
  writeTimeoutMs: number;    // default 10_000
  unavailableAfter: number;  // consecutive failed writes, default 5
}
```

`context.guarantee` is `written` unless an ack or a flush is waiting for more, and it is never above the transport's own. A transport may always do more than asked. A file transport uses it to decide when to sync:

```ts
async write(batch, { guarantee }) {
  await file.write(toLines(batch));
  if (guarantee === 'durable') await file.sync();
}
```

`flush({ level: 'durable' })` may call `write` with an empty batch, to raise records that were already written to the requested level.

A Redis list transport:

```ts
import type { Transport } from 'yagoda';
import type { Redis } from 'ioredis';

export function redisTransport(redis: Redis, key: string): Transport {
  return {
    name: 'redis',
    guarantee: 'delivered',
    async write(batch) {
      await redis.rpush(key, ...batch.map((record) => JSON.stringify(record)));
    },
  };
}
```

Built in: `consoleTransport`, `fileTransport`, `httpTransport`. Others are separate packages. Each built-in takes a `name` and the limits as options, for example `httpTransport({ name: 'audit', url, maxBatchSize: 500 })`.

Each built-in has its own entry point, so a Workers bundle that imports the console transport never pulls in `node:fs`:

```ts
import { consoleTransport } from 'yagoda/console';
import { fileTransport } from 'yagoda/file';
import { httpTransport } from 'yagoda/http';
```

Transports run asynchronously on the main thread, the same way on Node.js, Bun, Deno and Workers. Records passed to `write` are plain, serializable objects, so a `workerTransport()` wrapper that runs a transport in a worker thread can be added later without changing this interface.

---

## Formatting

Records are structured objects all the way to the transport. Formatting happens at the edge, per transport, and the default is one JSON object per line.

```ts
consoleTransport({ format: 'json' });   // default
consoleTransport({ format: 'pretty' }); // colors and aligned fields, for development
consoleTransport({
  format: (record) => `${record.time.toISOString()} ${record.level}: ${record.message}`,
});
```

---

## Timing

A timer logs its name as the message and the elapsed time as `durationMs`: at `info` from `done()`, at `error` with the error from `fail()`.

```ts
const timer = logger.startTimer('db-query');
try {
  const rows = await db.query('SELECT * FROM users');
  timer.done({ rows: rows.length });
} catch (err) {
  timer.fail(err);
  throw err;
}

const audit = logger.ack().startTimer('export');
await runExport();
await audit.done(); // confirmed like any other ack
```

---

## Testing

```ts
import { createYagoda } from 'yagoda';
import { memoryTransport } from 'yagoda/testing';

const memory = memoryTransport();
const logger = createYagoda({
  transports: [memory],
  clock: () => new Date('2026-01-01T00:00:00Z'),
});

await processPayment(logger, order);

expect(memory.records).toContainEqual(
  expect.objectContaining({ level: 'info', message: 'Payment captured' }),
);
```

`memoryTransport()` confirms at `delivered`, so code paths that ack behave as they would in production. `memoryTransport({ fail: true })` and `memoryTransport({ delayMs: 6000 })` let you test the failure and timeout branches.

---

## Why not pino, winston or LogTape?

| | Yagoda | pino | winston | LogTape |
|---|---|---|---|---|
| Per-call confirmation | `ack()`, typed `AckResult` | No; flush the whole destination | No | No; `drain()` waits for everything accepted |
| Confirmation strength | Declared per transport, checked per call | Implicit | Implicit | Implicit |
| Transport failures | `onError` hook, `stats()`, never unhandled | Stream errors | Stream `error` events | `onError` per sink, meta logger |
| Bounded buffer and drop count | Yes, per transport | Depends on destination | No | Optional per sink, `onDrop` |
| Typed metadata | Generic per logger | No | No | No |
| Redaction | Path list | Path list | Custom format | Yes |

Where Yagoda loses today:

- **Speed.** pino is faster and can move transports to a worker thread. Yagoda does not try to beat its throughput.
- **Maturity.** pino and winston have years of production use and large transport ecosystems.
- **Breadth.** LogTape is the closest in spirit, with no dependencies and several runtimes, and it already ships sinks for OpenTelemetry, Sentry, syslog and CloudWatch and integrations for the common web frameworks. Yagoda has three transports and no release.

Choose Yagoda when a few log lines decide what the code does next, such as the intent line before an irreversible action or the last lines before a function freezes, and you want that visible in the types.

---

## Compatibility

- ESM only. Node.js 22.12 or newer (so `require()` of the package works), Bun, Deno and Cloudflare Workers.
- TypeScript 5.4 or newer.
- No runtime dependencies.
- Target size for the core: under 10 kB minified and gzipped, measured in CI.

---

## Installation

Not published yet. Once it is:

```bash
npm install yagoda
```

---

## Scope of v1

Decided for the first release, with room left to extend later without breaking changes:

- **Levels are fixed:** `trace`, `debug`, `info`, `warn`, `error`, `fatal`. User-defined levels may come later as a generic on `createYagoda`.
- **Crash handling is opt-in:** `handleCrashes: true` gives transports with `writeSync` one last synchronous write. See [Crashes](#crashes).
- **No worker-thread transports yet:** transports run on the main thread; the interface stays serializable so a worker wrapper can be added.
- **Acks have their own limit:** `maxPendingAcks`, with an `overflow` failure past it. See [Backpressure](#backpressure).
- **No sampling:** keep it in your log backend. If Yagoda adds it later, acked records will always bypass it.
- **No retries in the core:** a transport retries inside `write` if it wants to. See [Retries and duplicates](#retries-and-duplicates).
- **Field presence is not type-checked:** the metadata shape checks names and types only. See [Typed metadata](#typed-metadata).

---

## Build order

1. **Core:** records, per-transport queues, the barrier and acks, with `memoryTransport` and `consoleTransport`. The contract is proven here, by ordering and barrier tests on a fake clock with a transport that fails on demand.
2. **`fileTransport`,** which adds `durable`.
3. **`httpTransport`,** which adds `delivered`, retries and fail-fast.
4. **Benchmarks:** the overhead of one fire-and-forget call, published next to pino's and tracked in CI.

---

## Why "Yagoda"?

Yagoda (Ягода) means *berry* in Russian: small, sweet, and packed with goodness. The library aims for the same: a small core, a clear API, and guarantees you can see in the types.

## License

[MIT](LICENSE)
