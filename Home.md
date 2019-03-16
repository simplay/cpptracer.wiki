# Autoformat code

Use clang-format:
E.g. `clang-format -i src/**/*.cpp`

To preserve a custom formatting, wrap a code section as follows:

```cpp
// clang-format off
return (
  foo,
  bar,
  baz
);
// clang-format on
```


# Debugging

Initially create a debug build via `cmake .. -DCMAKE_BUILD_TYPE=Debug`.

## Runtime

Use `gdb`

For example

```
gdb --args main.x 100 100 5 1
```

## Memory

Use valgrind: http://valgrind.org/docs/manual/quick-start.html

For example

```
valgrind --leak-check=yes ./main.x 100 100 5 1
```