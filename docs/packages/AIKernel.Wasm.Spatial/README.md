# AIKernel.Wasm.Spatial 0.4.0

Combine visual and auditory observations into a spatial snapshot. This package exposes the spatial composition service. The browser GPU spatial pass is provided by AIKernel.Wasm.WebGpuComputeProvider.

## Installation

```sh
dotnet new console --framework net11.0 --name WasmSample
cd WasmSample
dotnet add package AIKernel.Wasm.Spatial --version 0.4.0
```

```csharp
using AIKernel.Wasm.Spatial;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddAIKernelWasmSpatialCognition();
```

## Migration from 0.1.4

Use the 0.4.0 package directly when migrating from .NET 10. The executable capabilities in the provider manifest belong to this package.
