## Binding Build

Pass the parameter to compile raylib as shared library:

```shell
cmake -B cmake-build-binding -DRAYTILES_BINDINGS_MODE=ON
```

Build the target:

```shell
cmake --build cmake-build-binding --config Release
```


## Components

```mermaid
---
config:
  theme: redux
  layout: dagre
  look: neo
---
flowchart TB
    A(["Request Resource"]) --> B{"In Flight?"}
    B -- yes --> n1(["Future"])
    B -- no --> D["Enqueue Resource Job"]
    D --> n1
```