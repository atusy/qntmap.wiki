過去の質問のまとめです。

# どのファイルが必要？

# fine phaseを指定すると何が変わる？

[`find_centers()`](https://atusy.github.io/qntmap/reference/find_centers.html)
や
[`quantify()`](https://atusy.github.io/qntmap/reference/quantify.html)
には、
`fine_phase`
という引数があります。

ここには、マッピング時のビーム径よりも細粒な傾向にある相を指定します。

## `find_centers()` 

この関数はクラスターのセントロイドを初期化します。

## `quantify()`

この関数はX線マップに

## `qntmap()`

対話モードの `qntmap()` でも

> Specify phases tending to be finer than mapping probe diameter.

として、同様に細粒な傾向にある相の指定が促されます。

現在のところ、セントロイド初期化には用いず、quantify()

# エラーが出た

1. [Error](./Error) から、対処法の結論の出た既報のエラーを確認して下さい。
1. [Issues](/atusy/qntmap/issues) にて、対処法を検討されていないか確認して下さい。
1. 未報であれば、 [Issues](/atusy/qntmap/issues) にご報告下さい。

# 警告が出た

1. [Warning](./Warning) から、対処法の結論の出た既報のエラーを確認して下さい。
1. [Issues](/atusy/qntmap/issues) にて、対処法を検討されていないか確認して下さい。
1. 未報であれば、 [Issues](/atusy/qntmap/issues) にご報告下さい。
