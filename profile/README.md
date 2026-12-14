![Small Theorem (SMTH)](./smth.png)

## What survives a rewrite?

We build tools for the people who decide whether a code change is ready to ship. Our goal is to turn the bugs they catch in review into checks the next engineer can run.

Imagine a coding agent rewrites your checkout webhook. You send the same purchase event twice and get one order. The test passes.

**Can the same customer buy again?** A handler that filters duplicates by customer ID passes that test and silently drops the next sale.

<details>
<summary>Try it in Python</summary>

Send purchase A, retry A, then send purchase B. The customer should have two orders.

```python
def orders(events, key):
    seen = set()
    result = []
    for event in events:
        if event[key] not in seen:
            seen.add(event[key])
            result.append(event["purchase"])
    return result

first = {"customer": 7, "purchase": "A"}
second = {"customer": 7, "purchase": "B"}

# Both handlers pass the retry test.
retry = [first, first]
assert orders(retry, "customer") == ["A"]
assert orders(retry, "purchase") == ["A"]

# Only one keeps the second sale.
events = [first, first, second]
for key in ("customer", "purchase"):
    print(key, orders(events, key))

assert orders(events, "purchase") == ["A", "B"]
```

The customer ID gives you `['A']`. The purchase ID gives you `['A', 'B']`.

</details>

Keep those three events, the expected orders, and the reason for the test in your repository. The check still works if you switch models or stop using our tools.
