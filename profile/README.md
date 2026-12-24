![Small Theorem (SMTH)](./smth.png)

## Small teams. Giant systems.

Small Theorem (SMTH) is an applied research and open source company. We are working toward a day when a handful of people can build, run and own software that takes a giant company today.

Our first product is **SMTH Factory**. It runs coding agents through your steps and stops for your approval. It is an early prototype and isn't public yet.

Our first big test: we switch off a real business app in public, and SMTH Factory has to bring it back without seeing the original source, with its data and its unfinished work. We'll publish what happens, even if it fails.

## What survives a rewrite?

To bring a system back, you have to know what must not change. That is harder than it sounds.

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

Keep those three events, the expected orders, and the reason for the test in your repository. The check still works whichever model or tool you use next.
