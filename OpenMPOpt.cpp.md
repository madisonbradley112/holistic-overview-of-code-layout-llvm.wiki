# OpenMPOpt.cpp

### Location in Source
- [Addition to `PassBuilderPipelines.cpp`](https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l01928)
- [Pass source code](https://llvm.org/doxygen/OpenMPOpt_8cpp_source.html)

### Sub-pipeline
- [BuildLTODefaultPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#ab319565ffed9e4cb2aff1aa78847ec2d)

### Prerequisites to add to pipeline
This pass is always added to the pipeline. However, it is a quick no-op unless [containsOpenMP()](https://llvm.org/doxygen/OpenMPOpt_8cpp_source.html#l05922) returns true.

### Description

### Theoretical background

### External references

