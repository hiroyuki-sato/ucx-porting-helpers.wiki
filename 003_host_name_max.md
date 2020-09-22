## 概要

`HOST_NAME_MAX` の定義

## masterの問題点

1. macOSには`HOST_NAME_MAX` がない

## 対応

1. `HOST_NAME_MAX`がないの場合、`config.h` で`64`と定義

