# Kafka Testing Toolkit Wiki

This project is a lightweight TypeScript helper library for Kafka integration tests in Node.js. It focuses on two practical needs:

- spinning up a disposable local Kafka broker in Docker
- creating a small test context for publishing and consuming messages

The library is intentionally small and does not replace a full Kafka testing framework. It gives you the basic building blocks needed for reliable integration tests while leaving the test runner choice to your application.

## Project purpose

This toolkit is designed for integration tests that need to verify real Kafka behavior without requiring a permanent Kafka cluster. Typical use cases include:

- validating producer/consumer flows
- testing topic creation and message delivery
- exercising application logic against a real local broker
- running deterministic tests in CI pipelines

The package is built around KafkaJS and Docker.

## Package overview

The package exposes two primary APIs:

- `startLocalKafka()` — starts a local Kafka broker using Docker
- `createKafkaTestContext()` — creates a ready-to-use helper object for topic creation, publishing, and consumption

## Installation

```bash
npm install kafka-tesing-toolkit kafkajs
```

### Requirements

- Node.js 20 or newer
- Docker installed and running locally
- A KafkaJS-compatible application environment

## Runtime model

The toolkit is intentionally minimal:

- a Docker container runs Kafka
- a KafkaJS admin client is connected for topic operations
- a KafkaJS producer is connected for sending messages
- a consumer is created on demand for single-message reads

## API reference

### `startLocalKafka(options?)`

Source: [src/broker.ts](../src/broker.ts)

Starts a local Kafka broker in Docker.

#### Signature

```ts
startLocalKafka(options?: {
  port?: number;
  image?: string;
  name?: string;
}): Promise<LocalKafkaBroker>
```

#### Parameters

- `port?: number` — Kafka listener port. Defaults to `9092`.
- `image?: string` — Docker image to use. Defaults to `apache/kafka:4.0.0`.
- `name?: string` — Docker container name. Defaults to `kafka-test-<timestamp>`.

#### Return value

Returns an object implementing `LocalKafkaBroker`:

```ts
interface LocalKafkaBroker {
  bootstrapServers: string;
  containerId: string;
  stop(): Promise<void>;
}
```

#### Behavior

The function launches a Docker container with Kafka configured for a single-node broker setup. It passes several Kafka runtime environment variables, including:

- `KAFKA_NODE_ID=1`
- `KAFKA_PROCESS_ROLES=broker,controller`
- `KAFKA_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093`
- `KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:<port>`
- `KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER`
- `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT`
- `KAFKA_CONTROLLER_QUORUM_VOTERS=1@localhost:9093`
- `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1`
- `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1`

These settings are designed for a local single-broker testing environment.

#### Example

```ts
import { startLocalKafka } from "kafka-tesing-toolkit";

const broker = await startLocalKafka();
console.log(broker.bootstrapServers); // localhost:9092

// use KafkaJS with broker.bootstrapServers
await broker.stop();
```

#### Notes

- This operation depends on Docker being available in the environment.
- The broker is created with `--rm`, so it will be removed when stopped.
- `stop()` is implemented as `docker stop <containerId>`.

---

### `createKafkaTestContext(kafka, options?)`

Source: [src/testing.ts](../src/testing.ts)

Creates a helper object for performing common Kafka test operations.

#### Signature

```ts
createKafkaTestContext(
  kafka: Kafka,
  options?: { clientId?: string }
): Promise<KafkaTestContext>
```

#### Parameters

- `kafka: Kafka` — A KafkaJS client instance.
- `options.clientId?: string` — Base identifier used for generated consumer group IDs.

#### Return value

```ts
interface KafkaTestContext {
  admin: Admin;
  producer: Producer;
  createTopic(topic: string, numPartitions?: number): Promise<void>;
  publish(topic: string, value: unknown, key?: string): Promise<void>;
  consume<T>(topic: string, options?: { groupId?: string; timeoutMs?: number }): Promise<T>;
  close(): Promise<void>;
}
```

#### Methods

##### `createTopic(topic, numPartitions?)`

Creates a Kafka topic using the admin client.

```ts
await context.createTopic("orders");
await context.createTopic("orders", 3);
```

It uses KafkaJS `admin.createTopics()` with `waitForLeaders: true`.

##### `publish(topic, value, key?)`

Publishes a single message to a topic.

- `value` is serialized as JSON when it is not a string
- `key` is optional
- the message is sent via the producer instance

```ts
await context.publish("orders", { id: 42, status: "created" });
await context.publish("orders", "hello world", "event-key");
```

##### `consume<T>(topic, options?)`

Reads the next message from a topic.

```ts
const message = await context.consume<{ id: number }>("orders");
```

###### Options

```ts
{
  groupId?: string;
  timeoutMs?: number;
}
```

- `groupId` — custom consumer group identifier
- `timeoutMs` — maximum wait time before failing; defaults to `10_000`

Behavior details:

- a consumer is created per call
- it subscribes to the topic beginning from the start of the topic (`fromBeginning: true`)
- it waits for one message and resolves it
- if JSON parsing succeeds, the message is returned as an object; otherwise it falls back to a string
- after the message is received, the consumer is stopped
- a timeout throws an error if no message arrives in time

##### `close()`

Disconnects the producer and admin clients.

```ts
await context.close();
```

---

## Complete usage example

### Launching a local broker and using the test context

```ts
import { Kafka } from "kafkajs";
import { createKafkaTestContext, startLocalKafka } from "kafka-tesing-toolkit";

const broker = await startLocalKafka();

const kafka = new Kafka({
  clientId: "my-test-suite",
  brokers: [broker.bootstrapServers],
});

const context = await createKafkaTestContext(kafka, { clientId: "my-test-suite" });

await context.createTopic("orders");
await context.publish("orders", { id: 42, status: "created" });

const message = await context.consume<{ id: number; status: string }>("orders");
console.log(message);

await context.close();
await broker.stop();
```

## How this toolkit works internally

### Broker startup

The Docker startup is implemented in [src/broker.ts](../src/broker.ts). It runs the following shell command shape:

```bash
docker run --detach --rm --name <name> -p <port>:9092 ... apache/kafka:4.0.0
```

The script then returns an object with:

- a `bootstrapServers` string like `localhost:9092`
- the Docker container ID
- a `stop()` method to terminate it

### Test context creation

The helper in [src/testing.ts](../src/testing.ts) does the following:

1. creates a KafkaJS admin client
2. creates a KafkaJS producer
3. connects both
4. returns convenience methods for common test actions

The consumer is created inside the `consume()` method so each call gets its own dedicated consumer instance and group ID.

## Thread-safety and isolation notes

This toolkit is designed for tests, not long-lived production usage. The most important behavior to know is:

- each `consume()` call creates a new consumer
- the default group ID is generated from the provided `clientId` plus a timestamp
- the consumer subscribes with `fromBeginning: true`, which means it may read historical messages from the topic if present
- `consume()` resolves only on the first message received and then stops the consumer

This makes it useful for deterministic one-message integration tests, but not for advanced streaming or long-lived consumer workflows.

## Typical test patterns

### Single-message publish/consume flow

```ts
const kafka = new Kafka({ clientId: "test", brokers: ["localhost:9092"] });
const ctx = await createKafkaTestContext(kafka);

await ctx.createTopic("events");
await ctx.publish("events", { kind: "payment" });
const event = await ctx.consume<{ kind: string }>("events");

await ctx.close();
```

### Custom timeout

```ts
const value = await ctx.consume<{ ok: boolean }>("queue", {
  timeoutMs: 30000,
});
```

### Custom group ID

```ts
const value = await ctx.consume<{ ok: boolean }>("queue", {
  groupId: "my-test-group",
});
```

## Error handling

### Docker availability

If Docker is not installed or not running, `startLocalKafka()` will fail with a Docker execution error.

### No message received

If `consume()` does not get a message before the timeout expires, it rejects with:

```txt
Timed out waiting for a message on topic "<topic>"
```

### Topic creation issues

If the broker is not ready or Kafka is still initializing, `createTopic()` may fail until the broker becomes available.

## Best practices

- use a unique broker name or port per test run when running multiple tests in parallel
- always call `close()` on the test context when finished
- always call `stop()` on the local broker when done
- keep each test independent by creating dedicated topics when needed
- prefer small, explicit payloads for easier inspection in logs

## Limitations

This package does not attempt to provide:

- production-grade Kafka cluster orchestration
- advanced offset management
- replay or batch consumption helpers
- transactional processing utilities
- multiple-broker clustering support

It is intended for local, test-focused Kafka scenarios.

## Example test runner usage

### Node's built-in test runner

```ts
import test from "node:test";
import { Kafka } from "kafkajs";
import { createKafkaTestContext, startLocalKafka } from "kafka-tesing-toolkit";

test("publish/consume works", async () => {
  const broker = await startLocalKafka();
  const kafka = new Kafka({ clientId: "node-test", brokers: [broker.bootstrapServers] });
  const context = await createKafkaTestContext(kafka);

  await context.createTopic("orders");
  await context.publish("orders", { id: 1 });
  const message = await context.consume<{ id: number }>("orders");

  console.log(message);
  await context.close();
  await broker.stop();
});
```

## Package metadata

The current package configuration shows:

- package name: `kafka-tesing-toolkit`
- module type: `"module"`
- Node engine requirement: `>=20`
- dependency: `kafkajs`

Note: the package name includes the spelling `tesing` rather than `testing`.

## Files in this project

- [README.md](../README.md) — quick-start guide and package summary
- [src/index.ts](../src/index.ts) — public exports
- [src/broker.ts](../src/broker.ts) — Docker broker startup logic
- [src/testing.ts](../src/testing.ts) — Kafka test context helpers

## License

This project is distributed under the MIT License.

## Summary

This library is a compact and practical toolkit for Kafka integration tests. It gives you the minimum set of features needed to:

- launch a temporary local Kafka broker
- create topics
- publish messages
- consume a single message to assert behavior

For simple test workflows, it is a useful and low-overhead option. For larger or more advanced Kafka scenarios, you would typically expand it with custom consumer logic or a more elaborate test harness.
