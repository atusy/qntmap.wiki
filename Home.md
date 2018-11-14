QntMapの使い方、 [FAQ](./FAQ) などを書き溜めます(主に日本語)。  
ユーザーの皆様も編集にご協力下さい (参考: [Wikiの編集方法](./Wikiの編集方法) )

できるだけ簡便に使えるよう、 [公式マニュアル](https://atusy.github.io/qntmap/) とは細部で異なります。

**注** : 
QntMapはまだv1未満で開発途上です。
予期せぬバグや突然の仕様変更があり得ます。

意見・質問などは [Issues](/atusy/qntmap/issues) にお願いします (日本語可)。

# QntMapのインストール・読み込み

QntMapのインストール・読み込みには `pacman` パッケージが便利です。

`pacman` パッケージをインストールするには下記のコマンドを実行します。  
macOSユーザーは先に [Mac App Store](https://itunes.apple.com/jp/app/xcode/id497799835?mt=12) から `Xcode` をインストールして下さい。

```r
install.packages("pacman")
```

以下のコマンドにより、QntMap ( `qntmap` パッケージ) のインストールと読み込みを行います。 <sup name="a1">[1](#f1)</sup> 

```r
pacman::p_load("atusy/qntmap")
```


## 常に最新版を使いたい場合

以下のコマンドを用います。
[Changelog](https://atusy.github.io/qntmap/news/index.html) を注視して下さい。

```r
p_load_current_gh("atusy/qntmap")
```

# とりあえず結果の欲しい方へ

X線マップの定量にRとQntMapを使うが、分析結果さえ保存されていれば、後は慣れた環境 (EXCEL、MATLAB、Pythonなど) を使うという方を想定しています。

以下のコマンドにより必要なファイルや設定を選択しながらX線マップを定量できます。

```r
library(qntmap)
qntmap()
```

解析結果の保存先は、マッピングデータの入ったディレクトリ中に生成された、以下のディレクトリです。

## `qntmap` ディレクトリ

定量マップをcsv形式とRDS形式にて保存しています。

csv形式は汎用なテキストファイルですので、EXCELやMATLAB、Pythonなどによる集計、ImageJなどによる疑似カラーマップの作成が可能になります。

RDS形式はR言語専用のバイナリ形式で、 `readRDS()` 関数によって読み込めます。

## `clustering` ディレクトリ

クラスター分析結果をpng形式とRDS形式にて保存しています。

png画像を見ることで、どこにどの鉱物が分布しているのか確認できます。

ソフトクラスタリングによるメンバーシップなどを確認したい場合は、 `readRDS()` 関数を用いてRにRDS形式のファイルを読み込みます。


# 注釈

<b name="f1">1</b> `pacman::p_load_gh()` は指定したパッケージがインストールされていれば単に読み込み、されていなければインストールした上で読み込みます。[↩](#a1)
