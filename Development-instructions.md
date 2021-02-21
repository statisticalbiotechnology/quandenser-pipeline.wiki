The current way of testing new code in Quandenser is a bit complicated:

1. Modify `Dockerfile` to use rsynced quandenser folder instead of pulling from GitHub
2. Modify `build_image.sh` to rsync the quandenser folder before building the Docker image
3. Test if stand-alone Quandenser builds: `cd ~/quandenser; ./quickbuild.sh`
4. Run `build_image.sh`
5. Push the development Docker image to DockerHub: `docker push matthewthe/quandenser-pipeline-i-agree-to-the-vendor-licenses:devel`
6. Pull the development Docker on the HPC cluster: `pull.sh`
7. Run quandenser-pipeline on the HPC cluster with `submit.sh`. You can also run specific jobs, e.g. `sbatch out/work/90/f8a999b16d36ce661e6bc1ca6b2942/.command.run`

Before pushing the changes, make sure to undo steps 1 and 2. 