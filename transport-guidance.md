# Transport Guidance

This page is non-normative.

## Events and pub/sub

Events are often delivered through pub/sub transports, event logs, or broker fan-out patterns. SNS-like or topic-based systems are common examples.

## Commands and point-to-point queueing

Commands are conceptually point-to-point and often map naturally to direct queues, work routing, or targeted API-style delivery such as AMQP, SQS-like queues, or service endpoints.

## Queries across multiple patterns

Queries may be fulfilled synchronously or asynchronously. Common patterns include HTTP or gRPC request/response, asynchronous job submission with polling, WebSocket or streaming delivery, and batch file export for large result sets.

Some transports can support multiple patterns depending on configuration and system design. The envelope conveys intent, but transport and topology still matter for implementation guarantees.
