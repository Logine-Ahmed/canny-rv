# Canny Edge Detection on RISC-V

## Team
- Student A: Infrastructure
- Student B: Pipeline
- Student C: Testing and Vectorization

## Requirements
- RISC-V GNU Toolchain (rv64gcv)
- QEMU riscv64-linux-user
- GoogleTest

## Build
make test        # run host-side unit tests
make canny_rv    # cross-compile for RISC-V
make run         # run on QEMU

## Project Phases
1. Environment setup
2. Scalar baseline pipeline
3. Unit testing
4. Compiler optimization sweep
5. Profiling
6. RVV intrinsic optimization
7. Report and presentation
