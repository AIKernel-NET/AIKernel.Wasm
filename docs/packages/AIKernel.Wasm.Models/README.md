# AIKernel.Wasm.Models 0.4.0

Dispatch a model's WGSL kernel through the configured WebGPU compute provider. Bindings are indexed from zero and must be contiguous. Give each output a distinct name for readback.

## Installation

```sh
dotnet new console --framework net11.0 --name WasmSample
cd WasmSample
dotnet add package AIKernel.Wasm.Models --version 0.4.0
```

```csharp
using AIKernel.Wasm.Models;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddAIKernelWasmModels();
```

## Migration from 0.1.4

Use the 0.4.0 package directly when migrating from .NET 10. The executable capabilities in the provider manifest belong to this package.
