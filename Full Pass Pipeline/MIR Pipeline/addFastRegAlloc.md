# addFastRegAlloc

**Adds the minimal set of target-independent passes needed to do fast register allocation [[1]](#1)[[2]](#2).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addFastRegAlloc.png?raw=true" />


### Details

-  addPass(&[InitUndefID](https://llvm.org/doxygen/namespacellvm.html#a19f0d598a96bac224de3572f125e1e1b));
-  [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[PHIEliminationID](https://llvm.org/doxygen/namespacellvm.html#ae50f7215c4832bcfb5ffb377f964e061));
-  [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)(&[TwoAddressInstructionPassID](https://llvm.org/doxygen/namespacellvm.html#adcdd39e0229ebb0b23f143d644d2d1f7));
-  [addRegAssignAndRewriteFast](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a662881e8843762cf5faebe3885d8f482)();

**End of addFastRegAlloc Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0622](#1)

[2] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l01458](#2)

