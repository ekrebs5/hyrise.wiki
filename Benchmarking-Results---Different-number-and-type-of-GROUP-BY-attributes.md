performed on TPCH-table "lineitem", with scale factor 1, using `AggregateSort` operator in microbenchmarks  
always: exactly one aggregate: SUM(quantity)  

strings added in the following order: linestatus, returnflag, commitdate  
ints added in the following order: orderkey, partkey, suppkey  


## AggregateSort
```
1i	284 ms 37 µs
2i	560 ms 846 µs
3i	1 s 119 ms
1s	1s 99ms
2s	2 s 220 ms
3s	3 s 964 ms
```
**NOTE: I suspect those numbers to be misleading, as we might sort much more columns than required. Talk to Jan about that**