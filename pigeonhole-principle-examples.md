# Pigeonhole principle examples in Python

The pigeonhole principle says that if there are more items than containers, at least one container holds two or more items.

Each example below uses only the Python standard library and includes the expected output.

## Example 1: Shared birth months

13 people, 12 birth months. At least two people must share a birth month.

Save as `example1_birthdays.py`:

```python
pigeonholes = 12                       # 12 birth months
birthdays = [1, 5, 3, 12, 7, 1, 9, 4, 10, 6, 11, 2, 8]   # birth month of each of 13 people

seen = set()
for month in birthdays:
    if month in seen:
        print(f"Birth month {month} is shared")
        break
    seen.add(month)

print("More people than months:", len(birthdays) > pigeonholes)
```

**What it does**

- `seen` stores the birth months we have already met.
- The first month that repeats means two people share it. The loop reports it and stops.
- Thirteen people is more than twelve months, so a repeat is guaranteed.

**Expected output**

```
Birth month 1 is shared
More people than months: True
```

Month 1 is January.

## Example 2: Remainders

Any five integers, divided by four. The remainder can only be 0, 1, 2 or 3, so two numbers must leave the same remainder.

Save as `example2_remainders.py`:

```python
numbers = [14, 7, 23, 10, 31]
seen = {}
for n in numbers:
    r = n % 4
    if r in seen:
        print(f"{seen[r]} and {n} both leave remainder {r}")
        break
    seen[r] = n
```

**What it does**

- `n % 4` is the remainder: the number left over after making full groups of four.
  - `14 % 4 = 2`, because 14 is three groups of four with 2 left over.
  - `7 % 4 = 3`, because 7 is one group of four with 3 left over.
  - `23 % 4 = 3`, because 23 is five groups of four with 3 left over.
- If a remainder is already in `seen`, two numbers share it. The code reports both and stops.

**Expected output**

```
7 and 23 both leave remainder 3
```

Seven and twenty-three both have the remainder 3.

## Example 3: Data partitioning and hash collisions

A hash function maps each key to one partition. Here the hash keeps one byte, which gives 256 possible partitions. We map 257 keys, so at least one partition holds two keys.

This is a simplified model that runs in one process. Production systems use more partitions and handle collisions explicitly.

Save as `example3_hash_collisions.py`:

```python
import hashlib

def tiny_hash(text):
    return hashlib.sha256(text.encode()).digest()[0]   # one byte: 256 possible values

seen = {}
for n in range(257):
    key = f"user-{n}"
    h = tiny_hash(key)
    if h in seen:
        print(f"{seen[h]} and {key} both hash to {h}")
        break
    seen[h] = key
```

**What it does**

- `tiny_hash` keeps one byte of a SHA-256 hash, which gives 256 possible values.
- We map keys `user-0` to `user-256`. That is 257 keys.
- The first repeated hash value is a collision: two keys map to the same partition.

**Expected output**

```
user-9 and user-14 both hash to 20
```

## Example 4: Devices competing for addresses in one subnet

The subnet `192.168.1.0/24` has 256 addresses. The network address (`.0`) and the broadcast address (`.255`) are reserved, which leaves 254 usable addresses.

Three hundred devices try to connect. Each device receives the next free address. The remaining devices cannot get a unique address on this network. They are refused, unless a router uses NAT.

Save as `example4_ip_addresses.py`:

```python
import ipaddress

subnet = ipaddress.ip_network("192.168.1.0/24")
usable = [str(ip) for ip in subnet.hosts()]

devices = [f"device-{n}" for n in range(1, 301)]
addresses = {}
refused = []
for i, device in enumerate(devices):
    if i < len(usable):
        addresses[device] = usable[i]
    else:
        refused.append(device)

print(len(usable), "usable addresses")
print(f"{len(refused)} devices cannot get a unique address")
```

**What it does**

- `subnet.hosts()` lists the usable host addresses, from `192.168.1.1` to `192.168.1.254`.
- Each device receives the next free address until the pool is empty.
- Devices that arrive after the pool is empty are placed in `refused`.

**Expected output**

```
254 usable addresses
46 devices cannot get a unique address
```

## Subnet reference

| Prefix | Host bits | Addresses | Usable hosts |
| --- | --- | --- | --- |
| /16 | 16 | 65,536 | 65,534 |
| /24 | 8 | 256 | 254 |
| /26 | 6 | 64 | 62 |
| /30 | 2 | 4 | 2 |
| /31 | 1 | 2 | 2 (point-to-point links, RFC 3021) |
| /32 | 0 | 1 | 1 (a single host, such as a route or firewall rule) |

For /30 and shorter prefixes, the number of usable hosts is the total number of addresses minus two, because the network and broadcast addresses are reserved. /31 and /32 are exceptions: they do not reserve those two addresses.

## Run the examples

```bash
python example1_birthdays.py
python example2_remainders.py
python example3_hash_collisions.py
python example4_ip_addresses.py
```
