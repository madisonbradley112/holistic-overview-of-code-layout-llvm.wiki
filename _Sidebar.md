# [[Home]]

# [[Background and Theory]]

# [[Research Directions]]

# Key code layout passes


# Sub-Pipelines for O0/O1/O2/O3
   * [[buildPerModuleDefaultPipeline]]
      * [[buildO0DefaultPipeline]]
          * [[addPGOInstrPassesForO0]]
          * [[addRequiredLTOPreLinkPasses]]
      * [[buildModuleSimplificationPipeline]]
          * [[addPreInlinerPasses]]
          * [[addPostPGOLoopRotation]]
          * [[addPGOInstrPasses]]
              * [[addPostPGOLoopRotation]]
          * [[buildModuleInlinerPipeline]] 
              * [[buildFunctionSimplificationPipeline]]
                  * [[buildO1FunctionSimplificationPipeline]]
          * [[buildInlinerPipeline]]
              * [[buildFunctionSimplificationPipeline]]
                  * [[buildO1FunctionSimplificationPipeline]]
      * [[buildModuleOptimizationPipeline]]
          * [[addPGOInstrPasses]]
              * [[addPostPGOLoopRotation]]
          * [[addVectorPasses]]
      * [[addAnnotationRemarksPass]]
      * [[addRequiredLTOPreLinkPasses]]

# Sub-pipelines for RISC-V target architecture