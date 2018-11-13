# Error in file(con, "r") : cannot open the connection 

必要なファイルが足りません。

今のところ、

`.qnt/.cnd/elemw.cnd`

がない場合が報告されています。



# Error in mutate_impl(.data, dots) : Evaluation error: Unable to open file after 5 attempts (error 3)

ファイル名やフォルダ名に日本語など2バイト文字を使わないようにして下さい。

# サイズ 112.0 Mb のベクトルを割り当てることができません 

メモリ (RAM) 不足によるエラーです。

Rを含む全てのアプリケーションを終了の上、Rを再起動しても発生する場合はRAMの増設をご検討下さい。

メモリを節約した実装の提案も歓迎します。
