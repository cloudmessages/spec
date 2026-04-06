# CloudCommandResponses Specification

Status: Draft `0.1.0`

## Core semantics

A CloudCommandResponse represents the processing outcome of a CloudCommand.

A CloudCommandResponse must reference the command it responds to.

A CloudCommandResponse may indicate acceptance, rejection, completion, failure, or deferred processing.

A CloudCommandResponse should carry client-usable fulfilment tracking information where relevant.

## Required attributes

- `specversion`
- `id`
- `source`
- `type`
- `time`
- `commandid`
- `status`

## Recommended attributes

- `requestid`
- `correlationid`
- `causationid`
- `resourceid`
- `reasoncode`
- `message`
- `result`
- `expectedcompletiontime`
- `links`

## Status values

- `accepted`
- `rejected`
- `completed`
- `failed`
- `deferred`

## Guidance

`commandid` identifies the original command.

`requestid` identifies client-visible fulfilment tracking where that is useful.

`resourceid` identifies the created or affected resource where relevant.
