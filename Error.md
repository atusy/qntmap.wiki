# Error in file(con, "r") : cannot open the connection 

必要なファイルが足りません。

## `.qnt/.cnd/elemw.cnd`

`.qnt/.cnd/elemw.cnd` がない場合は必要な情報を記載したファイルを手動で作成して下さい。

分析した元素の順番に応じて、行ごとに値と識別子をスペース区切りで入力します
([例](https://gist.github.com/atusy/f1577b67b8874c9e915941c0725d0e22))。

```
6 BG+[mm]
7 BG-[mm]
10 Pk t
5 BG t
```

# Error in mutate_impl(.data, dots) : Evaluation error: Unable to open file after 5 attempts (error 3)

ファイル名やフォルダ名に日本語など2バイト文字を使わないようにして下さい。

# サイズ 112.0 Mb のベクトルを割り当てることができません 

メモリ (RAM) 不足によるエラーです。

Rを含む全てのアプリケーションを終了の上、Rを再起動しても発生する場合はRAMの増設をご検討下さい。

メモリを節約した実装の提案も歓迎します。
