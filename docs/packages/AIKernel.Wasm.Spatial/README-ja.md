# AIKernel.Wasm.Spatial 0.4.0

視覚・聴覚の観測を空間スナップショットにまとめます。このパッケージが提供する機能は空間データの合成です。ブラウザーのGPUによる空間演算はAIKernel.Wasm.WebGpuComputeProviderが提供します。

## 導入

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

## 0.1.4からの移行

移行時は対象フレームワークを.NET 11に更新し、0.4.0を直接参照します。登録票にはこのパッケージが提供する機能を記載しています。
