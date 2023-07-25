## Docker Image: haniyeka/carl_fftw_heffte:1.0


NOTE: I tried to run the commands of [casper_install_fftw_heffte.sh](https://github.com/haniyeka/MURaM_main/blob/main/casper/casper_install_fftw_heffte.sh) directly in the Dockerfile (with base: [Carl's docker image](http://registry.gitlab.com/cponder/containers/ubuntu-pgi-openmpi/selene:latest)), but I faced an error when running `./configure CC=pgcc CFLAGS="-O3"  --prefix=$FFTW_DIR --enable-threads --enable-mpi`. The base image includes pgcc, but for some reasons the command resulted in an error. 

So, I changed the method: 
This Docker image, haniyeka/carl_fftw_heffte:1.0, is based on Carl's Docker image available at registry.gitlab.com/cponder/containers/ubuntu-pgi-openmpi/selene:latest. The image has been customized to include FFTW3 and HeFFTe libraries. These libraries have been installed using the casper_install_fftw_heffte.sh script, initially run on the Casper system. These pre-installed libraries are expected to offer users a ready-to-use computational environment.


### Image Creation Process
1. The process of creating this Docker image included a few steps:
2. The script casper_install_fftw_heffte.sh was executed on Casper. This script can be found on the [MURaM_main repository](https://github.com/haniyeka/MURaM_main/blob/main/casper/casper_install_fftw_heffte.sh).
3. The directory containing the libraries was copied locally.
4. A Dockerfile was created with the following structure: 

   ```
   FROM registry.gitlab.com/cponder/containers/ubuntu-pgi-openmpi/selene:latest
   
   ADD muram_lib /usr/share/muram_lib
   
   ENV FFTW3_HOME=/usr/share/muram_lib/fftw3 \
       HEFFTE_HOME=/usr/share/muram_lib/heffte \
       CUDA_HOME=/usr/local/cuda/
   ```

5. The Dockerfile was then built using:

   ```
   sudo docker build -t carl_fftw_heffte:1.0
   ```
6. The build was verified by checking if the libraries were properly installed:
   ```
   sudo docker run -it carl_fftw_heffte:1.0 bash
   ```
7. Once the build was verified, the Docker image was pushed to Docker Hub:
   ```
   docker push haniyeka/carl_fftw_heffte:1.0
   ```

8. If you have Singularity installed and want to create a Singularity container from the Docker image haniyeka/carl_fftw_heffte:1.0, you can use the following command:

   ```
   singularity pull docker://haniyeka/carl_fftw_heffte:1.0
   ```

9. This will create a Singularity image file, haniyeka_carl_fftw_heffte_1.0.sif, in your current directory. You can then interact with the container using:

   ```
   singularity shell haniyeka_carl_fftw_heffte_1.0.sif
   ```
```
Written by: Haniye Kashgarani
            Affiliation: University of Wyoming
            ORCID: 0000-0001-6059-1920
            Date: 2023-07-20T19:51:32+00:00
            Github: haniyeka
```
