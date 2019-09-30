### [command_wrapper.py](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/command_wrapper.py)

This script was very hacky way for the pipeline to handle some "unfixable" errors, which can happen in the underlying programs. The script mainly addresses the issues [#3](https://github.com/statisticalbiotechnology/quandenser-pipeline/issues/3) and [#23](https://github.com/statisticalbiotechnology/quandenser-pipeline/issues/23), which were issues causing very severe problems in the pipeline.

### [link_wine.sh](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/link_wine.sh)

This shell script makes it possible for any user to run wine and msconvert on any computer. The main problem with wine is that it links a wineconfig directory to a user and cannot be run if you are not root or that specific user, which make it impossible for any other user to run wine, even if you would do chmod 777. This makes a "multiuser" wine directory cumbersome to use. In the combination with Singularity read-only images and rootless executions (meaning you are executing the image as a user), we cannot simply transfer ownership of the directory and bind it to the current user.

The solution to this problem is the shell script "link_wine.sh". What it does is that link_wine.sh is executes each time the image is opened (not when running the GUI) and deposits a directory in the computer's /tmp directory under the syntax wineprefix64\_\\$USER/wineprefix64\_\\$RANDOMHASH, where the random hash is 32 random characters. This directory is only 144 bytes in size, meaning even if you run thousands of files, the directory will only be a couple of MB and will be deleted automatically after a system reboot (or an automatic /tmp directory clear). What the directory contains are 6 files, which are symlinked to the wine directories inside the image. The [WINEPREFIX variable](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/Singularity#L18) (a variable pointing to the directory where all wine files are located) is then redirected to the temporary directory during execution for each Singularity instance. The generated symlinks are specific for each instance, which is the reason the wineprefix links has to be remade each time. Now, since both the directory and the symlinks are generated _by the user_, which tricks wine into thinking the user is the one who owns the wineconfig directory inside the Singularity image, since the user is the owner of the directory containing the symlinks. This circumvents the wine problem mentioned earlier where only the root and the user who generated the wineconfig can execute wine, any user who can start the image will then be owner of it's own instance of wine, being able to freely use any programs inside as non-root.

### [boxcar_converter.py](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/boxcar_converter.py)

The BoxCar acquisition method is a new way of generating MS1 data, by doing many and smaller MS1 scans with very high resolution. You can read more about it [here](https://www.nature.com/articles/s41592-018-0003-5.pdf). The script takes a directory with mzML files, reformats the small chunks of MS1 scans into one MS1 with very high resolution, and links all MS2 to the newly created MS1 scan. This is very fast, runs in parallel (1 file per core) and takes only 1 minute per file.

In the pipeline, the boxcar conversion process is executed [here](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/ui/config/run_quandenser.nf#L148), after msconvert and only if the user has enabled boxcar conversion in the tab "Edit workflow"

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
</details>

### [normalize_intensities.py](https://github.com/statisticalbiotechnology/quandenser-pipeline/tree/master/dependencies/normalize_intensities.py), [percolator.py](https://github.com/statisticalbiotechnology/quandenser-pipeline/tree/master/dependencies/percolator.py) and [prepare_input.py](https://github.com/statisticalbiotechnology/quandenser-pipeline/tree/master/dependencies/prepare_input.py)

These 3 files rearranges output from Quandenser and Crux to be used in input for Triqler. Note: Triqler 0.3 has this conversion method already, but the files are still used to do the convertion.

### [pwiz.tar.bz2](https://github.com/statisticalbiotechnology/quandenser-pipeline/tree/master/dependencies/pwiz.tar.bz2)

This zip file contains the proteowizard package for 32 bit Windows, which can convert any vendor file into mzML. The zip file unzipped and packaged into the wineconfig directory when building the Singularity image.

### [quandenser-v0-02-linux-amd64.deb](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/dependencies/quandenser-v0-02-linux-amd64.deb)

A modified Quandenser (the core of the pipeline) from [this branch](https://github.com/statisticalbiotechnology/quandenser/tree/quandenser-pipeline). It has been modified to be able to run some parts in parallel, aided by the Nextflow pipeline. More about it can be read on the "Quandenser" wiki page