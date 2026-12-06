# AIKernel.Wasm.Perception 0.4.0

Analyze frame or PCM data and produce observations and synthetic sensor data. The resident algorithm library supplies CPU results and kernel descriptors. Browser GPU passes run in the WebGPU provider.

## Installation

```sh
dotnet new console --framework net11.0 --name WasmSample
cd WasmSample
dotnet add package AIKernel.Wasm.Perception --version 0.4.0
```

```csharp
using AIKernel.Wasm.Perception;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddAIKernelWasmPerception();
```

## Migration from 0.1.4

Use the 0.4.0 package directly when migrating from .NET 10. The executable capabilities in the provider manifest belong to this package.
