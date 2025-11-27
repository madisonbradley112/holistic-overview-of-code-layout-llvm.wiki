# addRequiredLTOPreLinkPasses

**Helper function to simply add the canonicalization of aliases pass and the name anonymization pass [[1]](#1).**

### Overview
<img width="945" height="518" alt="graphviz-17" src="https://github.com/user-attachments/assets/fe4aa71c-2907-4a95-b4f3-dcfd8d538ac4" />


### Details

-  MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([CanonicalizeAliasesPass](https://llvm.org/doxygen/classllvm_1_1CanonicalizeAliasesPass.html)());
-  MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)([NameAnonGlobalPass](https://llvm.org/doxygen/classllvm_1_1NameAnonGlobalPass.html)());

**End of addAnnotationRemarksPass Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l00789](#1)

