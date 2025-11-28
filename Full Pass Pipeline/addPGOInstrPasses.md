# addPGOInstrPasses

**Helper function to add instrumentation passes to collect data for profile-guided optimizations (eg. PGOInstrumentationUse) [[1]](#1).**

### Overview

<img width="1142" height="518" alt="graphviz-21" src="https://github.com/user-attachments/assets/02ea9bc3-5ac7-433d-a000-3500d7bd2eb9" />


### Details

| Subpipeline: if (!RunProfileGen)                             |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(PGOInstrumentationUse(ProfileFile, ProfileRemappingFile, IsCS, FS)); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(RequireAnalysisPass<ProfileSummaryAnalysis, Module>()); |
| **If !RunProfileGen, helper function ends here.**            |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(PGOInstrumentationGen(IsCS ? [PGOInstrumentationType::CSFDO](https://llvm.org/doxygen/namespacellvm.html#a405905ea235b6f5793566aa1411d2b85a9222f28c4f27830f496c4de2b5150733): [PGOInstrumentationType::FDO](https://llvm.org/doxygen/namespacellvm.html#a405905ea235b6f5793566aa1411d2b85ad4ad311ebee92dc0993538d111f45b15)));
- addPostPGOLoopRotation(MPM, Level);
-  MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstrProfilingLoweringPass([Options](https://llvm.org/doxygen/LVOptions_8cpp.html#ab4088b7a11f3cbc38ac16a6e9c72494e), IsCS));

**End of addPGOInstrPasses Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l00846](#1)

