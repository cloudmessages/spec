# CloudQueryResults Specification

Status: Draft `0.1.0`

## Core semantics

A CloudQueryResult represents the result of a CloudQuery.

A CloudQueryResult must reference the original query.

A CloudQueryResult may be complete, partial, paged, streamed, deferred, or file-backed.

A CloudQueryResult must not imply business state mutation.

## Required attributes

- `specversion`
- `id`
- `source`
- `type`
- `time`
- `queryid`
- `status`

## Recommended attributes

- `requestid`
- `correlationid`
- `resultschema`
- `data`
- `page`
- `nextcursor`
- `partial`
- `complete`
- `links`

## Status values

- `accepted`
- `completed`
- `partial`
- `failed`
- `deferred`
