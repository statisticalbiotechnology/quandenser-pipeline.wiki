Crux toolkit is an open-source mass spectrometry analysis toolkit used to analyse MS2 spectra. In the pipeline, 3 commands are used and can be modified in the "Advanced Settings" tab in the GUI.

In the pipeline, all crux tools are executed [here](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/ui/config/run_quandenser.nf#L450).

* crux tide-index: INFORMATION HERE
* crux tide-search: INFORMATION HERE
* crux percolator: INFORMATION HERE

The following text are from the help messages from the the crux toolkit and what commands you can add before you start a process in the "Advanced Settings" tab.

<details>
    <summary>CRUX TIDE-INDEX COMMANDS</summary>

```
USAGE:                                                                                                                                                                                   
                                                                                                                                                                                         
  crux tide-index [options] <protein fasta file> <index name>                                                                                                                            
                                                                                                                                                                                         
REQUIRED ARGUMENTS:                                                                                                                                                                      
                                                                                                                                                                                         
  <protein fasta file> The name of the file in FASTA format from which to                                                                                                                
  retrieve proteins.                                                                                                                                                                     
                                                                                                                                                                                         
  <index name> The desired name of the binary index.                                                                                                                                     
                                                                                                                                                                                         
OPTIONAL ARGUMENTS:                                                                                                                                                                      
                                                                                                                                                                                         
  [--allow-dups T|F]                                                                                                                                                                     
     Prevent duplicate peptides between the target and decoy databases. When set                                                                                                         
     to "F", the program keeps all target and previously generated decoy                                                                                                                 
     peptides in memory. A shuffled decoy will be re-shuffled multiple times to                                                                                                          
     avoid duplication. If a non-duplicated peptide cannot be generated, the                                                                                                             
     decoy is skipped entirely. When set to "T", every decoy is added to the                                                                                                             
     database without checking for duplication. This option reduces the memory                                                                                                           
     requirements significantly. Default = false.                                                                                                                                        
  [--clip-nterm-methionine T|F]                                                                                                                                                          
     When set to T, for each protein that begins with methionine, tide-index                                                                                                             
     will put two copies of the leading peptide into the index, with and without                                                                                                         
     the N-terminal methionine. Default = false.                                                                                                                                         
  [--cterm-peptide-mods-spec <string>]                                                                                                                                                   
     Specifies C-terminal static and variable mass modifications on peptides.                                                                                                            
     Specify a comma-separated list of C-terminal modification sequences of the                                                                                                          
     form: X+21.9819 Default = <empty>.                                                                                                                                                  
  [--custom-enzyme <string>]                                                                                                                                                             
     Specify rules for in silico digestion of protein sequences. Overrides the                                                                                                           
     enzyme option. Two lists of residues are given enclosed in square brackets                                                                                                          
     or curly braces and separated by a |. The first list contains residues                                                                                                              
     required/prohibited before the cleavage site and the second list is                                                                                                                 
     residues after the cleavage site. If the residues are required for                                                                                                                  
     digestion, they are in square brackets, '[' and ']'. If the residues                                                                                                                
     prevent digestion, then they are enclosed in curly braces, '{' and '}'. Use                                                                                                         
     X to indicate all residues. For example, trypsin cuts after R or K but not                                                                                                          
     before P which is represented as [RK]|{P}. AspN cuts after any residue but                                                                                                          
     only before D which is represented as [X]|[D]. To prevent the sequences                                                                                                             
     from being digested at all, use [Z]|[Z]. Default = <empty>.                                                                                                                         
  [--decoy-format none|shuffle|peptide-reverse|protein-reverse]                                                                                                                          
     Include a decoy version of every peptide by shuffling or reversing the                                                                                                              
     target sequence or protein. In shuffle or peptide-reverse mode, each                                                                                                                
     peptide is either reversed or shuffled, leaving the N-terminal and                                                                                                                  
     C-terminal amino acids in place. Note that peptides appear multiple times                                                                                                           
     in the target database are only shuffled once. In peptide-reverse mode,                                                                                                             
     palindromic peptides are shuffled. Also, if a shuffled peptide produces an overlap with the target or decoy database, then the peptide is re-shuffled                                                                                                          
     up to 5 times. Note that, despite this repeated shuffling, homopolymers                                                                                                             
     will appear in both the target and decoy database. The protein-reverse mode
     reverses the entire protein sequence, irrespective of the composite
     peptides. Default = shuffle.
  [--decoy-prefix <string>]
     Specifies the prefix of the protein names that indicate a decoy. Default =
     decoy_.
  [--digestion full-digest|partial-digest|non-specific-digest]
     Specify whether every peptide in the database must have two enzymatic
     termini (full-digest) or if peptides with only one enzymatic terminus are
     also included (partial-digest). Default = full-digest.
  [--enzyme no-enzyme|trypsin|trypsin/p|chymotrypsin|elastase|clostripain|cyanogen-bromide|iodosobenzoate|proline-endopeptidase|staph-protease|asp-n|lys-c|lys-n|arg-c|glu-c|pepsin-a|ela
stase-trypsin-chymotrypsin|custom-enzyme]
     Specify the enzyme used to digest the proteins in silico. Available enzymes
     (with the corresponding digestion rules indicated in parentheses) include
     no-enzyme ([X]|[X]), trypsin ([RK]|{P}), trypsin/p ([RK]|[]), chymotrypsin
     ([FWYL]|{P}), elastase ([ALIV]|{P}), clostripain ([R]|[]), cyanogen-bromide
     ([M]|[]), iodosobenzoate ([W]|[]), proline-endopeptidase ([P]|[]),
     staph-protease ([E]|[]), asp-n ([]|[D]), lys-c ([K]|{P}), lys-n ([]|[K]),
     arg-c ([R]|{P}), glu-c ([DE]|{P}), pepsin-a ([FL]|{P}),
     elastase-trypsin-chymotrypsin ([ALIVKRWFY]|{P}). Specifying --enzyme
     no-enzyme yields a non-enzymatic digest. Warning: the resulting index may
     be quite large. Default = trypsin.
  [--isotopic-mass average|mono]
     Specify the type of isotopic masses to use when calculating the peptide
     mass. Default = mono.
  [--keep-terminal-aminos N|C|NC|none]
     When creating decoy peptides using decoy-format=shuffle or
     decoy-format=peptide-reverse, this option specifies whether the N-terminal
     and C-terminal amino acids are kept in place or allowed to be shuffled or
     reversed. For a target peptide "EAMPK" with decoy-format=peptide-reverse,
     setting keep-terminal-aminos to "NC" will yield "EPMAK"; setting it to "C"
     will yield "PMAEK"; setting it to "N" will yield "EKPMA"; and setting it to
     "none" will yield "KPMAE". Default = NC.
  [--mass-precision <integer>]
     Set the precision for masses and m/z written to sqt and text files. Default
     = 4.
  [--max-length <integer>]
     The maximum length of peptides to consider. Default = 50.
  [--max-mass <float>]
     The maximum mass (in Da) of peptides to consider. Default = 7200.
  [--max-mods <integer>]
     The maximum number of modifications that can be applied to a single
     peptide. Default = 255.
  [--min-length <integer>]
     The minimum length of peptides to consider. Default = 6.
  [--min-mass <float>]
     The minimum mass (in Da) of peptides to consider. Default = 200.
  [--min-mods <integer>]
     The minimum number of modifications that can be applied to a single
     peptide. Default = 0.
  [--missed-cleavages <integer>]
     Maximum number of missed cleavages per peptide to allow in enzymatic
     digestion. Default = 0.
  [--mod-precision <integer>]
     Set the precision for modifications as written to .txt files. Default = 2.
  [--mods-spec <string>]
     Expression for static and variable mass modifications to include. Specify a
     comma-separated list of modification sequences of the form:
     C+57.02146,2M+15.9949,1STY+79.966331,... Default = C+57.02146.
  [--nterm-peptide-mods-spec <string>]
     Specifies N-terminal static and variable mass modifications on peptides.
     Specify a comma-separated list of N-terminal modification sequences of the
     form: 1E-18.0106,C-17.0265 Default = <empty>.
  [--output-dir <string>]
     The name of the directory where output files will be created. Default =
     crux-output.
  [--overwrite T|F]
     Replace existing files if true or fail when trying to overwrite a file if
     false. Default = false.
  [--parameter-file <string>]
     A file containing parameters.  Default = <empty>.
  [--peptide-list T|F]
     Create in the output directory a text file listing of all the peptides in
     the database, along with their neutral masses, one per line. If decoys are
     generated, then a second file will be created containing the decoy
     peptides. Decoys that also appear in the target database are marked with an
     asterisk in a third column. Default = false.
  [--seed <string>]
     When given a unsigned integer value seeds the random number generator with
     that value. When given the string "time" seeds the random number generator
     with the system time. Default = 1.
  [--temp-dir <string>]
     The name of the directory where temporary files will be created. If this
     parameter is blank, then the system temporary directory will be used
     Default = <empty>.
  [--verbosity <integer>]
     Specify the verbosity of the current processes. Each level prints the
     following messages, including all those at lower verbosity levels: 0-fatal
     errors, 10-non-fatal errors, 20-warnings, 30-information on the progress of
     execution, 40-more progress information, 50-debug info, 60-detailed debug
     info. Default = 30.
```
</details>

<details>
    <summary>CRUX TIDE-SEARCH COMMANDS</summary>

```
USAGE:

  crux tide-search [options] <tide spectra file>+ <tide database>

REQUIRED ARGUMENTS:

  <tide spectra file>+ The name of one or more files from which to parse the
  fragmentation spectra, in any of the file formats supported by ProteoWizard.
  Alternatively, the argument may be one or more binary spectrum files produced
  by a previous run of crux tide-search using the store-spectra parameter.

  <tide database> Either a FASTA file or a directory containing a database index
  created by a previous run of crux tide-index.

OPTIONAL ARGUMENTS:

  [--auto-mz-bin-width false|warn|fail]
     Automatically estimate optimal value for the mz-bin-width parameter from
     the spectra themselves. false=no estimation, warn=try to estimate but use
     the default value in case of failure, fail=try to estimate and quit in case
     of failure. Default = false.
  [--auto-precursor-window false|warn|fail]
     Automatically estimate optimal value for the precursor-window parameter
     from the spectra themselves. false=no estimation, warn=try to estimate but
     use the default value in case of failure, fail=try to estimate and quit in
     case of failure. Default = false.
  [--compute-sp T|F]
     Compute the preliminary score Sp for all candidate peptides. Report this
     score in the output, along with the corresponding rank, the number of
     matched ions and the total number of ions. This option is recommended if
     results are to be analyzed by Percolator or Barista. If sqt-output is
     enabled, then compute-sp is automatically enabled and cannot be overridden.
     Note that the Sp computation requires re-processing each observed spectrum,
     so turning on this switch involves significant computational overhead.
     Default = false.
  [--concat T|F]
     When set to T, target and decoy search results are reported in a single
     file, and only the top-scoring N matches (as specified via --top-match) are
     reported for each spectrum, irrespective of whether the matches involve
     target or decoy peptides.Note that when used with search-for-xlinks, this
     parameter only has an effect if use-old-xlink=F. Default = false.
  [--deisotope <float>]
     Perform a simple deisotoping operation across each MS2 spectrum. For each
     peak in an MS2 spectrum, consider lower m/z peaks. If the current peak
     occurs where an expected peak would lie for any charge state less than the
     charge state of the precursor, within mass tolerance, and if the current
     peak is of lower abundance, then the peak is removed.  The value of this
     parameter is the mass tolerance, in units of parts-per-million.  If set to
     0, no deisotoping is performed. Default = 0.
  [--exact-p-value T|F]
     Enable the calculation of exact p-values for the XCorr score. Calculation
     of p-values increases the running time but increases the number of
     identifications at a fixed confidence threshold. The p-values will be
     reported in a new column with header "exact p-value", and the "xcorr score"
     column will be replaced with a "refactored xcorr" column. Note that,
     currently, p-values can only be computed when the mz-bin-width parameter is
     set to its default value. Variable and static mods are allowed on
     non-terminal residues in conjunction with p-value computation, but
     currently only static mods are allowed on the N-terminus, and no mods on
     the C-terminus. Default = false.
  [--file-column T|F]
     Include the file column in tab-delimited output. Default = true.
  [--fileroot <string>]
     The fileroot string will be added as a prefix to all output file names.
     Default = <empty>.
  [--isotope-error <string>]
     List of positive, non-zero integers. Default = <empty>.
  [--mass-precision <integer>]
     Set the precision for masses and m/z written to sqt and text files. Default
     = 4.
  [--max-precursor-charge <integer>]
     The maximum charge state of a spectra to consider in search. Default = 5.
  [--min-peaks <integer>]
     The minimum number of peaks a spectrum must have for it to be searched.
     Default = 20.
  [--mod-precision <integer>]
     Set the precision for modifications as written to .txt files. Default = 2.
  [--mz-bin-offset <float>]
     In the discretization of the m/z axes of the observed and theoretical
     spectra, this parameter specifies the location of the left edge of the
     first bin, relative to mass = 0 (i.e., mz-bin-offset = 0.xx means the left
     edge of the first bin will be located at +0.xx Da). Default = 0.4.
  [--mz-bin-width <float>]
     Before calculation of the XCorr score, the m/z axes of the observed and
     theoretical spectra are discretized. This parameter specifies the size of
     each bin. The exact formula for computing the discretized m/z value is
     floor((x/mz-bin-width) + 1.0 - mz-bin-offset), where x is the observed m/z
     value. For low resolution ion trap ms/ms data 1.0005079 and for high
     resolution ms/ms 0.02 is recommended. Default = 1.0005079.
  [--mzid-output T|F]
     Output an mzIdentML results file to the output directory. Default = false.
  [--num-threads <integer>]
     0=poll CPU to set num threads; else specify num threads directly. Default =
     0.
  [--output-dir <string>]
     The name of the directory where output files will be created. Default =
     crux-output.
  [--overwrite T|F]
     Replace existing files if true or fail when trying to overwrite a file if
     false. Default = false.
  [--parameter-file <string>]
     A file containing parameters.  Default = <empty>.
  [--peptide-centric-search T|F]
     Carries out a peptide-centric search. For each peptide the top-scoring
     spectra are reported, in contrast to the standard spectrum-centric search
     where the top-scoring peptides are reported. Note that in this case the
     "xcorr rank" column will contain the rank of the given spectrum with
     respect to the given candidate peptide, rather than vice versa (which is
     the default). Default = false.
  [--score-function xcorr|residue-evidence|both]
     Function used for scoring PSMs. 'xcorr' is the original scoring function
     used by SEQUEST; 'residue-evidence' is designed to score high-resolution
     MS2 spectra; and 'both' calculates both scores. The latter requires that
     exact-p-value=T. Default = xcorr.
  [--fragment-tolerance <float>]
     Mass tolerance (in Da) for scoring pairs of peaks when creating the residue
     evidence matrix. This parameter only makes sense when score-function is
     'residue-evidence' or 'both'. Default = 0.02.
  [--evidence-granularity <integer>]
     When exact-pvalue=T, this parameter controls the granularity of the entries
     in the dynamic programming matrix.  Smaller values make the program run
     faster but give less exact p-values; larger values make the program run
     more slowly but give more exact p-values. Default = 25.
  [--pepxml-output T|F]
     Output a pepXML results file to the output directory. Default = false.
  [--pin-output T|F]
     Output a Percolator input (PIN) file to the output directory. Default =
     false.
  [--pm-charge <integer>]
     Precursor charge state to consider MS/MS spectra from, in measurement error
     estimation. Ideally, this should be the most frequently occurring charge
     state in the given data. Default = 2.
  [--pm-max-frag-mz <float>]
     Maximum fragment m/z value to use in measurement error estimation. Default
     = 1800.
  [--pm-max-precursor-delta-ppm <float>]
     Maximum ppm distance between precursor m/z values to consider two scans
     potentially generated by the same peptide for measurement error estimation.
     Default = 50.
  [--pm-max-precursor-mz <float>]
     Minimum precursor m/z value to use in measurement error estimation. Default
     = 1800.
  [--pm-max-scan-separation <integer>]
     Maximum number of scans two spectra can be separated by in order to be
     considered potentially generated by the same peptide, for measurement error
     estimation. Default = 1000.
  [--pm-min-common-frag-peaks <integer>]
     Number of the most-intense peaks that two spectra must share in order to
     potentially be generated by the same peptide, for measurement error
     estimation. Default = 20.
  [--pm-min-frag-mz <float>]
     Minimum fragment m/z value to use in measurement error estimation. Default
     = 150.
  [--pm-min-peak-pairs <integer>]
     Minimum number of peak pairs (for precursor or fragment) that must be
     successfully paired in order to attempt to estimate measurement error
     distribution. Default = 100.
  [--pm-min-precursor-mz <float>]
     Minimum precursor m/z value to use in measurement error estimation. Default
     = 400.
  [--pm-min-scan-frag-peaks <integer>]
     Minimum fragment peaks an MS/MS scan must contain to be used in measurement
     error estimation. Default = 40.
  [--pm-pair-top-n-frag-peaks <integer>]
     Number of fragment peaks per spectrum pair to be used in fragment error
     estimation. Default = 5.
  [--pm-top-n-frag-peaks <integer>]
     Number of most-intense fragment peaks to consider for measurement error
     estimation, per MS/MS spectrum. Default = 30.
  [--precision <integer>]
     Set the precision for scores written to sqt and text files. Default = 8.
  [--precursor-window <float>]
     Tolerance used for matching peptides to spectra. Peptides must be within
     +/- 'precursor-window' of the spectrum value. The precursor window units
     depend upon precursor-window-type. Default = 3.
  [--precursor-window-type mass|mz|ppm]
     Specify the units for the window that is used to select peptides around the
     precursor mass location (mass, mz, ppm). The magnitude of the window is
     defined by the precursor-window option, and candidate peptides must fall
     within this window. For the mass window-type, the spectrum precursor m+h
     value is converted to mass, and the window is defined as that mass +/-
     precursor-window. If the m+h value is not available, then the mass is
     calculated from the precursor m/z and provided charge. The peptide mass is
     computed as the sum of the average amino acid masses plus 18 Da for the
     terminal OH group. The mz window-type calculates the window as spectrum
     precursor m/z +/- precursor-window and then converts the resulting m/z
     range to the peptide mass range using the precursor charge. For the
     parts-per-million (ppm) window-type, the spectrum mass is calculated as in
     the mass type. The lower bound of the mass window is then defined as the
     spectrum mass / (1.0 + (precursor-window / 1000000)) and the upper bound is
     defined as spectrum mass / (1.0 - (precursor-window / 1000000)). Default =
     mass.
  [--print-search-progress <integer>]
     Show search progress by printing every n spectra searched. Set to 0 to show
     no search progress. Default = 1000.
  [--remove-precursor-peak T|F]
     If true, all peaks around the precursor m/z will be removed, within a range
     specified by the --remove-precursor-tolerance option. Default = false.
  [--remove-precursor-tolerance <float>]
     This parameter specifies the tolerance (in Th) around each precursor m/z
     that is removed when the --remove-precursor-peak option is invoked. Default
     = 1.5.
  [--scan-number <string>]
     A single scan number or a range of numbers to be searched. Range should be
     specified as 'first-last' which will include scans 'first' and 'last'.
     Default = <empty>.
  [--skip-preprocessing T|F]
     Skip preprocessing steps on spectra. Default = F. Default = false.
  [--spectrum-charge 1|2|3|all]
     The spectrum charges to search. With 'all' every spectrum will be searched
     and spectra with multiple charge states will be searched once at each
     charge state. With 1, 2, or 3 only spectra with that charge state will be
     searched. Default = all.
  [--spectrum-max-mz <float>]
     The highest spectrum m/z to search in the ms2 file. Default = 1e+09.
  [--spectrum-min-mz <float>]
     The lowest spectrum m/z to search in the ms2 file. Default = 0.
  [--spectrum-parser pwiz|mstoolkit]
     Specify the parser to use for reading in MS/MS spectra. Default = pwiz.
  [--sqt-output T|F]
     Outputs an SQT results file to the output directory. Note that if
     sqt-output is enabled, then compute-sp is automatically enabled and cannot
     be overridden. Default = false.
  [--store-index <string>]
     When providing a FASTA file as the index, the generated binary index will
     be stored at the given path. This option has no effect if a binary index is
     provided as the index. Default = <empty>.
  [--store-spectra <string>]
     Specify the name of the file where the binarized fragmentation spectra will
     be stored. Subsequent runs of crux tide-search will execute more quickly if
     provided with the spectra in binary format. The filename is specified
     relative to the current working directory, not the Crux output directory
     (as specified by --output-dir). This option is not valid if multiple input
     spectrum files are given. Default = <empty>.
  [--top-match <integer>]
     Specify the number of matches to report for each spectrum. Default = 5.
  [--txt-output T|F]
     Output a tab-delimited results file to the output directory. Default =
     true.
  [--use-flanking-peaks T|F]
     Include flanking peaks around singly charged b and y theoretical ions. Each
     flanking peak occurs in the adjacent m/z bin and has half the intensity of
     the primary peak. Default = false.
  [--use-neutral-loss-peaks T|F]
     Controls whether neutral loss ions are considered in the search. Two types
     of neutral losses are included and are applied only to singly charged b-
     and y-ions: loss of ammonia (NH3, 17.0086343 Da) and H2O (18.0091422). Each
     neutral loss peak has intensity 1/5 of the primary peak. Default = true.
  [--use-z-line T|F]
     Specify whether, when parsing an MS2 spectrum file, Crux obtains the
     precursor mass information from the "S" line or the "Z" line.  Default =
     true.
  [--verbosity <integer>]
     Specify the verbosity of the current processes. Each level prints the
     following messages, including all those at lower verbosity levels: 0-fatal
     errors, 10-non-fatal errors, 20-warnings, 30-information on the progress of
     execution, 40-more progress information, 50-debug info, 60-detailed debug
     info. Default = 30.
```
</details>

<details>
    <summary>CRUX PERCOLATOR COMMANDS</summary>

```
USAGE:

  crux percolator [options] <peptide-spectrum matches>+

REQUIRED ARGUMENTS:

  <peptide-spectrum matches>+ One or more collections of target and decoy
  peptide-spectrum matches (PSMs). Input may be in one of four formats: PIN,
  SQT, pepXML, or Crux tab-delimited text. Note that if the input is provided as
  SQT, pepXML, or Crux tab-delimited text, then a PIN file will be generated in
  the output directory prior to execution. Crux determines the format of the
  input file by examining its filename extension.

OPTIONAL ARGUMENTS:

  [--c-neg <float>]
     Penalty for mistake made on negative examples. If not specified, then this
     value is set by cross validation over {0.1, 1, 10}. Default = 0.
  [--c-pos <float>]
     Penalty for mistakes made on positive examples. If this value is set to 0,
     then it is set via cross validation over the values {0.1, 1, 10}, selecting
     the value that yields the largest number of PSMs identified at the q-value
     threshold set via the --test-fdr parameter. Default = 0.
  [--decoy-prefix <string>]
     Specifies the prefix of the protein names that indicate a decoy. Default =
     decoy_.
  [--decoy-xml-output T|F]
     Include decoys (PSMs, peptides, and/or proteins) in the XML output. Default
     = false.
  [--default-direction <string>]
     In its initial round of training, Percolator uses one feature to induce a
     ranking of PSMs. By default, Percolator will select the feature that
     produces the largest set of target PSMs at a specified FDR threshold (cf.
     --train-fdr). This option allows the user to specify which feature is used
     for the initial ranking, using the name as a string. The name can be
     preceded by a hyphen (e.g. "-XCorr") to indicate that a lower value is
     better. Default = <empty>.
  [--feature-file-out T|F]
     Output the computed features in tab-delimited Percolator input (.pin)
     format. The features will be normalized, using either unit norm or standard
     deviation normalization (depending upon the value of the unit-norm option).
     Default = false.
  [--fido-alpha <float>]
     Specify the probability with which a present protein emits an associated
     peptide. Set by grid search (see --fido-gridsearch-depth parameter) if not
     specified. Default = 0.
  [--fido-beta <float>]
     Specify the probability of the creation of a peptide from noise. Set by
     grid search (see --fido-gridsearch-depth parameter) if not specified.
     Default = 0.
  [--fido-empirical-protein-q T|F]
     Estimate empirical p-values and q-values for proteins using target-decoy
     analysis. Default = false.
  [--fido-fast-gridsearch <float>]
     Apply the specified threshold to PSM, peptide and protein probabilities to
     obtain a faster estimate of the alpha, beta and gamma parameters. Default =
     0.
  [--fido-gamma <float>]
     Specify the prior probability that a protein is present in the sample. Set
     by grid search (see --fido-gridsearch-depth parameter) if not specified.
     Default = 0.
  [--fido-gridsearch-depth <integer>]
     Set depth of the grid search for alpha, beta and gamma estimation. Default
     = 0.
  [--fido-gridsearch-mse-threshold <float>]
     Q-value threshold that will be used in the computation of the MSE and ROC
     AUC score in the grid search. Default = 0.05.
  [--fido-no-split-large-components T|F]
     Do not approximate the posterior distribution by allowing large graph
     components to be split into subgraphs. The splitting is done by duplicating
     peptides with low probabilities. Splitting continues until the number of
     possible configurations of each subgraph is below 2^18 Default = false.
  [--fido-protein-truncation-threshold <float>]
     To speed up inference, proteins for which none of the associated peptides
     has a probability exceeding the specified threshold will be assigned
     probability = 0. Default = 0.01.
  [--fileroot <string>]
     The fileroot string will be added as a prefix to all output file names.
     Default = <empty>.
  [--init-weights <string>]
     Read initial weights from the given file (one per line). Default = <empty>.
  [--klammer T|F]
     Use retention time features calculated as in "Improving tandem mass
     spectrum identification using peptide retention time prediction across
     diverse chromatography conditions" by Klammer AA, Yi X, MacCoss MJ and
     Noble WS. (Analytical Chemistry. 2007 Aug 15;79(16):6111-8.). Default =
     false.
  [--max-charge-feature <integer>]
     Specifies the maximum charge state feature.  When set to zero, use the
     maximum observed charge state. Default = 0.
  [--maxiter <integer>]
     Maximum number of iterations for training. Default = 10.
  [--mzid-output T|F]
     Output an mzIdentML results file to the output directory. Default = false.
  [--only-psms T|F]
     Do not remove redundant peptides; keep all PSMs and exclude peptide level
     probability. Default = false.
  [--output-dir <string>]
     The name of the directory where output files will be created. Default =
     crux-output.
  [--output-weights T|F]
     Output final weights to a file named "percolator.weights.txt". Default =
     false.
  [--override T|F]
     By default, Percolator will examine the learned weights for each feature,
     and if the weight appears to be problematic, then percolator will discard
     the learned weights and instead employ a previously trained, static score
     vector. This switch allows this error checking to be overriden. Default =
     false.
  [--overwrite T|F]
     Replace existing files if true or fail when trying to overwrite a file if
     false. Default = false.
  [--parameter-file <string>]
     A file containing parameters.  Default = <empty>.
  [--pepxml-output T|F]
     Output a pepXML results file to the output directory. Default = false.
  [--percolator-seed <string>]
     When given a unsigned integer value seeds the random number generator with
     that value. When given the string "time" seeds the random number generator
     with the system time. Default = 1.
  [--picked-protein <string>]
     Use the picked protein-level FDR to infer protein probabilities, provide
     the fasta file as the argument to this flag. Default = <empty>.
  [--pout-output T|F]
     Output a Percolator pout.xml format results file to the output directory.
     Default = false.
  [--protein T|F]
     Use the Fido algorithm to infer protein probabilities. Must be true to use
     any of the Fido options. Default = false.
  [--protein-enzyme no_enzyme|elastase|pepsin|proteinasek|thermolysin|trypsinp|chymotrypsin|lys-n|lys-c|arg-c|asp-n|glu-c|trypsin]
     Type of enzyme Default = trypsin.
  [--protein-report-duplicates T|F]
     If multiple database proteins contain exactly the same set of peptides,
     then Percolator will randomly discard all but one of the proteins. If this
     option is set, then the IDs of these duplicated proteins will be reported
     as a comma-separated list. Not available for Fido. Default = false.
  [--protein-report-fragments T|F]
     By default, if the peptides associated with protein A are a proper subset
     of the peptides associated with protein B, then protein A is eliminated and
     all the peptides are considered as evidence for protein B. Note that this
     filtering is done based on the complete set of peptides in the database,
     not based on the identified peptides in the search results. Alternatively,
     if this option is set and if all of the identified peptides associated with
     protein B are also associated with protein A, then Percolator will report a
     comma-separated list of protein IDs, where the full-length protein B is
     first in the list and the fragment protein A is listed second. Not
     available for Fido. Default = false.
  [--quick-validation T|F]
     Quicker execution by reduced internal cross-validation. Default = false.
  [--search-input auto|separate|concatenated]
     Specify the type of target-decoy search. Using 'auto', percolator attempts
     to detect the search type automatically.  Using 'separate' specifies two
     searches: one against target and one against decoy protein db. Using
     'concatenated' specifies a single search on concatenated target-decoy
     protein db. Default = auto.
  [--spectral-counting-fdr <float>]
     Report the number of unique PSMs and total (including shared peptides) PSMs
     as two extra columns in the protein tab-delimited output. Default = 0.
  [--subset-max-train <integer>]
     Only train Percolator on a subset of PSMs, and use the resulting score
     vector to evaluate the other PSMs. Recommended when analyzing huge numbers
     (>1 million) of PSMs. When set to 0, all PSMs are used for training as
     normal. Default = 0.
  [--tdc T|F]
     Use target-decoy competition to assign q-values and PEPs. When set to F,
     the mix-max method, which estimates the proportion pi0 of incorrect target
     PSMs, is used instead. Default = true.
  [--test-each-iteration T|F]
     Measure performance on test set each iteration. Default = false.
  [--test-fdr <float>]
     False discovery rate threshold used in selecting hyperparameters during
     internal cross-validation and for reporting the final results. Default =
     0.01.
  [--top-match <integer>]
     Specify the number of matches to report for each spectrum. Default = 5.
  [--train-best-positive T|F]
     Enforce that, for each spectrum, at most one PSM is included in the
     positive set during each training iteration. Note that if the user only
     provides one PSM per spectrum, then this option will have no effect.
     Default = false.
  [--train-fdr <float>]
     False discovery rate threshold to define positive examples in training.
     Default = 0.01.
  [--txt-output T|F]
     Output a tab-delimited results file to the output directory. Default =
     true.
  [--unitnorm T|F]
     Use unit normalization (i.e., linearly rescale each PSM's feature vector to
     have a Euclidean length of 1), instead of standard deviation normalization.
     Default = false.
  [--verbosity <integer>]
     Specify the verbosity of the current processes. Each level prints the
     following messages, including all those at lower verbosity levels: 0-fatal
     errors, 10-non-fatal errors, 20-warnings, 30-information on the progress of
     execution, 40-more progress information, 50-debug info, 60-detailed debug
     info. Default = 30.
```
</details>
