performed on TPCH-table "lineitem", with scale factor 1, using `AggregateSort` operator in microbenchmarks  
always: exactly one aggregate: SUM(quantity)  

strings added in the following order: linestatus, returnflag, commitdate  
ints added in the following order: orderkey, partkey, suppkey  


## AggregateSort
```
1s:      3134746225  
2s:      6765101637  
3s:     13982697372  
1i:      1294928746  
2i:      7903828251  
3i:     11738461375  
```
**NOTE: I suspect those numbers to be misleading, as we might sort much more columns than required. Talk to Jan about that**