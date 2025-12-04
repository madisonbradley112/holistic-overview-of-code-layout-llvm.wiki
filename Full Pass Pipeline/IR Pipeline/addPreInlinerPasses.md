# addPreInlinerPasses

**Helper function to add passes that should run before inlining to the optimization pipelines (eg. dead code elimination) [[1]](#1).**

### Overview


<img width="1182" height="806" alt="graphviz-19" src="https://github.com/user-attachments/assets/b12e0381-c250-4b73-9cc2-b58f269e3a4d" />


### Details


- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SROAPass([SROAOptions::ModifyCFG](https://llvm.org/doxygen/namespacellvm.html#af4e437674a39417056e3028415053139acaaa9d6e801d3edf358e569e31d9f59c)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(EarlyCSEPass());
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(SimplifyCFGPass(SimplifyCFGOptions().convertSwitchRangeToICmp(true)));
- FPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(InstCombinePass());
- [invokePeepholeEPCallbacks](https://llvm.org/doxygen/classllvm_1_1PassBuilder.html#a992749181a4f666d5192eda4300b70cc)(FPM, Level);
- CGPipeline.addPass([createCGSCCToFunctionPassAdaptor](https://llvm.org/doxygen/namespacellvm.html#a705c81498da25a438c1c2f8e802e6229)(std::move(FPM), PTO.EagerlyInvalidateAnalyses));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(std::move(MIWP));
- MPM.[addPass](https://llvm.org/doxygen/classllvm_1_1PassManager.html#a3b988beeca0390fa8fa653d17bded384)(GlobalDCEPass());

**End of addPreInlinerPasses Helper Function**



## References

[1] [https://llvm.org/doxygen/PassBuilderPipelines_8cpp_source.html#l00794](#1)

