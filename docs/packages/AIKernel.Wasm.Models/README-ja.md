# AIKernel.Wasm.Models 0.4.0

設定したWebGPU Providerを通じてモデルのWGSLカーネルを実行します。バインディング番号は0から連続させ、読み戻す出力には一意の名前を付けます。

## 導入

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

## 0.1.4からの移行

移行時は対象フレームワークを.NET 11に更新し、0.4.0を直接参照します。登録票にはこのパッケージが提供する機能を記載しています。
