# At-least-once delivery and retries

Most reliable messaging systems guarantee at-least-once delivery, meaning a message is delivered one or more times, never zero, but possibly more than once. That extra copy is not a bug; it is the cost of guaranteeing nothing is ever lost. Because duplicates are expected, every consumer of such messages must be idempotent, or the duplicates cause double effects. Retries and at-least-once delivery are two faces of the same fact: the sender resends when unsure.

## Why exactly-once is hard

The sender cannot tell the difference between "the request was lost" and "the response was lost." In both cases it sees no acknowledgment. To avoid losing the message, it resends. If the original had actually arrived and only the acknowledgment was lost, the resend is a duplicate. True exactly-once delivery across an unreliable network is effectively unattainable, so practical systems choose at-least-once and push the duplicate handling to the receiver.

## The partial-failure problem

The dangerous window is a request that succeeds on the server but whose response never reaches the client, a timeout, a dropped connection, a crash after committing. The client, seeing no reply, retries. The server has already acted. Without idempotency, it acts again: a second charge, a second shipment, a duplicate row. This partial failure is common at scale, not rare, which is why it drives the whole design.

## Idempotency closes the loop

The way to get an effectively-once outcome on top of at-least-once delivery is to make the receiver idempotent. Give each message or request a stable identifier, an idempotency key or a natural unique ID, and have the receiver record which IDs it has already processed. When a duplicate arrives, the receiver recognizes the ID and skips the repeat effect. Delivery stays at-least-once, but the observable result is once. Idempotency is the receiver-side contract that makes at-least-once delivery safe.
