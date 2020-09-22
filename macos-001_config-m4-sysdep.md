## 概要

`config/m4/sysdep.m4` の修正

## masterの問題点

1. timer_createの存在確認をしてlibrtがあるか確認、なければエラーとしている
2. epollはLinux固有のヘッダだが無条件に`#include`している
3. `CPU_ZERO` があるか確認してない場合エラーとしている

## 対応

1. timer_createの存在確認をしてlibrtがない場合は警告のみ出力するように
2. epollがある場合、`HAVE_SYS_EPOLL_H`を定義するように
3. `CPU_ZERO` がない場合は警告を表示
