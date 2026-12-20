# mochi_modules/myberry_test

Dependency-free C shared library that exercises the dynalib bridge
(`node_modules/dynalib` + `mochinode_dynalib` + `libdynalib`).

- **Orientation**: native demo library, loaded through `dynalib`
- **Status**: verified - run `examples/dynalib_myberry_test.js`
- **Entry point**: none (plain exported C functions, no engine plugin ABI)

## Layout

```
mochi_modules/myberry_test/
├── README.md
├── manifest.json
└── lib/myberry_test_x86_64.dll
```

The source lives at `native/myberry_test.c`.

## Build

```bash
gcc -shared -O2 -std=gnu11 \
  -o mochi_modules/myberry_test/lib/myberry_test_x86_64.dll \
  native/myberry_test.c
```

## Exports (ABI matrix)

| Export | Shape |
|---|---|
| `myberry_add` | i32(i32, i32) |
| `myberry_fib` | i64(i32) |
| `myberry_fmul` | f64(f64, f64) |
| `myberry_fsum3` | f64(f64, f64, f64) |
| `myberry_mix64` | u64(u64) |
| `myberry_version` | ptr(void) |
| `myberry_greet` | ptr(ptr) |
| `myberry_strlen` | i32(ptr) |
| `myberry_char_at` | i32(ptr, i32) |
| `myberry_count_upper` | i32(ptr) |
| `myberry_sum_ints` | i32(ptr, i32) |
