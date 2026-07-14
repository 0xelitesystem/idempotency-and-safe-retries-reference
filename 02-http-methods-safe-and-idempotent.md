# HTTP methods: safe and idempotent

HTTP defines some methods as safe, meaning they do not change server state, and some as idempotent, meaning repeating them has the same effect as doing them once. GET, HEAD, and OPTIONS are safe and idempotent. PUT and DELETE are idempotent but not safe. POST is neither: it is expected to change state, and repeating it may create duplicate effects. Knowing which is which tells you which requests a client may retry freely.

## Safe methods

A safe method is read-only from the client's point of view: it retrieves information without intending to change anything. GET fetches a resource, HEAD fetches just the headers, OPTIONS asks what is allowed. Because they do not modify state, they are trivially safe to repeat and to prefetch. Safe implies idempotent, since doing nothing to state any number of times is the same as doing it once.

## Idempotent but not safe

PUT and DELETE change state, so they are not safe, but they are idempotent by design. PUT replaces a resource with the given representation; sending the same PUT twice leaves the resource in the same final state as sending it once. DELETE removes a resource; deleting an already-deleted resource leaves it deleted. So a client that does not hear back from a PUT or DELETE can retry without piling up extra effects.

## POST is neither

POST is the odd one: it is meant to submit data that creates or triggers something, and by default each POST is a distinct action. Two identical POSTs to a create-order endpoint make two orders. That is why a lost response to a POST is dangerous, and why POST needs an added mechanism, the idempotency key, to become safe to retry. The next file covers exactly that. In short, GET or HEAD retry freely, PUT and DELETE retry freely by design, and POST needs help.
