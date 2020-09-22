## 概要

* `src/ucs/memory/rcache.c` の修正


## masterの問題点

以下の修正

```
UCS: Force cast for avoiding compiler error on macOS.

  CC       memory/libucs_la-rcache.lo
memory/rcache.c:625:56: error: incompatible pointer types passing 'uint64_t *'
      (aka 'unsigned long long *') to parameter of type 'unsigned long *'
      [-Werror,-Wincompatible-pointer-types]
  ...ucs_sys_get_pfn(region->super.start, 1, &ucs_rcache_region_pfn(region));
                                             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/path/to/openucx/ucx/src/ucs/sys/sys.h:345:45: note: passing
      argument to parameter 'data' here
                             unsigned long *data);
                                            ^
1 error generated.

```

## 対応

キャストの追加

