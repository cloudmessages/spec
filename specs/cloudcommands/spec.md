# CloudCommands Specification

Status: Draft `0.1.0`

## Core semantics

A CloudCommand represents a request to change business state.

A CloudCommand is directed to a specific logical owner, handler, or responder.

A CloudCommand is conceptually point-to-point: single publisher and single consumer.

A CloudCommand must not be broadcast for multiple independent services to each modify state.

A CloudCommand may result in zero or more CloudEvents after processing.

A CloudCommand may be acknowledged synchronously or asynchronously via a CloudCommandResponse.

## Required attributes

- `specversion`
- `id`
- `source`
- `type`
- `time`
- `data`

## Recommended common attributes

- `subject`
- `datacontenttype`
- `dataschema`
- `correlationid`
- `causationid`
- `requestid`
- `traceparent`
- `tracestate`

## Command-specific attributes

- `commandname`
- `operation` with values `create`, `update`, `delete`, `upsert`, `action`
- `target`
- `responseaddress`
- `idempotencykey`
- `expectedversion`
- `ttl`

## Payload guidance

The payload is the requested state change. The structure of `data` is intentionally implementation-defined. This specification standardises the envelope and semantics, not domain payloads.

## Idempotency guidance

This section is non-normative.

Some commands are naturally idempotent, such as setting a customer preference to a known value.

Some commands become idempotent through stable keys such as `idempotencykey`.

Some commands require optimistic concurrency, typically by using `expectedversion`.

Replay-sensitive commands such as credit and debit operations should include `idempotencykey`, `expectedversion`, or equivalent safeguards because metadata alone does not solve every duplicate-delivery scenario.

## Create command guidance

For create-style commands, the client may provide the target resource identifier, the responder may reserve and return a guaranteed identifier, or the responder may generate and return a UUID or equivalent unique identifier. Responses should make clear which identifier is for fulfilment tracking and which is the created resource ID.
