# tracemalloc examples

Python's built-in `tracemalloc` module to measure and find memory use.

Requires Python 3.4 or newer.
## Example 1: Measure memory use

Save as `example1_usage.py`:

```python
import tracemalloc

tracemalloc.start()

numbers = [i for i in range(100_000)]

current, peak = tracemalloc.get_traced_memory()
print(f"Using about {current // 1024} KB")

tracemalloc.stop()
```

**What it does**

- `tracemalloc.start()` turns on tracking. From then on, Python records every memory allocation.
- The list comprehension creates a large list, which uses memory.
- `get_traced_memory()` returns the memory in use, in bytes. Dividing by `1024` converts it to kilobytes.
- `tracemalloc.stop()` turns tracking off, so the overhead ends.

**Expected output** (approximate; it varies by Python version)

```
Using about 3900 KB
```

## Example 2: Find where memory grows

Save as `example2_growth.py`:

```python
import tracemalloc

tracemalloc.start()

items = []

def add_item(n):
    items.append("x" * 10_000)

before = tracemalloc.take_snapshot()
for n in range(100):
    add_item(n)
after = tracemalloc.take_snapshot()

for stat in after.compare_to(before, "lineno")[:1]:
    print(stat)
```

**What it does**

- Each call to `add_item` adds a 10 KB string to `items`. The list keeps every string, so memory grows on every call.
- `take_snapshot()` records memory at a moment in time. Here we take one before the loop and one after it.
- `compare_to(before, "lineno")` lists the lines whose memory grew. The top result is the line that grew the most.

**Expected output** (approximate)

```
example2_growth.py:8: size=977 KiB, count=100
```

The top line points to line 8, the `append` call, which is where memory grows.

## Example 3: A simple test for memory growth

Save as `example3_test.py`:

```python
import tracemalloc

def run_task():
    return [str(i) for i in range(1000)]

tracemalloc.start()
run_task()
first, _ = tracemalloc.get_traced_memory()

for _ in range(50):
    run_task()
second, _ = tracemalloc.get_traced_memory()

tracemalloc.stop()
assert second - first < 100 * 1024, "memory grew"
print("no growth detected")
```

**What it does**

- `run_task()` runs once first to warm up, so its one-time setup is not counted.
- The task then runs 50 more times. If memory is released after each run, usage stays flat.
- `assert` fails the test if memory grew by more than 100 KB.

**Expected output**

```
no growth detected
```

## Run the examples

```bash
python example1_usage.py
python example2_growth.py
python example3_test.py
```

##

- `tracemalloc` tracks only memory allocated by Python code. It does not show every byte used by C extensions.
- Tracking adds overhead, so use it for debugging, not in production.
- The numbers in the expected output are approximate and will differ on your machine.
