# addPreEmitPass

**Implemented by targets that want to run passes right before emitting machine code. [[1]](#1).**

### Overview

<img src="https://github.com/madisonbradley112/cmput680/blob/main/subpipelineGraphs/MachinePassImages/addPreEmitPass.png?raw=true" />


### Details

| Subpipeline: if (TM->getOptLevel() >= [CodeGenOptLevel::Default](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a7a1920d61156abc05a60135aefe8bc67) && [EnableRISCVCopyPropagation](https://llvm.org/doxygen/RISCVTargetMachine_8cpp.html#aab219e28b61b68315474ef1e16d4aeb0)) |
| ------------------------------------------------------------ |
| addPass([createMachineCopyPropagationPass](https://llvm.org/doxygen/namespacellvm.html#ae3d36829312751f45f383b1c4f95a52e)(true)); |

| Subpipeline: if (TM->getOptLevel() >= [CodeGenOptLevel::Default](https://llvm.org/doxygen/namespacellvm.html#a8ec1bf8d7b792ca9fac56f8514db18d2a7a1920d61156abc05a60135aefe8bc67)) |
| ------------------------------------------------------------ |
| addPass([createRISCVLateBranchOptPass](https://llvm.org/doxygen/namespacellvm.html#ab8276bc6b0df248ef610e190547a52ed)()); |

- addPass([createRISCVIndirectBranchTrackingPass](https://llvm.org/doxygen/namespacellvm.html#a9880948b76c573cb65b779dc99df264e)());
- addPass(&[BranchRelaxationPassID](https://llvm.org/doxygen/namespacellvm.html#a6efaf90f46371b2a436e3d95530491fe));
- addPass([createRISCVMakeCompressibleOptPass](https://llvm.org/doxygen/namespacellvm.html#a74cb2ba499a28130da348235c347a571)());

**End of addPreEmitPass Helper Function**



## References

[1] [https://llvm.org/doxygen/RISCVTargetMachine_8cpp_source.html#0550](#1)

