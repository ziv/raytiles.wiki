## Binding Build

Pass the parameter to compile raylib as shared library:

```shell
cmake -B cmake-build-binding -DRAYTILES_BINDINGS_MODE=ON
```

Build the target:

```shell
cmake --build cmake-build-binding --config Release
```