# XamDataGrid XAMLで列を固定する方法

XamDataGrid の列を、XAML で左端に固定するサンプルです。
固定したい `Field` の `FixedLocation` に `FixedToNearEdge` を指定します。右端に固定するときは `FixedToFarEdge` を指定します。

詳しい解説は、KB 記事「[XamDataGrid XAMLで列を固定する方法](https://kb.jp.infragistics.com/?p=6902)」を参照してください。

## ポイント

- [MainWindow.xaml](KB6902-SampleApp1/MainWindow.xaml): `ID` フィールドに `FixedLocation="FixedToNearEdge"` を指定しています。
- [MainWindowViewModel.cs](KB6902-SampleApp1/MainWindowViewModel.cs): 表示する人物のデータを作ります。

## 実行方法

Visual Studio でソリューション `KB6902-SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 21.1 のアセンブリ (`InfragisticsWPF4.DataPresenter.v21.1` など) を参照しています。リポジトリにはアセンブリを含めていないので、Infragistics WPF をインストールしてから参照を解決してください。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
