performed in `hyriseConsole` on tpch tables with scale factor 1

executed query:  
```
SELECT o_orderkey, o_orderpriority, SUM(l_quantity) as TotalQuantity
FROM lineitem, orders
WHERE o_orderkey = l_orderkey
GROUP BY  o_orderkey, o_orderpriority
```

Results:  
```
HashJoin + SortAggregate 13 s 983 ms
HashJoin + HashAggregate 4 s 353 ms
SortMergeJoin + SortAggregate 2 s 796 ms
SortMergeJoin + HashAggregate 6 s 871 ms
```