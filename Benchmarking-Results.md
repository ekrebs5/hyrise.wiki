#AggregateSort  
`SELECT l_receiptdate, SUM(l_quantity) FROM lineitem GROUP BY l_receiptdate;`  
```2554 rows total
Execution info: [PARSE: 20 µs 400 ns, SQL TRANSLATE: 219 µs 930 ns, OPTIMIZE: 96 µs 180 ns, LQP TRANSLATE: 67 µs 97 ns, EXECUTE: 7 s 722 ms (wall time) | QUERY PLAN CACHE HITS: 0/1 statement(s)]```