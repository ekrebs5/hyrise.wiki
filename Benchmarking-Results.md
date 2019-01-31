#AggregateSort  
`SELECT l_receiptdate, SUM(l_quantity) FROM lineitem GROUP BY l_receiptdate;`  
```2554 rows total
Execution info: [PARSE: 20 µs 400 ns, SQL TRANSLATE: 219 µs 930 ns, OPTIMIZE: 96 µs 180 ns, LQP TRANSLATE: 67 µs 97 ns,EXECUTE: 7 s 722 ms (wall time) | QUERY PLAN CACHE HITS: 0/1 statement(s)]```

#presorted
Execution info: [PARSE: 19 µs 550 ns, SQL TRANSLATE: 195 µs 343 ns, OPTIMIZE: 91 µs 147 ns, LQP TRANSLATE: 96 µs 147 ns, EXECUTE: 486 ms 288 µs (wall time) | QUERY PLAN CACHE HITS: 0/1 statement(s)]

#hash
Execution info: [PARSE: 20 µs 390 ns, SQL TRANSLATE: 182 µs 430 ns, OPTIMIZE: 77 µs 70 ns, LQP TRANSLATE: 62 µs 813 ns, EXECUTE: 784 ms 114 µs (wall time) | QUERY PLAN CACHE HITS: 0/1 statement(s)]
