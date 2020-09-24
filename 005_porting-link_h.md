## 概要

以下のファイルの修正(二つに分けた方が良いかも)

* `src/ucs/debug/debug.c`
* `src/ucs/sys/module.c`

## masterの問題点

1. `src/ucs/debug/debug.c`: LinuxとmacOSでシグナルの番号体系が異なる
2. `src/ucs/sys/module.c`: dlinfoを使ったバックトレース機能がmacOSにはない(多分)


## 対応

1. `src/ucs/debug/debug.c`: macOS用のシグナルの定義
2. `src/ucs/sys/module.c`: dlinfoを部分の無効化(macOSではとりあえずバックトレース未サポート)
