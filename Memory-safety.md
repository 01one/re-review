# Memory Safety Essentials

## run

Tested with GCC 13 on Linux.

```bash
gcc -std=c11 -g -Wall -Wextra -fsanitize=address,undefined file.c -o demo
./demo
```

> Files ending in `_bad.c` contain bugs on purpose. Use them only for learning. Sanitizer output below is shortened, and addresses will differ on your machine.

## Contents

- [1. Stack and heap](#1-stack-and-heap)
- [2. Ring buffer](#2-ring-buffer)
- [3. Buffer overflow](#3-buffer-overflow)
- [4. Off-by-one](#4-off-by-one)
- [5. Use-after-free](#5-use-after-free)
- [6. Double free](#6-double-free)
- [7. Memory leak](#7-memory-leak)
- [8. Integer overflow](#8-integer-overflow)
- [9. Format strings](#9-format-strings)
- [10. Wiping secrets](#10-wiping-secrets)
- [11. Bounds-checked buffer](#11-bounds-checked-buffer)
- [Safe code checklist](#safe-code-checklist)
- [Build flags](#build-flags)
- [When something goes wrong](#when-something-goes-wrong)

## 1. Stack and heap

### `layout.c`

`sizeof` on a pointer gives the pointer size, not the buffer size.

```c
#include <stdio.h>
#include <stdlib.h>

int global_counter = 5;                 /* data segment */
int zero_array[100];                    /* BSS segment  */

int main(void) {
    int local[4] = {1, 2, 3, 4};        /* stack */
    int *heap = malloc(4 * sizeof *heap);   /* heap */
    if (heap == NULL) return 1;         /* malloc can fail */

    printf("stack array : %zu bytes\n", sizeof local);
    printf("heap pointer: %zu bytes (NOT the buffer size)\n", sizeof heap);
    free(heap);
    return 0;
}
```

Output:

```text
stack array : 16 bytes
heap pointer: 8 bytes (NOT the buffer size)
```

## 2. Ring buffer

### `ring.c`

A fixed-size buffer that rejects new items when full.

```c
#include <stdio.h>
#include <stdbool.h>
#include <stddef.h>
#define CAP 4

typedef struct { int data[CAP]; size_t head, count; } Ring;

static bool push(Ring *r, int v) {
    if (r->count == CAP) return false;          /* full: reject */
    r->data[(r->head + r->count) % CAP] = v;
    r->count++;
    return true;
}
static bool pop(Ring *r, int *out) {
    if (r->count == 0) return false;            /* empty */
    *out = r->data[r->head];
    r->head = (r->head + 1) % CAP;
    r->count--;
    return true;
}
int main(void) {
    Ring r = {0};
    for (int i = 1; i <= 5; i++)
        printf("push %d: %s\n", i, push(&r, i) ? "ok" : "FULL");
    int v;
    while (pop(&r, &v)) printf("pop %d\n", v);
    return 0;
}
```

Output:

```text
push 1: ok
push 2: ok
push 3: ok
push 4: ok
push 5: FULL
pop 1
pop 2
pop 3
pop 4
```

## 3. Buffer overflow

### `overflow_bad.c`

**Broken:** `"Example"` needs 8 bytes, but `name` has room for 4.

```c
#include <stdio.h>
#include <string.h>

int main(int argc, char **argv) {
    char name[4];              /* room for 4 bytes */
    const char *input = argc > 1 ? argv[1] : "Example";
    strcpy(name, input);        /* BUG: no length check */
    printf("%s\n", name);
    return 0;
}
```

Output:

```text
ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7fd87c100024
WRITE of size 8 at 0x7fd87c100024 thread T0
SUMMARY: AddressSanitizer: stack-buffer-overflow asan_interceptors.cpp:563 in strcpy
```

### `overflow_fixed.c`

**Fixed:** `snprintf` never writes past the capacity, and a long input is reported.

```c
#include <stdio.h>
#include <stdbool.h>

static bool copy_name(char *dst, size_t cap, const char *src) {
    int n = snprintf(dst, cap, "%s", src);      /* never writes past cap */
    return n >= 0 && (size_t)n < cap;           /* false = it was cut off */
}
int main(void) {
    char name[8];
    const char *inputs[] = {"Example", "Example long user name"};
    for (int i = 0; i < 2; i++) {
        if (copy_name(name, sizeof name, inputs[i]))
            printf("ok: %s\n", name);
        else
            printf("error: name too long\n");
    }
    return 0;
}
```

Output:

```text
ok: Example
error: name too long
```

## 4. Off-by-one

### `offbyone_bad.c`

**Broken:** `i <= n` writes one item too many. Use `i < n`.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int n = 5;
    int *a = malloc(n * sizeof *a);
    if (!a) return 1;
    for (int i = 0; i <= n; i++)    /* BUG: use <, not <= */
        a[i] = i;
    printf("%d\n", a[0]);
    free(a);
    return 0;
}
```

Output:

```text
ERROR: AddressSanitizer: heap-buffer-overflow on address 0x503000000054
WRITE of size 4 at 0x503000000054 thread T0
SUMMARY: AddressSanitizer: heap-buffer-overflow offbyone_bad.c:9 in main
```

## 5. Use-after-free

### `uaf_bad.c`

**Broken:** memory is read after it was freed.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int *balance = malloc(sizeof *balance);
    if (!balance) return 1;
    *balance = 100;
    free(balance);
    printf("%d\n", *balance);   /* BUG: use-after-free */
    return 0;
}
```

Output:

```text
ERROR: AddressSanitizer: heap-use-after-free on address 0x502000000010
READ of size 4 at 0x502000000010 thread T0
SUMMARY: AddressSanitizer: heap-use-after-free uaf_bad.c:9 in main
```

## 6. Double free

### `doublefree_bad.c`

**Broken:** the same memory is freed twice. Give each allocation one owner.

```c
#include <stdlib.h>

int main(void) {
    char *p = malloc(16);
    char *alias = p;            /* second pointer to the same memory */
    free(p);
    free(alias);                /* BUG: double free */
    return 0;
}
```

Output:

```text
ERROR: AddressSanitizer: attempting double-free on 0x502000000010 in thread T0:
SUMMARY: AddressSanitizer: double-free asan_malloc_linux.cpp:52 in free
```

## 7. Memory leak

### `leak_bad.c`

**Broken:** the early return skips `free`.

```c
#include <stdlib.h>
#include <string.h>

static int process(const char *text) {
    char *copy = malloc(strlen(text) + 1);
    if (!copy) return -1;
    strcpy(copy, text);
    if (copy[0] == '#')
        return 0;               /* BUG: returns without free */
    free(copy);
    return 1;
}
int main(void) {
    for (int i = 0; i < 3; i++) process("# comment line");
    return 0;
}
```

Output:

```text
ERROR: LeakSanitizer: detected memory leaks
Direct leak of 45 byte(s) in 3 object(s) allocated from:
SUMMARY: AddressSanitizer: 45 byte(s) leaked in 3 allocation(s).
```

### `leak_fixed.c`

**Fixed:** one cleanup path frees everything.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* one exit path: all cleanup in one place */
static int process(const char *text) {
    int result = -1;
    char *copy = NULL, *work = NULL;

    copy = malloc(strlen(text) + 1);
    if (!copy) goto cleanup;
    strcpy(copy, text);                 /* safe: size measured first */
    work = calloc(64, 1);
    if (!work) goto cleanup;

    result = copy[0] == '#' ? 0 : 1;
cleanup:
    free(work);                         /* free(NULL) is safe */
    free(copy);
    return result;
}
int main(void) {
    printf("%d %d\n", process("# comment"), process("data"));
    return 0;
}
```

Output:

```text
0 1
```

## 8. Integer overflow

### `intover.c`

Check before multiplying `count * size`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

static void *alloc_array(size_t count, size_t size) {
    if (size != 0 && count > SIZE_MAX / size)   /* overflow check */
        return NULL;
    return malloc(count * size);
}
int main(void) {
    size_t huge = SIZE_MAX / 4 + 2;
    printf("unchecked size = %zu bytes (wrapped!)\n", huge * 4);
    void *p = alloc_array(huge, 4);
    printf("checked alloc  = %s\n", p ? "allocated" : "rejected");
    free(p);
    return 0;
}
```

Output:

```text
unchecked size = 4 bytes (wrapped!)
checked alloc  = rejected
```

## 9. Format strings

### `format.c`

Never use outside input as the format argument.

```c
#include <stdio.h>

int main(void) {
    const char *user = "100%s sure";  /* input from outside */
    /* BAD:  printf(user);   treats input as a format    */
    printf("%s\n", user);          /* GOOD: input is only data */
    return 0;
}
```

Output:

```text
100%s sure
```

## 10. Wiping secrets

### `secrets.c`

`explicit_bzero` (Linux) is not removed by the compiler. Other copies of a secret may still exist.

```c
#define _DEFAULT_SOURCE
#include <stdio.h>
#include <string.h>

int main(void) {
    char password[32] = "example-secret";
    printf("using secret of length %zu\n", strlen(password));
    explicit_bzero(password, sizeof password);  /* compiler cannot remove this */
    printf("after wipe: %d\n", password[0]);
    return 0;
}
```

Output:

```text
using secret of length 14
after wipe: 0
```

## 11. Bounds-checked buffer

### `safebuf.c`

Keeps length and capacity with the data, and checks for overflow.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <stdint.h>
#include <stdbool.h>

typedef struct { unsigned char *data; size_t len, cap; } Buffer;

static bool buf_append(Buffer *b, const void *src, size_t n) {
    if (n == 0) return true;
    if (n > SIZE_MAX - b->len) return false;            /* overflow */
    size_t need = b->len + n;
    if (need > b->cap) {
        size_t cap = b->cap ? b->cap : 16;
        while (cap < need) {
            if (cap > SIZE_MAX / 2) { cap = need; break; }
            cap *= 2;
        }
        unsigned char *p = realloc(b->data, cap);
        if (!p) return false;                           /* old data is kept */
        b->data = p;
        b->cap = cap;
    }
    memcpy(b->data + b->len, src, n);
    b->len = need;
    return true;
}
static void buf_free(Buffer *b) {
    free(b->data);
    *b = (Buffer){0};                   /* no dangling pointer */
}
int main(void) {
    Buffer b = {0};
    for (int i = 0; i < 5; i++)
        if (!buf_append(&b, "hello ", 6)) { buf_free(&b); return 1; }
    printf("len=%zu cap=%zu\n", b.len, b.cap);
    buf_free(&b);
    buf_free(&b);                       /* safe to call twice */
    return 0;
}
```

Output:

```text
len=30 cap=32
```

## Safe code checklist

- Treat all outside input as untrusted
- Keep length and capacity with every buffer
- Check the result of `malloc` and I/O
- With `realloc`, store the result in a temporary variable first
- Give every allocation one clear owner
- Fail closed, with least privilege
- Run tests, fuzzing and static analysis in CI

## Build flags

| When | Flags |
| --- | --- |
| Always | `-Wall -Wextra -Werror` |
| Testing | `-fsanitize=address,undefined` |
| Release | `-O2 -D_FORTIFY_SOURCE=2 -fstack-protector-strong` |
| Release | `-fPIE -pie -Wl,-z,relro,-z,now` |

Release flags make attacks harder, but they do not remove bugs. With `-Werror`, the `_bad.c` examples that trigger warnings will not compile.

## When something goes wrong

1. Report privately to the security team.
2. Keep the evidence, with limited access.
3. Contain: disable, limit or roll back.
4. Reproduce in a separate test environment.
5. Fix the root cause and add a regression test.
6. Release, monitor and rotate exposed secrets.

## References

- Microsoft Security Response Center, 2019: [A proactive approach to more secure code](https://msrc.microsoft.com/blog/2019/07/a-proactive-approach-to-more-secure-code). About 70% of the vulnerabilities Microsoft assigns a CVE each year are memory safety issues.
- The Chromium Projects: [Memory safety](https://chromium.org/Home/chromium-security/memory-safety). Around 70% of high severity security bugs are memory unsafety problems (912 high or critical bugs since 2015).
- OpenSSL: [Security advisory, 7 April 2014](https://wiki.openssl.org/index.php/SECADV_20140407). A missing bounds check in the TLS heartbeat extension could reveal up to 64k of memory.
- CERT/CC: [Vulnerability note VU#720951](https://kb.cert.org/vuls/id/720951). Heartbleed, CVE-2014-0160.

The Microsoft and Chromium figures describe the periods those teams studied, not today's numbers.
