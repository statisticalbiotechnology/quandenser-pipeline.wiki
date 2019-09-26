* command_wrapper.py

This script was very hacky way for the pipeline to handle some "unfixable" errors, which can happen in the underlying programs. The script mainly addresses the issues [#3](https://github.com/statisticalbiotechnology/quandenser-pipeline/issues/3) and [#23](https://github.com/statisticalbiotechnology/quandenser-pipeline/issues/23), which were issues which caused very severe problems in the pipeline.

You can find the file [here](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/command_wrapper.py).

* boxcar_converter.py

The boxcar conversion script can be found [here](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/boxcar_converter.py).

In the pipeline, the boxcar process is executed [here](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/ui/config/run_quandenser.nf#L148), if the user has enabled boxcar conversion in the tab "Edit workflow"


<details>
    <summary>BOXCAR CONVERTER COMMANDS</summary>

```
usage: boxcar_converter.py [-h] [--verbose] [--save_boxcar] [--discard_boxcar]
                           [-p [P]] [-c C] [--exclude [EXCLUDE]]
                           [-m MERGE_METHOD] [-s SLIDING_WINDOW_SIZE]
                           [-i INTENSITY_THRESHOLD] [-z MZ_THRESHOLD]
                           dir

positional arguments:
  dir                   Directory to boxcar mzML files

optional arguments:
  -h, --help            show this help message and exit
  --verbose             Show progressbar
  --save_boxcar         Saves boxcar spectra, one at a time
  --discard_boxcar      Discards all boxcar spectra
  -p [P]                Parallel type. non-parallel: no parallelization = low
                        ram usage (default) parallel: Regular parallel, each
                        file is run in parallel = medium ram usage
  -c C                  Amount of parallel processes (defaults to amount of
                        cores in system)
  --exclude [EXCLUDE]   Exclude files with substring
  -m MERGE_METHOD, --merge_method MERGE_METHOD
                        momentum_merge: Merges and sorts
                        values, then deletes values depending on which
                        "channels" the surrounding values belong to
                        sliding_window: Slow but higher resolution and no
                        overlaps merge_and_sort: Very fast but overlaps exist.
                        Will not use ms1 spectra
  -s SLIDING_WINDOW_SIZE, --sliding_window_size SLIDING_WINDOW_SIZE
                        Sliding window: Window range for channel picking
                        (defaults to 2 m/z)
  -i INTENSITY_THRESHOLD, --intensity_threshold INTENSITY_THRESHOLD
                        Merge and sort: Threshold of clearing low intensity
                        values (defaults to 2000)
  -z MZ_THRESHOLD, --mz_threshold MZ_THRESHOLD
                        Merge and sort: Threshold of mz difference to merge
                        peaks (defaults to 0.01 m/z difference)
```
<details>