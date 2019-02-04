- performed on custom generated tables with 1/2/3 int/string column, according to the benchmark
- always: exactly one aggregate: SUM(agg), where agg is a int column with random values ranging from 1 to 100
- values for group by columns have the same random value range
- this leads to up to 100, 10k, 1mio possible different group by groups

## AggregateSort
```
1i	284 ms 37 µs
2i	560 ms 846 µs
3i	1 s 119 ms
1s	1s 99ms
2s	2 s 220 ms
3s	3 s 964 ms
```
## AggregateHash
```
1i	71 ms 213
2i	180 ms 52 µs
3i	918 ms 400 µs
1s	100 ms 329 µs
2s	221 ms 375 µs
3s	1 s 135 ms
```