![Small Theorem (SMTH). Small teams. Giant systems.](./smth-banner.png)

## Small teams. Giant systems.

Small Theorem (SMTH) builds for AI agents and the people who use them. We find out where agents fail, then build what helps. We are working toward a day when a handful of people can build, run and own software that takes a giant company today.

Our first product is **SMTH Factory**. It runs coding agents through your steps and stops for your approval. It is an early prototype and isn't public yet.

Our first big test: we cut the connection to GitHub, and a team of coding agents and one person have to keep building, reviewing and merging. When the connection comes back, every change that person approved has to reach GitHub, once. We'll publish what happens, even if it fails.

## What survives a rewrite?

When agents change a system, no work may get lost or arrive twice. That is harder than it sounds.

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
