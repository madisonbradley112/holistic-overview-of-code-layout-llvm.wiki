# addILPOpts

**Allows targets to insert passes that allow for instruction-level parallelism (like if-conversion). RISC-V simply adds the EnableMachineCombiner pass. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addILPOpts.png?raw=true" />


### Details

| Subpipeline: if ([EnableMachineCombiner](https://llvm.org/doxygen/RISCVTargetMachine_8cpp.html#af61e3b73d9d43568caa834ee55305ec1)) |
| ------------------------------------------------------------ |
| addPass(&[MachineCombinerID](https://llvm.org/doxygen/namespacellvm.html#a62834da6fd24fb8766861fafa8c4049e)); |

**End of addILPOpts Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0634](#1)

