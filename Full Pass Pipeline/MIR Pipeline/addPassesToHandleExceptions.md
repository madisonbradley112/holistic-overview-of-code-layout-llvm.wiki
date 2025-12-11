# addPassesToHandleExceptions

**Add passes to lower exception handling for codegen. [[1]](#1) .**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPassesToHandleExceptions.png?raw=true" />

### Details

| Subpipeline: if (MCAI->[getExceptionHandlingType](https://llvm.org/doxygen/classllvm_1_1MCAsmInfo.html#af2741cb32381997a1e0f074f63d977ae)() == [ExceptionHandling::SjLj](https://llvm.org/doxygen/namespacellvm.html#a2ca3855108426698ff21517a7c884c84a0f60fd9b862dff366e18e32c6d98d96b)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createSjLjEHPreparePass](https://llvm.org/doxygen/namespacellvm.html#abda3c737924193601f045b9480874e0a)([TM](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a0e43f614336b22347dfdb6f20ea792df))); |
| **Pass continues; falls through to DwarfEHPass**             |

| Subpipeline: if (MCAI->[getExceptionHandlingType](https://llvm.org/doxygen/classllvm_1_1MCAsmInfo.html#af2741cb32381997a1e0f074f63d977ae)() == [ExceptionHandling::DwarfCFI](https://llvm.org/doxygen/namespacellvm.html#a2ca3855108426698ff21517a7c884c84ab4fe87e4046ecd1f9f3d96bbf63822b3)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createDwarfEHPass](https://llvm.org/doxygen/namespacellvm.html#a8e33faaeec388b3f1d2ef37ebafd2827)([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)())); |
| **Pass ends here**                                           |

| Subpipeline: if (MCAI->[getExceptionHandlingType](https://llvm.org/doxygen/classllvm_1_1MCAsmInfo.html#af2741cb32381997a1e0f074f63d977ae)() == [ExceptionHandling::ARM](https://llvm.org/doxygen/namespacellvm.html#a2ca3855108426698ff21517a7c884c84a47f45e65244c17ec9fa8771a5c6d60e1)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createDwarfEHPass](https://llvm.org/doxygen/namespacellvm.html#a8e33faaeec388b3f1d2ef37ebafd2827)([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)())); |
| **Pass ends here**                                           |

| Subpipeline: if (MCAI->[getExceptionHandlingType](https://llvm.org/doxygen/classllvm_1_1MCAsmInfo.html#af2741cb32381997a1e0f074f63d977ae)() == [ExceptionHandling::AIX](https://llvm.org/doxygen/namespacellvm.html#a2ca3855108426698ff21517a7c884c84a7e6bb0931a72759d39514aa924b420bc)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createDwarfEHPass](https://llvm.org/doxygen/namespacellvm.html#a8e33faaeec388b3f1d2ef37ebafd2827)([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)())); |
| **Pass ends here**                                           |

| Subpipeline: if (MCAI->[getExceptionHandlingType](https://llvm.org/doxygen/classllvm_1_1MCAsmInfo.html#af2741cb32381997a1e0f074f63d977ae)() == [ExceptionHandling::ZOS](https://llvm.org/doxygen/namespacellvm.html#a2ca3855108426698ff21517a7c884c84a1e96588966115565402c00e156423f65)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createDwarfEHPass](https://llvm.org/doxygen/namespacellvm.html#a8e33faaeec388b3f1d2ef37ebafd2827)([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)())); |
| **Pass ends here**                                           |

| Subpipeline: if (MCAI->[getExceptionHandlingType](https://llvm.org/doxygen/classllvm_1_1MCAsmInfo.html#af2741cb32381997a1e0f074f63d977ae)() == [ExceptionHandling::WinEH](https://llvm.org/doxygen/namespacellvm.html#a2ca3855108426698ff21517a7c884c84ae06fc7407f764e5ccf2e67ccbe17accd)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createWinEHPass](https://llvm.org/doxygen/namespacellvm.html#ab56d73c71f6c23b7ac5317c56b7668c5)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createDwarfEHPass](https://llvm.org/doxygen/namespacellvm.html#a8e33faaeec388b3f1d2ef37ebafd2827)([getOptLevel](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#a4c36a5c58e6e55c962d2d9bed0bb3ba7)())); |
| **Pass ends here**                                           |

| Subpipeline: if (MCAI->[getExceptionHandlingType](https://llvm.org/doxygen/classllvm_1_1MCAsmInfo.html#af2741cb32381997a1e0f074f63d977ae)() == [ExceptionHandling::Wasm](https://llvm.org/doxygen/namespacellvm.html#a2ca3855108426698ff21517a7c884c84af93da81fd23e2eeaf8de29b04bb2399f)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createWinEHPass](https://llvm.org/doxygen/namespacellvm.html#ab56d73c71f6c23b7ac5317c56b7668c5)(/*DemoteCatchSwitchPHIOnly=*/true)); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createWasmEHPass](https://llvm.org/doxygen/namespacellvm.html#a2e3202e3e25efe8178b58d87510bd243)()); |
| **Pass ends here**                                           |

| Subpipeline: if (MCAI->[getExceptionHandlingType](https://llvm.org/doxygen/classllvm_1_1MCAsmInfo.html#af2741cb32381997a1e0f074f63d977ae)() == [ExceptionHandling::None](https://llvm.org/doxygen/namespacellvm.html#a2ca3855108426698ff21517a7c884c84a6adf97f83acf6453d4a6a4b1070f3754)) |
| ------------------------------------------------------------ |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createLowerInvokePass](https://llvm.org/doxygen/namespacellvm.html#a73866a00fb633fea123b83d0dec2c073)()); |
| [addPass](https://llvm.org/doxygen/classllvm_1_1TargetPassConfig.html#ab2ca200281996a1a8bc064d21d4aa238)([createUnreachableBlockEliminationPass](https://llvm.org/doxygen/namespacellvm.html#afc8974caff64726541f6ac3e2ba9a34d)()); |
| **Pass ends here**                                           |

**End of addPassesToHandleExceptions Helper Function**



## References

[1] [https://llvm.org/doxygen/TargetPassConfig_8cpp_source.html#l00913](#1)

