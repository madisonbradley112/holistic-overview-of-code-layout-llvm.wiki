# buildCoroWrapper

**Helper function to wrap coroutine conditional passes [[1]](#1).**

### Overview

<img width="880" height="614" alt="buildCoroWrapper" src="https://github.com/user-attachments/assets/8ad262fb-3a16-4cc4-a0ce-6a4f31850d3e" />


### Details

-  CoroPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroEarlyPass](https://llvm.org/doxygen/structllvm_1_1CoroEarlyPass.html)());
-  CGPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroSplitPass](https://llvm.org/doxygen/structllvm_1_1CoroSplitPass.html)());
-  CoroPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CoroCleanupPass](https://llvm.org/doxygen/structllvm_1_1CoroCleanupPass.html)());
-  CoroPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([GlobalDCEPass](https://llvm.org/doxygen/classllvm_1_1GlobalDCEPass.html)());

**End of buildCoroWrapper Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l00429](#1)

