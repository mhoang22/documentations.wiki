Workflow https://github.com/PacificBiosciences/HiFi-somatic-WDL/blob/main/hifisomatic.wdl employs 2 SV callers: Severus and Savana. 
By default, run Severus, not run SAVANA (Boolean run_savana = false).

## About Severus
Github: https://github.com/KolmogorovLab/Severus

### Input
+ Required:
+ Highly recommended
+ For Tumor-only runs


This workflow https://github.com/PacificBiosciences/HiFi-somatic-WDL/blob/main/hifisomatic.wdl ( https://github.com/PacificBiosciences/HiFi-somatic-WDL/blob/main/tasks/structural_variants.wdl ) requires trf_bed. 

=> I could either create (touch) a blank trf_bed, or modify the workflow to make this input optional. 


For my purpose, 