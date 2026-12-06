# AIKernel.Wasm.Hud 0.4.0

メタデータからHUDシグナルとオーバーレイ注釈を生成します。GPU合成にはAIKernel.Wasm.WebGpuComputeProviderのgpu.hud.compositeパスを使います。

## 導入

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

## 0.1.4からの移行

0.1.4のHUD登録票にはブラウザーのGPUパスも含まれていました。0.4.0のHUD登録票にはシグナルとオーバーレイ注釈の生成を記載しています。
