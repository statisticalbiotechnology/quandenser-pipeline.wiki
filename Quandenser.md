In the pipeline, Quandenser is executed [here](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/ui/config/run_quandenser.nf#L184).

The following text is from the help message of quandenser and what commands you can add before you start a process in the "Advanced Settings" tab.

<details>
    <summary>QUANDENSER COMMANDS</summary>

```
Quandenser version 0.02.0, Build Date May 27 2019 14:51:11
Copyright (c) 2015-17 Matthew The. All rights reserved.
Written by Matthew The (matthew.the@scilifelab.se) in the
School of Biotechnology at the Royal Institute of Technology in Stockholm.

Usage:

  quandenser -b <batch_file_list> -f <output_directory>

Options:
 -h
 --help                                 Display this message
 -b <filename>
 --batch <filename>                     File with spectrum files to be processed 
                                        in batch, one per line
 -f <path>
 --output-folder <path>                 Writable folder for output files 
                                        (default: 'Quandenser_output')
 -a <name>
 --prefix <name>                        Output files will be prefixed as e.g. 
                                        <prefix>.clusters_p10.tsv (default: 
                                        'Quandenser')
 -m <name>
 --max-missing <name>                   Maximum number of missing values in the 
                                        quantification row (default: numFiles / 
                                        4)
 -v <int>
 --verbatim <int>                       Set the verbatim level (lowest: 0, 
                                        highest: 5, default: 3).
 -o <filename>
 --spec-out <filename>                  Path to output file for the consensus 
                                        spectra, the infix ".part<x>" will be 
                                        added before the extension. All output 
                                        file formats supported by ProteoWizard 
                                        are valid (default: 
                                        <output-folder>/consensus_spectra/<prefi
                                        x>.consensus.ms2)
 -t <value>
 --percolator-test-fdr <value>          False discovery rate threshold for 
                                        evaluating best cross validation result 
                                        and reported end result (default: 0.02).
 -F <value>
 --percolator-train-fdr <value>         False discovery rate threshold to define 
                                        positive examples in training. Set to 
                                        testFDR if 0 (default: 0.02).
 -M <value>
 --dinosaur-memory <value>              Memory available for Dinosaur. String 
                                        should consist of a number followed by a 
                                        "G" for gigabytes or "M" for megabytes 
                                        (default: 24000M).
 -n <int>
 --dinosaur-threads <int>               Maximum number of threads available for 
                                        Dinosaur (default: 4).
 -p <double>
 --maracluster-pval-threshold <double>  Set log(p-value) threshold for 
                                        MaRaCluster MS/MS clustering (default: 
                                        -10.0).
 -z <double>
 --maracluster-mz-tol <double>          Mass tolerance for clustering fragment 
                                        spectra with MaRaCluster in ppm 
                                        (default: 20.0).
 -P <double>
 --align-mz-tol <double>                Mass tolerance for matching features 
                                        between runs in ppm (default: 20.0).
 -r <double>
 --align-rtime-tol <double>             Retention time tolerance for matching 
                                        feature between runs in number of 
                                        standard deviations of the retention 
                                        time alignment (default: 10.0).
 -I <double>
 --intensity-score-cut <double>         Intensity score ratio cut-off relative 
                                        to the highest intensity score per 
                                        cluster (lowest: 0.0, highest: 1.0, 
                                        default: 0.5).
 -l <double>
 --ft-link-cut <double>                 Posterior error probability cut-off for 
                                        matching features between runs (lowest: 
                                        0.0, highest: 1.0, default: 0.25).
 -c <int>
 --ft-link-candidates <int>             Number of candidates to consider for 
                                        matching features between runs (default: 
                                        2).
 -B <double>
 --target-search-threshold <double>     Minimum posterior error probability for 
                                        re-searching for a feature with a 
                                        targeted search. Setting this to 1.0 
                                        will cause the targeted search to be 
                                        skipped (lowest: 0.0, highest: 1.0, 
                                        default: 0.05).
```

</details>

A modified Quandenser from [this branch](https://github.com/statisticalbiotechnology/quandenser/tree/quandenser-pipeline) is used inside the pipeline. It has been modified to be able to run some parts in parallel, aided by the Nextflow pipeline, by splitting up the parallelization into two parts. In the image below, these parts are hightlighted. In the pipeline, Quandenser is split up into 4 parts and quandenser_parallel_1 is the first part. In the image, the red ring at the left and is "fully" parallelizable, meaning each mzML file can be processed at the same time. The next part, quandenser_parallel_2 reads all files from quandenser_parallel_1 and runs it through Maracluster and the MS2 clustering, which is not run in parallel. quandenser_parallel_3 could only be "partially" parallelized, due to Quandenser uses a minimum spanning tree strategy to align the retention times of the different mass spectrometry runs, meaning it forms an internal dependency structure. However, at every level of the tree each branch can be processed independently, which we utilize in this part. quandenser_parallel_4 runs through the whole internal pipeline and builds the consensus spectra.

![alt text](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/doc/thesis/pictures/quandenser-internal.png "Quandenser internal pipeline")


To make this work in the pipeline, some measures had to be taken.

quandenser_parallel_3 needs to work with a shared directory, so each process has access to all files the previous processes in the tree has created, thus quandenser_parallel_3 share a directory called `percolator_$RANDOMKEY` in the work directory (The random key is to be able to run several parallel processes, without interfering).