# addPGOInstrPassesForO0

**Helper function to add instrumentation passes to collect data for profile-guided optimizations, specifically for O0 (eg. PGOInstrumentationUse). Very similar to addPGOInstrPasses, just without loop rotation and different options for the InstrProfilingLoweringPass. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/addPGOInstrPassesForO0.png?raw=true" />


### Details

| Subpipeline: if (!RunProfileGen)                             |
| ------------------------------------------------------------ |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(PGOInstrumentationUse(ProfileFile, ProfileRemappingFile, IsCS, FS)); |
| MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(RequireAnalysisPass<ProfileSummaryAnalysis, Module>()); |
| **If !RunProfileGen, helper function ends here.**            |

- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(PGOInstrumentationGen(IsCS ? [PGOInstrumentationType::CSFDO](https://llvm.org/doxygen/namespacellvm.html#a405905ea235b6f5793566aa1411d2b85a9222f28c4f27830f496c4de2b5150733): [PGOInstrumentationType::FDO](https://llvm.org/doxygen/namespacellvm.html#a405905ea235b6f5793566aa1411d2b85ad4ad311ebee92dc0993538d111f45b15)));
-  MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstrProfilingLoweringPass([Options](https://llvm.org/doxygen/LVOptions_8cpp.html#ab4088b7a11f3cbc38ac16a6e9c72494e), IsCS));

**End of addPGOInstrPassesForO0 Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l00885](#1)

