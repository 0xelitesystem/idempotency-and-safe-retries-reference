# Idempotency keys for POST

An idempotency key is a unique token the client generates and attaches to a POST, so the server can recognize a retry and apply the effect only once. The client picks a fresh key per logical operation, usually a random UUID, and sends it in a header. If the same key arrives again, the server returns the stored result of the first attempt instead of doing the work a second time. This is how payment APIs make charging a card safe to retry.

## The mechanism

On the first request with a given key, the server does the work, records the outcome under that key, and responds. If a later request carries the same key, the server sees it has already processed that key and replays the saved response without repeating the side effect. The client, unsure whether its first attempt landed, can safely resend the identical request with the identical key and get one and only one charge.

## A concrete request

A payment call attaches the key as a header:

    POST /v1/charges HTTP/1.1
    Host: api.example.com
    Authorization: Bearer sk_live_example
    Idempotency-Key: 3f8b1c2a-9d4e-4a17-8b6c-2e5f7a1d0c93
    Content-Type: application/json

    {
      "amount": 4999,
      "currency": "usd",
      "source": "tok_visa",
      "description": "Order 10428"
    }

If the response is lost and the client retries with the same Idempotency-Key value, the server returns the original charge rather than creating a second one.

## Rules that make it work

The key must be unique per distinct operation and reused only for retries of that same operation, never for a genuinely new charge. The server stores each key with its result for a retention window, often 24 hours, long enough to cover retries. Servers commonly bind the key to a hash of the request body, so that reusing a key with a different payload is rejected as a mistake rather than silently returning the old result. With these rules, the client owns retry safety simply by holding one key steady across attempts.
