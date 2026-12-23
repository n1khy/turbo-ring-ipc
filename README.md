# turbo-ring-ipc

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Zero-dependency, `SharedArrayBuffer`-backed lock-free IPC primitives for Node.js `worker_threads` and browser Web Workers.

## Features

- **`SpscRingBuffer`** — Single-producer, single-consumer circular ring buffer over `SharedArrayBuffer` with 64-byte cache-line padded head/tail indices and `Atomics.notify` signaling.
- **`MpmcBoundedQueue`** — Multi-producer, multi-consumer bounded queue using sequence-ticket cells and `Atomics.compareExchange`.
- **`SharedMemorySlab`** — Atomic bitmap-backed chunk allocator for variable-length binary payloads.
- **`DuplexFramedChannel`** — Bidirectional framed channel with request/response correlation (`request()` / `poll()`), timeout rejection, and stats.
- **`WorkerBridge`** — Helper to create and attach `SharedWorkerDescriptor` pairs between main thread and workers.
- **Additional exported primitives** — `FutexWaiter`, `ByteStream`, `SliceView`, `AdaptiveThrottle`, `MessagePacker`, `crc32`, `FanoutBus`, `PriorityQueue`, `Watchdog`, `RingCursor`, `delta-varint` codec, `ShmAllocator`, `CircuitBreaker`, `Histogram`, `RpcClient`, `BatchDrainer`, `BufferPool`, `ChannelMux`, `Spinlock`, `RwSpinlock`, `SharedMemoryTransport`, `EventLog`, and `Barrier`.

## Install

```bash
npm install turbo-ring-ipc
```

Requires Node.js >= 20 (or a browser context with `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp` for `SharedArrayBuffer`).

## Usage

### Duplex channel between main thread and worker

```typescript
import { Worker } from 'node:worker_threads';
import { WorkerBridge } from 'turbo-ring-ipc';

const { mainChannel, workerDescriptor } = WorkerBridge.createDescriptors({
  ringCapacity: 4096,
  slabTotalChunks: 64,
  slabChunkSize: 512,
});

const worker = new Worker('./worker.js', { workerData: workerDescriptor });
const response = await mainChannel.request({ cmd: 'ping' });
```

```typescript
import { workerData } from 'node:worker_threads';
import { WorkerBridge, type MessageEnvelope } from 'turbo-ring-ipc';

const channel = WorkerBridge.attachWorker(workerData);

channel.setHandler((msg: MessageEnvelope<Uint8Array | null>) => {
  return { ok: true, bytes: msg.byteLength };
});

setInterval(() => channel.poll(), 0);
```

### SPSC ring buffer

```typescript
import { SpscRingBuffer } from 'turbo-ring-ipc';

const ring = new SpscRingBuffer(65536);
ring.tryPush(1337);
const value = ring.tryPop(); // 1337
```

### MPMC bounded queue

```typescript
import { MpmcBoundedQueue } from 'turbo-ring-ipc';

const queue = new MpmcBoundedQueue(1024);
queue.tryEnqueue(42);
const value = queue.tryDequeue(); // 42
```

### Shared memory slab

```typescript
import { SharedMemorySlab } from 'turbo-ring-ipc';

const slab = new SharedMemorySlab(64, 256);
const chunk = slab.allocateChunk();
if (chunk) {
  slab.writePayload(chunk, new Uint8Array([1, 2, 3, 4]));
  const bytes = slab.readPayload(chunk.chunkIndex, 4);
  slab.freeChunk(chunk.chunkIndex);
}
```

## Benchmarks

Single-threaded microbenchmarks via `npm run bench` (Node.js v26.15.0):

| Benchmark Target | Total Ops | Avg Latency | Throughput |
| :--- | ---: | ---: | ---: |
| SPSC Lock-Free RingBuffer (Push + Pop) | 4,000,000 | 53 ns | 18,700,713 ops/s |
| MPMC Vyukov Bounded Queue (Enqueue + Dequeue) | 2,000,000 | 35 ns | 28,603,934 ops/s |
| SharedMemorySlab (Allocate + Write + Free) | 1,500,000 | 25 ns | 40,812,404 ops/s |

## CLI

```bash
# Run the built-in benchmark suite
npx turbo-ring-ipc bench

# Inspect cache line size and Atomics/SharedArrayBuffer support
npx turbo-ring-ipc info
```

## Development

```bash
npm run build
npm test
npm run bench
```

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
