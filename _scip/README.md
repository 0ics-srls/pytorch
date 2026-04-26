# SCIP indexing for pytorch

This branch ships a pre-built `compile_commands.json` captured with
`bear -- cmake --build build --target torch_cpu` after a CUDA-OFF /
distributed-OFF / MKL-OFF cmake configure to keep the build feasible.
