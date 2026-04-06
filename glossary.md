# Glossary

- **event**: A past fact that already happened.
- **command**: A request to change state.
- **query**: A request to return data.
- **response**: A message reporting the outcome of a request.
- **producer**: A component that emits a message.
- **consumer**: A component that handles a message.
- **requester**: A component that asks for data or action.
- **responder**: A specific logical service expected to reply.
- **correlation**: Metadata linking related messages in a broader business or technical flow.
- **causation**: Metadata identifying the immediate predecessor that caused a message.
- **idempotency**: The property that repeated handling yields the same effective outcome.
- **optimistic concurrency**: Coordination using expected state version checks rather than locks.
- **business state**: Domain state that matters to business meaning.
- **technical side effect**: Ancillary effects such as telemetry, tracing, metering, or audit logging.
- **transport binding**: Rules for mapping message envelopes onto a specific transport or protocol.
