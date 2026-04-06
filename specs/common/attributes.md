# Common Attributes

Shared CloudMessages envelope attributes build on familiar CloudEvents-style conventions:

- `specversion`
- `id`
- `source`
- `type`
- `time`

Frequently used optional attributes include `subject`, `datacontenttype`, `dataschema`, `correlationid`, `causationid`, `requestid`, `traceparent`, and `tracestate`.

Specifications may define additional message-family-specific attributes while preserving the same general envelope shape.
