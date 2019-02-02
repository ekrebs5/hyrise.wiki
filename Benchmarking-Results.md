Executed SQL Query (TPCH-1, with hard-coded date):
```
SELECT
     l_returnflag,
     l_linestatus,
     sum(l_quantity) as sum_qty,
     sum(l_extendedprice) as sum_base_price,
     sum(l_extendedprice*(1-l_discount)) as sum_disc_price,
     sum(l_extendedprice*(1-l_discount)*(1+l_tax)) as sum_charge,
     avg(l_quantity) as avg_qty,
     avg(l_extendedprice) as avg_price,
     avg(l_discount) as avg_disc,
     count(*) as count_order
FROM
     lineitem
WHERE
     l_shipdate <= '1998-12-01'
GROUP BY
     l_returnflag, l_linestatus
ORDER BY
     l_returnflag, l_linestatus
```



Unencoded, Unsortiert, Sort  
Execution info: [PARSE: 117 µs 410 ns, SQL TRANSLATE: 377 µs 624 ns, OPTIMIZE: 419 µs 396 ns, LQP TRANSLATE: 369 µs 893 ns, EXECUTE: 9 s 156 ms (wall time) | QUERY PLAN CACHE HITS: 0/1 statement(s)]

Dictionary, Unsortiert, Sort  
Execution info: [PARSE: 32 µs 970 ns, SQL TRANSLATE: 149 µs 339 ns, OPTIMIZE: 173 µs 507 ns, LQP TRANSLATE: 60 µs 458 ns, EXECUTE: 8 s 783 ms (wall time) | QUERY PLAN CACHE HITS: 0/1 statement(s)]

Unencoded, Sortiert, Sort  
Execution info: [PARSE: 139 µs 240 ns, SQL TRANSLATE: 350 µs 933 ns, OPTIMIZE: 417 µs 857 ns, LQP TRANSLATE: 12 ms 528 µs, EXECUTE: 1 s 855 ms (wall time) | QUERY PLAN CACHE HITS: 0/1 statement(s)]