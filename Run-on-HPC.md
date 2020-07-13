To run on HPC clusters:

1: Select "Edit workflow"

<img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/HPC/1.PNG" width="700" />

2: Change profile from "local" to "cluster

<img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/HPC/2.PNG" width="700" />

3: Edit times for each process as well as the additional arguments (add account etc)

<img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/HPC/3.PNG" width="700" />

The default values are the "recommended" times and cores for each process. Please note that larger cohorts, larger files and/or boxcar files might require more time per process, which needs to be adjusted.

4: Select which workload manager to use (Note: Mostly SLURM has been tested)

<img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/HPC/4.PNG" width="700" />

5: Go back to MSfiles and press "run"

<img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/HPC/5.PNG" width="700" />
