# [[Home]]

# [[Background and Theory]]

# [[Research Directions]]

# Key code layout passes


# Pass sub-pipelines
## Most relevant sub-pipeline for O0/O1/O2/O3
   * [[buildPerModuleDefaultPipeline]]
      * [[buildO0DefaultPipeline]]
      * [[buildModuleSimplificationPipeline]]
      * [[buildModuleOptimizationPipeline]]
      * [[addAnnotationRemarksPass]]
      * [[addRequiredLTOPreLinkPasses]]
## All sub-pipelines
   * [[buildO1FunctionSimplificationPipeline]]
   * [[buildFunctionSimplificationPipeline]]
   * [[buildInlinerPipeline]]
   * [[buildModuleInlinerPipeline]]
   * [[buildModuleSimplificationPipeline]]
      * [[addPreInlinerPasses]]
      * [[addPGOInstrPasses]]
      * [[addPostPGOLoopRotation]]
   * [[buildModuleOptimizationPipeline]]
      * [[addPGOInstrPasses]]
      * [[addVectorPasses]]
   * [[buildPerModuleDefaultPipeline]]
      * [[addAnnotationRemarksPass]]
      * [[addRequiredLTOPreLinkPasses]]
   * [[buildFatLTODefaultPipeline]]
      * [[addAnnotationRemarksPass]]
   * [[buildThinLTOPreLinkDefaultPipeline]]
      * [[addAnnotationRemarksPass]]
      * [[addRequiredLTOPreLinkPasses]]
   * [[buildThinLTODefaultPipeline]]
      * [[addAnnotationRemarksPass]]
   * [[buildLTOPreLinkDefaultPipeline]]
      * [[addAnnotationRemarksPass]]
   * [[buildLTODefaultPipeline]]
      * [[addAnnotationRemarksPass]]
      * [[addVectorPasses]]
      * [[addPGOInstrPasses]]
   * [[buildO0DefaultPipeline]]
      * [[addPGOInstrPassesForO0]]
      * [[addRequiredLTOPreLinkPasses]]
   * [[buildDefaultAAPipeline]]