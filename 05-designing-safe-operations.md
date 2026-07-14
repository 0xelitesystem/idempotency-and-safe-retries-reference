# Designing safe operations

Design a state-changing operation so that running it twice is harmless, then retries stop being scary. The main tools are natural idempotency (express changes as "set to X" rather than "add X"), unique constraints that reject duplicates, deduplication by a stored request ID, and combining a check with the change so it does not fire twice. Pick the lightest tool that makes a repeat a no-op.

## Prefer natural idempotency

Whenever you can, phrase the change as an absolute state rather than a relative one. "Set status to shipped" is idempotent; "advance to the next status" is not. "Set quantity to 3" is idempotent; "add 1 to quantity" is not. Operations that assign a target state can be replayed freely, so lean on them before reaching for extra machinery. A naturally idempotent operation needs no key and no dedup table.

## Use unique constraints and dedup

When creation is unavoidable, give each intended thing a unique identity and let the database enforce it. A unique constraint on an order's client-supplied ID turns a duplicate insert into a rejected conflict instead of a second row, which the server can translate into "already created, here is the existing one." Alternatively, keep a table of processed request IDs and check it before acting. Either way, the second attempt recognizes itself and does nothing new.

## Check-and-act atomically

Retries create races: two copies of the same request may run at nearly the same instant, so a naive "check if it exists, then create it" can let both slip through. Do the check and the change as one atomic step, using a database transaction, a conditional write, or the unique constraint itself, so exactly one attempt wins and the rest are cleanly rejected. Combined with idempotency keys for POST and idempotent HTTP methods elsewhere, this gives a system where clients retry as much as they need and the effect still lands exactly once.
