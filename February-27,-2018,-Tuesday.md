* Liya, Jack discuss FACS RNA-seq data
  * YABBY14 genes are enriched with FACS sorting against control
  * WUS is not
  * Link to workflow: [yabby](https://www.sciapps.org/?wf_id=yabby), [wus](https://www.sciapps.org/?wf_id=wus), [control](https://www.sciapps.org/?wf_id=control) 
* Action
  * Check YFP expression by constructing pseudo genome and gene
* Liya, Xiaofei separate meeting
  * No much progress after three weeks
  * Visualization
    * Difference between ChipSEEK and HOMER annotation
      * Seems like ChipSEEK is ignoring the gene that overlaps with the peak and chooses a nearby peak to annotate
    * Shared PCA script but not singularity based
  * Documentation
    * Should be documented as two tutorials
    * Focus on science instead of platform
    * One for preprocessing
    * Another one for Chip-seq
      * Steps for one replicate
      * Build sub-workflow
      * Repeat the workflow for other replicates and controls
      * Combine or merge for following steps
      * Summary and illustrate how to apply to new data
  * Not discussed
    * Improving app interface (parameter description)
    * Convert Homer output for another tool, score column is not right