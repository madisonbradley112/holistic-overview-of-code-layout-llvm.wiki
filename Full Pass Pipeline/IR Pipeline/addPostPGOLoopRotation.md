# addPostPGOLoopRotation

**Helper function to add loop rotation after PGO instrumentation passes are added [[1]](#1).**

### Overview

<img width="854" height="518" alt="graphviz-20" src="https://github.com/user-attachments/assets/090ae779-c54d-4ed2-9170-f5047fe32bfe" />


### Details

| Subpipeline: if ([EnablePostPGOLoopRotation](https://llvm.org/doxygen/namespacellvm.html#a7b6b15530d649d0cb6395dc0eba398d0)) |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([createModuleToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a2386b882f14e23230b0065b7a3617f08)([createFunctionToLoopPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a6c27222501efb9d318bb4d9ab78b0bd9)(LoopRotatePass([EnableLoopHeaderDuplication](https://llvm.org/doxygen/namespacellvm.html#a125c46f62586d0014371f32d1939f9d6) \|\| Level != [OptimizationLevel::Oz](https://llvm.org/doxygen/classllvm_1_1OptimizationLevel.html#a1e916712888d6a2d3952834c126460e7)), /*UseMemorySSA=*/false), PTO.EagerlyInvalidateAnalyses)); |

**End of addPostPGOLoopRotation Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l00833](#1)

