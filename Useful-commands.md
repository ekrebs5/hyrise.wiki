## Building

`cmake -DCMAKE_BUILD_TYPE=Release -DENABLE_NUMA_SUPPORT=Off -DENABLE_JIT_SUPPORT=Off -DCMAKE_CXX_COMPILER_LAUNCHER=ccache ..`

## Profiling
`valgrind --tool=callgrind --instr-atstart=no ./cmake-build-release/hyrisePlayground 1`