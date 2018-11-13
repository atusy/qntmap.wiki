QntMapの使い方、FAQを貯めていきます(主に日本語)。

# インストール

devtoolsパッケージをインストールしていない方はまず、

```r
install.packages("devtools")
```

を実行して下さい。

その後、以下のコマンドにてQntMapをインストールできます。

```r
devtools::install_github("atusy/qntmap")
```

# とりあえず結果が欲しい

以下のコマンドにより必要なファイルや設定を選択しながらX線マップを定量できます。

```r
library(qntmap)
qntmap()
```

解析終了後、マッピングデータを保存しているディレクトリ中に以下のディレクトリが生成され、


- `qntmap` ディレクトリ
- `clustering`
鉱物の分布を知りたい方は、マッピングデータの保存されたディレクトリ
