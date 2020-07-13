To run the pipeline:

1: Select "Choose MS files" and select the files you want to run

<body>
  <div class="header">
  <img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/Run_pipeline/1.PNG" align='center' width="700"/>
  <img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/Run_pipeline/2.PNG" align='center' width="700"/>
  </div>
</body>
<br/><br/>

2: If you run the "Full pipeline" (in tab Edit workflow) you will need to add a database (a fasta file with possible peptides / proteins) and also label each file, where you group replicates or test groups. If you only run the MSconvert or Quandenser pipeline, you will not need to add these. To delete files, simply select the files you want to delete and press the "delete" key on your keyboard and/or remove the text from the row. To label faster cohorts, right-click on the "label" column and add a regex pattern to label against, which will take the last group as a match. Example: adding "A" in this case labels all "A" files with A.

<img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/Run_pipeline/3.PNG" width="700" />


2: If you run the "Full pipeline" (in tab Edit workflow) you will need to add a database (a fasta file with possible peptides / proteins) and also label each file, where you group replicates or test groups. If you only run the MSconvert or Quandenser pipeline, you will not need to add these. To delete files, simply select the files you want to delete and press the "delete" key on your keyboard and/or remove the text from the row. To label faster cohorts, right-click on the "label" column and add a regex pattern to label against, which will take the last group as a match. Example: adding "A" in this case labels all "A" files with A.

<img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/Run_pipeline/3.PNG" width="700" />

3: Adjust parameters
Full = msconvert (if any non-mzML files) + quandenser + crux + triqler. Requires a fasta file + labels + MS files
Quandenser = msconvert (if any non-mzML files) + quandenser. Requires only MS files
MSconvert = msconvert (all files choosen, even mzML files)

Boxcar conversion:
Enable conversion of [boxcar files](https://www.nature.com/articles/s41592-018-0003-5?platform=hootsuite). Will skip files which are not boxcar automatically.

Max forks:
The maximum amount of parallel processes. 0 means "unlimited" parallel processes and are usually used for HPC.
MSconvert is recommended to run about 2 cores per file, resulting in 8 cores can handle 4-5 files.
Boxcar conversion is mostly RAM limited. Uses about 2GB per core per file and 1 core per file.
Quandenser is mostly RAM limited. About 10-12GB per parallel process.

Tree parallelization:
Side-option. True is recommended (As much parallelization as possible). False might be useful if you are debugging or are having problems in step 3.

<img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/Run_pipeline/4.PNG" width="700" />

4: Adjust "Advanced" settings if needed.

Publish:
Copy the work files to the output directory

Output directory label:
If the output label is "run", if you do multiple runs in the same output directory, the pipeline will add successive runs in the output directory like "run_0" and "run_1" sharing the same work directory.



<img src="https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/dev/doc/wiki/Run_pipeline/5.PNG" width="700" />

5: When done, go back to the first tab and press "run". The files will then be added to the output directory. Note that the work directory needs to be manually deleted when done!!
