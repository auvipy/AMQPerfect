# PerfectAMQP

**A modern, extensible and performance-oriented AMQP foundation for Python.**

PerfectAMQP is an evolving Python project to provide a modern foundation for implementing AMQP clients and integrating them with the Python messaging ecosystem.

It builds on the experience and implementation history of `amqpframe`, with a long-term goal of combining a clean protocol architecture, efficient I/O, runtime flexibility, and compatibility with established Python AMQP libraries.

> **Project status: Early development**
>
> PerfectAMQP is not yet a production-ready AMQP client. Its public API, architecture, and implementation are evolving. The goals and roadmap described here include planned work and should not be interpreted as claims about currently implemented features.

## Vision

The goal of PerfectAMQP is to provide a reusable AMQP foundation that can serve different Python applications and messaging libraries without tying protocol implementation to a particular I/O framework or concurrency runtime.

The project aims to:

- Implement AMQP 0-9-1 as its initial protocol.
- Separate protocol semantics from networking, I/O, and runtime concerns.
- Provide a modern synchronous client foundation first.
- Introduce native asynchronous support as the architecture matures.
- Use Cython to optimize measured performance-critical paths while keeping Python as the primary language for public APIs and orchestration.
- Provide a compatibility foundation for `py-amqp` and the wider Python messaging ecosystem.
- Support different AMQP brokers through protocol and capability-based interoperability.
- Keep the architecture extensible for future protocol engines, including AMQP 1.0.

## Architecture

PerfectAMQP is designed around clear boundaries between protocol processing, transport, execution, and client-facing APIs.

The intended architecture is:

```text
Public API and compatibility adapters
                 |
       Client/session orchestration
                 |
       Independent protocol kernel
                 |
          Execution driver
             /       \
           I/O       Runtime
```

### Protocol kernel

The protocol kernel owns AMQP protocol semantics. It is intended to handle:

- AMQP frame encoding and decoding.
- Protocol data types and method representations.
- Connection and channel protocol state.
- Protocol commands, events, and state transitions.
- Heartbeat protocol state and deadlines.
- Protocol-level validation and error handling.

The kernel should not own sockets, blocking operations, or runtime scheduling.

### I/O subsystem

The I/O subsystem is responsible for moving bytes between the protocol engine and the network.

Its responsibilities include:

- TCP and TLS connections.
- Socket lifecycle management.
- Non-blocking reads and writes.
- Partial reads and writes.
- Buffer management.
- EOF and transport error handling.
- Bounded buffering and backpressure.

It should not implement AMQP protocol semantics.

### Execution drivers

Execution drivers coordinate protocol progress and transport operations.

They connect the protocol kernel to an I/O implementation and a runtime without making the protocol kernel dependent on either.

The initial driver will target synchronous execution. Other execution models can be introduced as separate drivers.

### Runtime adapters

Runtime adapters provide the mechanisms needed for waiting, scheduling, deadlines, and cancellation.

The architecture is intended to support different execution environments without embedding runtime-specific behavior in the protocol kernel.

### Client and session orchestration

The client-facing layer will coordinate higher-level operations, including:

- Connection and channel lifecycle.
- RPC coordination.
- Consumer and publisher workflows.
- Connection recovery policies.
- Public client APIs.

### Compatibility adapters

Compatibility adapters will map established APIs onto PerfectAMQP's internal interfaces.

This allows existing projects to adopt PerfectAMQP incrementally without requiring the protocol implementation itself to inherit every historical API decision.

## Protocol support

### AMQP 0-9-1

AMQP 0-9-1 is the initial protocol target.

The first implementation will focus on a reliable protocol foundation, with incremental modernization of the existing framing, type, method, and message implementation.

### AMQP 1.0

AMQP 1.0 is a future target.

It will be implemented as an independent protocol engine rather than treated as an extension of the AMQP 0-9-1 state model. Shared infrastructure may be reused where the abstractions genuinely fit.

## Python and performance

Python will remain the primary development language and the foundation of the public API.

Cython will be used selectively for performance-critical components, particularly where profiling demonstrates meaningful benefits.

The performance strategy is to:

- Establish correctness and benchmarks before optimization.
- Keep public interfaces understandable and Python-friendly.
- Optimize protocol codecs and other measured hot paths.
- Avoid unnecessary copies and inefficient buffer handling.
- Preserve a maintainable pure-Python development experience where practical.

Rust is not a required dependency or part of the initial implementation strategy. It may be considered later for optional components if benchmarks justify the additional complexity.

## Ecosystem compatibility

PerfectAMQP aims to provide a modern foundation for the existing Python messaging ecosystem.

| Project or API | Intended direction |
|---|---|
| `py-amqp` | Primary API compatibility target |
| Kombu | First major integration target |
| Celery | Integration through Kombu |
| `librabbitmq` | Optional compatibility where practical |
| Pika | Future migration and compatibility path |
| `aio-pika` | Future asynchronous integration path |

Compatibility will be developed incrementally and verified through tests. Listing a project here does not imply complete API compatibility.

## Broker interoperability

The initial protocol implementation will target AMQP 0-9-1, with interoperability testing intended to cover brokers that support the relevant protocol features.

Potential interoperability targets include:

- RabbitMQ
- Apache ActiveMQ Artemis
- Apache Qpid Broker-J

Azure Service Bus may also be considered where its supported AMQP interfaces and capabilities are relevant.

Protocol compatibility does not guarantee identical broker features or behavior. Broker-specific capabilities, extensions, and limitations will be documented separately.

## Design principles

PerfectAMQP follows these principles:

1. **Protocol independence** — protocol semantics should not depend on a specific transport or concurrency runtime.
2. **Separation of concerns** — the kernel, I/O subsystem, execution drivers, runtime adapters, and client API should have explicit responsibilities.
3. **Incremental modernization** — evolve the existing implementation through small, reviewable changes rather than replacing everything at once.
4. **Compatibility through contracts** — compatibility should be specified and tested, not assumed.
5. **Correctness before optimization** — establish protocol correctness and useful benchmarks before introducing low-level optimizations.
6. **Explicit resource management** — buffers, connections, deadlines, and backpressure should have clear ownership and limits.
7. **Extensibility without unnecessary abstraction** — support future protocols and runtimes without complicating the initial implementation.
8. **Interoperability** — test against real brokers and document differences in supported capabilities.

## Development roadmap

The roadmap is intentionally incremental.

### Phase 1 — Foundation

- Establish project documentation and contribution guidelines.
- Modernize packaging and development tooling.
- Preserve and test the existing implementation.
- Define protocol, I/O, driver, and runtime interfaces.
- Establish supported Python versions and CI.

### Phase 2 — AMQP 0-9-1 kernel

- Modernize frame parsing and serialization.
- Improve type and method handling.
- Introduce robust incremental parsing.
- Define protocol commands, events, and state transitions.
- Add malformed-input and protocol edge-case tests.

### Phase 3 — Transport and synchronous client

- Introduce the I/O subsystem.
- Implement connection and channel handling.
- Add synchronous execution drivers.
- Establish heartbeat, timeout, and recovery behavior.
- Test against compatible AMQP brokers.

### Phase 4 — Ecosystem integration

- Develop the `py-amqp` compatibility layer.
- Integrate with Kombu.
- Validate Celery integration.
- Evaluate optional compatibility with other Python AMQP clients.

### Phase 5 — Performance and asynchronous execution

- Profile the implementation.
- Apply Cython optimizations to measured hot paths.
- Introduce native asynchronous execution.
- Evaluate runtime adapters, including a possible PerfectIO integration.

### Phase 6 — Future protocol expansion

- Evaluate an independent AMQP 1.0 engine.
- Expand broker interoperability testing.
- Document protocol and broker capability differences.

The roadmap may change as implementation experience and interoperability testing reveal new requirements.

## Development status and installation

PerfectAMQP is under active architectural and implementation development. It is not currently recommended as a production replacement for existing AMQP clients.

Installation instructions and a supported release workflow will be published when the project reaches an appropriate release milestone.

For now, development should be performed from a source checkout.

## Contributing

Contributions, technical discussions, architecture proposals, and bug reports are welcome.

The project favors small, focused changes with tests and documentation. Significant architectural changes should be discussed through project proposals before implementation.

When reporting issues, include relevant Python and broker versions, a minimal reproduction where possible, and protocol or transport logs that help explain the problem.

## Project history and acknowledgements

PerfectAMQP continues the work and implementation history of the `amqpframe` project.

The project acknowledges the maintainers and contributors whose work established the original AMQP framing, type, method, and message implementation, as well as the wider Python AMQP ecosystem.

## License

The intended license for PerfectAMQP is the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

This repository contains inherited material from the original `amqpframe` project, which was distributed under the BSD 3-Clause license. Original copyright notices and applicable license conditions must be preserved for inherited material. Refer to the repository's license and attribution files for the terms applicable to each part of the codebase.
