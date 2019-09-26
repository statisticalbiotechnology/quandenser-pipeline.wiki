Triqler is a combined identification and quantification error model of label-free protein quantification, written by Lukas Käll and Matthew The at ScilifeLab. It is used as the final analysis software, utilizing the output from Crux and Quandenser. The code for triqler can be found here: [Github repository](https://github.com/statisticalbiotechnology/triqler).

In the pipeline, triqler is executed [here](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/ui/config/run_quandenser.nf#L473).

The following text is from the help message of triqler and what commands you can add before you start a process in the "Advanced Settings" tab.

<details>
    <summary>TRIQLER COMMANDS</summary>

```
Triqler version 0.3.0
Copyright (c) 2018-2019 Matthew The. All rights reserved.
Written by Matthew The (matthew.the@scilifelab.se) in the
School of Engineering Sciences in Chemistry, Biotechnology and Health at the
Royal Institute of Technology in Stockholm.
usage: triqler [-h] [--out_file OUT] [--fold_change_eval F]
               [--decoy_pattern P] [--min_samples N] [--num_threads N]
               [--ttest] [--write_spectrum_quants]
               [--write_protein_posteriors P_OUT]
               [--write_group_posteriors G_OUT]
               [--write_fold_change_posteriors F_OUT]
               IN_FILE

positional arguments:
  IN_FILE               List of PSMs with abundances (not log transformed!)
                        and search engine score. See README for a detailed
                        description of the columns.

optional arguments:
  -h, --help            show this help message and exit
  --out_file OUT        Path to output file (writing in TSV format). N.B. if
                        more than 2 treatment groups are present, suffixes
                        will be added before the file extension. (default:
                        proteins.tsv)
  --fold_change_eval F  log2 fold change evaluation threshold. (default: 1.0)
  --decoy_pattern P     Prefix for decoy proteins. (default: decoy_)
  --min_samples N       Minimum number of samples a peptide needed to be
                        quantified in. (default: 2)
  --num_threads N       Number of threads, by default this is equal to the
                        number of CPU cores available on the device. (default:
                        8)
  --ttest               Use t-test for evaluating differential expression
                        instead of posterior probabilities. (default: False)
  --write_spectrum_quants
                        Write quantifications for consensus spectra. Only
                        works if consensus spectrum index are given in input.
                        (default: False)
  --write_protein_posteriors P_OUT
                        Write raw data of protein posteriors to the specified
                        file in TSV format. (default: )
  --write_group_posteriors G_OUT
                        Write raw data of treatment group posteriors to the
                        specified file in TSV format. (default: )
  --write_fold_change_posteriors F_OUT
                        Write raw data of fold change posteriors to the
                        specified file in TSV format. (default: )
```
</details>