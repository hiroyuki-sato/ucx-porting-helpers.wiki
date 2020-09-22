## 概要

`progress64` の導入

## masterの問題点

1. macOSには`pthread_spin_lock` がない

## 対応

1. progress64のp64_spin_lockを代わりに利用する修正

## 対応詳細

* configureに`--with-progress64` というオプションを導入した
* progress64がある場合、`HAVE_PROGRESS64`をdefineするようにした
