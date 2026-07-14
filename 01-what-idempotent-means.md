# What idempotent means

An operation is idempotent when performing it once and performing it many times produce the same final state. Pressing a normal elevator call button is idempotent: pressing it five times summons the elevator once, exactly as one press would. Setting a value is idempotent; adding to a value is not. The word describes the effect of repetition, not whether the operation changes anything at all.

## The plain definition

Idempotent means safe to repeat. After the first successful run, further identical runs leave the world in the same place. It does not mean the operation has no effect, and it does not mean it returns the identical response body every time. It means the observable state after N runs equals the state after 1 run. That single property is what makes retrying safe.

## Set versus add

The clearest contrast is assignment versus increment. "Set the account balance to 100" is idempotent: run it once or ten times, the balance is 100. "Add 100 to the balance" is not idempotent: run it ten times and the balance climbs by 1000. "Delete record 42" is idempotent, because once it is gone, deleting it again changes nothing. "Create a new order" is not idempotent by default, because each call makes another order.

## Why it is the whole game for retries

Retries exist because callers cannot always tell whether a request succeeded. If the operation is idempotent, that uncertainty is harmless: retry, and at worst you repeat a no-op. If it is not, a retry after a lost response can charge a card twice or ship two packages. So the practical goal is to make state-changing operations behave idempotently, either by their nature or by adding a mechanism, so that a client which is unsure can always safely try again.
