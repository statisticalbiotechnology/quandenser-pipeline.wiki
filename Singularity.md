To build a Singularity image, you need a so called "recipe", which you can find [here](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/Singularity).

The recipe is coupled to Singularity hub, which will rebuild the image when the recipe on the github page is updated. When releasing another image, the shell file must be added to the release, the [version number](https://github.com/statisticalbiotechnology/quandenser-pipeline/blob/master/Singularity#L160) in the recipe must be identical to the release version number for the updater to work.

