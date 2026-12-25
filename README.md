# IgbToolbar - 配置したのに表示されない

`IgbToolbar` を `IgbDataChart` と組み合わせて表示するサンプルです。
`IgbToolbar` は、チャートと連携させて使用するコンポーネントで、チャートを操作するためのツールバーを表示します。
`Program.cs` で `AddIgniteUIBlazor()` を引数なしで呼び出していると、`IgbToolbar` を配置しても、ツールバーは表示されません。このとき、ビルドエラーも実行時エラーも発生しません。
このサンプルでは、ツールバーとチャートの連携に必要なモジュールを `AddIgniteUIBlazor` の引数に指定して、ツールバーを表示しています。

[ライブデモ](https://igjp-kb-blazor.github.io/KB80000_IgbToolbar_NotDisplayed/)で、動作を試せます。

## ポイント

- [Program.cs](Program.cs): `AddIgniteUIBlazor` の引数に、`IgbToolbarModule` と、データチャート側のモジュール (`IgbDataChartToolbarModule`、`IgbDataChartInteractivityModule`、`IgbDataChartCategoryTrendLineModule`) を指定しています。`IgbToolbarModule` だけでは、ツールバーは表示されません。
- [App.razor](App.razor): `IgbToolbar` の `Target` プロパティに、連携先の `IgbDataChart` の参照を指定しています。チャートの参照は初回の描画後に得られるため、`OnAfterRender` で再描画し、`Target` に反映しています。

## 実行方法

.NET SDK (バージョン 11 以降) をインストールした環境で、Visual Studio でソリューション ([KB80000_BlazorWasmApp1.slnx](KB80000_BlazorWasmApp1.slnx)) を開いて実行します。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
