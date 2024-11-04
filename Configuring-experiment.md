Each shell file in <SPS>-scripts folder contains environment variables that can be tweaked to configure experiments. `2_<sps>_start.sh` contains two environment variables. 
1. `NUM_STREAMS` (1 for SST, 2 for MST)
2. `PROCESSING_GUARANTEE` (Each SPS has a different string. See script.)

`3_experiment_start.sh` has one necessary environment variable, `NUM_STREAMS`, that must match the variable defined in the previous steps. The rest of the variables can be changed to run different experiments.