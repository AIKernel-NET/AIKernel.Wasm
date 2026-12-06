# AIKernel.Wasm.Hud 0.4.0

Generate HUD signals and overlay annotations from metadata. Use AIKernel.Wasm.WebGpuComputeProvider for GPU composition (the gpu.hud.composite pass).

## Installation

```sh
dotnet new console --framework net11.0 --name WasmSample
cd WasmSample
dotnet add package AIKernel.Wasm.Hud --version 0.4.0
```

```csharp
using AIKernel.Wasm.Hud;
using Microsoft.Extensions.DependencyInjection;

var services = new ServiceCollection();
services.AddAIKernelWasmHud();
```

## Migration from 0.1.4

The 0.1.4 HUD manifest also advertised browser GPU passes. In 0.4.0 the HUD manifest advertises only signal generation and overlay annotations.
