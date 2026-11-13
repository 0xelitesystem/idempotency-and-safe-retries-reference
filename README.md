# Idempotency and Safe Retries

A plain-language reference on idempotency in APIs. It covers what idempotent means, which HTTP methods are safe and idempotent, how idempotency keys make POST requests safe to retry the way payment APIs do, why at-least-once delivery forces you to design for retries, and how to build operations that survive being run more than once. It includes a concrete idempotency-key request.

## The core idea

An operation is idempotent when running it many times has the same effect as running it once. This matters because networks are unreliable: a client that does not get a response cannot tell if the request succeeded, so it retries, and without idempotency that retry can double-charge, double-ship, or duplicate a record. Idempotency keys and careful design let a caller retry freely, knowing the server will apply the effect only once.

## What is inside

- [01-what-idempotent-means.md](01-what-idempotent-means.md) the plain definition and everyday examples.
- [02-http-methods-safe-and-idempotent.md](02-http-methods-safe-and-idempotent.md) which verbs are safe, which are idempotent, and why POST is neither.
- [03-idempotency-keys-for-post.md](03-idempotency-keys-for-post.md) the key mechanism, with a full HTTP request example.
- [04-at-least-once-and-retries.md](04-at-least-once-and-retries.md) why delivery guarantees force idempotent handling.
- [05-designing-safe-operations.md](05-designing-safe-operations.md) patterns for making operations safe to repeat.

## The stance

This reference treats idempotency as a correctness requirement in any system that retries, not an optional nicety. Networks fail partway, clients retry, and messages arrive more than once; those are certainties, not edge cases. Design every state-changing operation so a duplicate is harmless, and retries become safe instead of dangerous.

## More

Part of a catalog of single-file browser tools and plain-language references, all MIT licensed and dependency-free: [0xelitesystem.github.io](https://0xelitesystem.github.io/). Built by [elitesystem.ai](https://elitesystem.ai).

## License

MIT. Copyright RBL Industries LLC 2026.
