# buildLTOPreLinkDefaultPipeline

**Sub-pipeline to build the link-time optimization pre-linking pipeline. Note that the LLVM source code indicates that a customized pre-link pipeline should be here, but it currently uses the per module default pipeline. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/IRPassImages/buildLTOPreLinkDefaultPipeline.png?raw=true" />

### Details

- [buildPerModuleDefaultPipeline](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a546f4259efb4e1629d1d14b8757c52c4)(Level,[ThinOrFullLTOPhase::FullLTOPreLink](https://llvm.org/doxygen/namespacellvm.html#a5d737fb4258bb27586a1bffd557fbb49a123c9da36c4ea6b13da1c4dd2e955c3b));

**End of buildLTOPreLinkDefaultPipeline Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l01882](#1)

