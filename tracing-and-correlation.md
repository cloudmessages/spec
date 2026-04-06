# Tracing and Correlation

CloudMessages aims to make it easy to follow a flow from Query to Command to resulting Events.

Common attributes include:

- `correlationid` for linking a broader flow
- `causationid` for linking the immediate predecessor
- `requestid` for requester-visible fulfilment tracking
- `traceparent` and `tracestate` for distributed tracing interoperability

## Worked example

1. A client sends `CloudQuery(GetCustomerById)` with `correlationid=corr-789` and `requestid=req-123`.
2. The client later sends `CloudCommand(UpdateCustomerAddress)` using the same `correlationid`, a new command `id`, and `causationid` referencing the earlier query result or UI action.
3. The command handler returns `CloudCommandResponse(completed)` referencing the command through `commandid` and preserving the broader `correlationid`.
4. The command handler emits `CustomerAddressUpdated` CloudEvents carrying the same `correlationid` and a `causationid` referencing the command.

The result is a traceable narrative across reads, writes, and emitted facts without forcing a single transport.
