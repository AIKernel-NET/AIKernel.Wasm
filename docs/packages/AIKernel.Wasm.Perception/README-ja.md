# AIKernel.Wasm.Perception 0.4.0

フレームやPCM音声から観測値と合成センサーのデータを生成します。演算ライブラリはCPUの結果とカーネル記述子を返します。ブラウザーのGPU処理はWebGPU Providerが担当します。

## 導入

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

## 0.1.4からの移行

移行時は対象フレームワークを.NET 11に更新し、0.4.0を直接参照します。登録票にはこのパッケージが提供する機能を記載しています。
