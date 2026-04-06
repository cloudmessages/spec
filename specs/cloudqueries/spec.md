# CloudQueries Specification

Status: Draft `0.1.0`

## Core semantics

A CloudQuery represents a request to return data.

A CloudQuery is directed to a specific logical responder.

A CloudQuery is conceptually single requester and single responder.

Handling a CloudQuery must not change business state.

Technical side effects such as telemetry, tracing, metering, and auditing are permitted.

A CloudQuery may produce synchronous, asynchronous, streaming, or batch or file-based results.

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

## Query-specific attributes

- `queryname`
- `target`
- `responsemode` with values `sync`, `async`, `stream`, `batch`
- `responseaddress`
- `ttl`

## Payload guidance

The payload is the query itself.

The inner query structure is intentionally not standardised in version `0.1`.

The inner query may use any implementation-defined query DSL or domain request shape.

Future extensions may define standard inner payload conventions without breaking the outer envelope.
