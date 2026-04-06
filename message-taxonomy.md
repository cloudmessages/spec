# Message Taxonomy

| Type | Intent | Expected recipient semantics | State change allowed? | Response expected? | Fan-out semantics | Typical transport styles |
| --- | --- | --- | --- | --- | --- | --- |
| Event | A past fact | Producer does not depend on a specific subscriber | Already happened | Usually no direct response | Often one-to-many | Pub/sub, event log |
| Command | Request to change state | Specific logical responder | Yes | Often yes | Conceptually point-to-point | Queue, direct API, workflow bus |
| Query | Request to return information | Specific logical responder | Must not change business state | Yes | Single requester and responder | HTTP, RPC, async job, stream |
| CommandResponse | Outcome of a command | Returned to interested caller or workflow | No new business intent | Yes | Typically one-to-one | Queue reply, callback, API response |
| QueryResult | Outcome of a query | Returned to requester or stream consumer | Must not imply mutation | Yes | Typically one-to-one or sequenced stream | HTTP, callback, stream, file result |

## Event

An event is a fact in the past. The producer does not depend on a specific subscriber and a single publisher may have multiple subscribers.

## Command

A command is a request to change state. A specific logical owner or responder is expected, and the interaction is conceptually single publisher and single consumer.

## Query

A query is a request to return information. A specific responder is expected and handling must not change business state.

## CommandResponse

A command response reports the outcome of command processing and may indicate acceptance, failure, completion, or deferred work.

## QueryResult

A query result returns the outcome of query processing and may be immediate, partial, streamed, paged, deferred, or file-backed.
