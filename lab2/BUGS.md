# Bugs Found

## crash.c
Bug:
NULL pointer dereference

How Found:
Used gdb and checked pointer value.

Fix:
Allocated valid memory / removed invalid access.

---

## buggy_sum.c
Bug:
Off-by-one error

How Found:
Used gdb breakpoint and checked loop index.

Fix:
Changed <= to <

---

## leak.c
Bug:
Memory leak

How Found:
Valgrind leak-check.

Fix:
Added free(buf)

---

## use_after_free.c
Bug:
Use-after-free

How Found:
Valgrind invalid read warning.

Fix:
Do not access memory after free().
