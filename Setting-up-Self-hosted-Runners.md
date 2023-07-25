# Setting up Self-hosted Runners
When you install a self-hosted runner, you have three levels at which you can install it: enterprise, organization, and repository.

* **Enterprise Level:** Runners installed at this level can be assigned to all organizations within the enterprise, or to a specific organization.

* **Organization Level:** Runners installed at the organization level have the flexibility of being assigned to all repositories within that organization, or just to specific repositories.

* **Repository Level:** Runners installed at the repository level are exclusive to that repository and cannot be used by any other.

By understanding these three levels, you can optimize your runner configuration to best meet your specific needs.

This tutorial is related to the Repository level runners, since I didn't have access to upper levels. 

## Setting Up Casper Runners for GitHub Actions
1. Log in to Casper: 
   ```
   username@casper.ucar.edu
   ```
   Remember to replace "username" with your actual Casper account username in these instructions.
2. Navigate to the directory where you want to store the runner files:
   ```
   cd /glade/work/username 
   ```

3. Initiate an interactive session with a GPU by executing the following command:
   ```
   execcasper -A NTDD0005 -l walltime=02:00:00 -l select=1:ncpus=1:ngpus=1:mem=50GB -l gpu_type=v100
   ```
   This command is requesting an interactive session with 1 CPU core, 1 GPU, and 50GB of memory, specifying the GPU type as v100. The session will be available for 2 hours.


4. Follow the step-by-step instructions provided in the repository's settings. You can find these by navigating to: Settings > Actions > Runners > New self-hosted runners.

   ![image](https://github.com/NCAR/Siparcs2023_CI_CD/assets/60451859/7cc23d6e-7779-4034-b211-35ce5b3097dc)

   In these steps, you have the opportunity to assign specific labels to the runner. These labels play a crucial role when you need to choose a particular runner to execute a workflow. Here, I have specified "casper" label for runners on casper.

5. In order to prepare your environment correctly, load the necessary modules by executing the following commands:
   ```
   module load nvhpc/23.1
   module load openmpi/4.1.4
   module load cmake # If you're building with CMAKE
   ```

6. Navigate to the actions-runner directory (referenced in step 3) and execute the run.sh script. This initiates the GitHub Actions runner.
7. Upon successful initiation, the following output will appear:
   ```
   √ Connected to GitHub

   Current runner version: '2.305.0'
   2023-06-23 14:32:09Z: Listening for Jobs
   ```
8. To verify the runner's status, navigate to the repository's settings in GitHub. Under Settings > Actions > Runners, the new self-hosted runner should now appear in the list.
  
   ![image](https://github.com/NCAR/Siparcs2023_CI_CD/assets/60451859/1747d172-429b-404a-8a8a-ccf6ca95b8e6)

9. You're now ready to initiate an event that will execute a workflow. Make sure the workflow includes the label of the runner. In the workflow file, specify the runner using the following syntax:
   ```
   runs-on: [self-hosted, Linux, X64, casper]
   ```

**NOTE**: In one of the steps, you will notice that when configuring the runner we must specify a directory (the default is _work). This directory is where the repository will be copied. Later, when you execute the workflow, you'll find the runner's local version of the repository in that folder, reflecting the changes made by the workflow. Furthermore, if you desire a copy of the repository from a specific commit, please refer to this documentation: https://github.com/NCAR/Siparcs2023_CI_CD/wiki/Github-Action-Notes#executing-a-github-workflow-on-a-specific-commit

### Example of Github workflow
```
name: MPIStencil_MPI_CPU_Makefile

on:
  push:
    branches:
      - main
    paths: 
      - Makefile/MPIStencil/MPI/CPU/
  pull_request:
    branches:
      - main
  workflow_dispatch:

jobs:
  Makefile:
    runs-on: [self-hosted, Linux, X64, casper]
      #container:
      #image: haniyeka/cuda_mpi_container:6.0
    steps:
    - uses: actions/checkout@v3

    - name: Navigate to directory and make
      run: |
        echo $LD_LIBRARY_PATH
        cd Makefile/MPIStencil/MPI/CPU/
        pwd
        make
        echo "Test run:"
        ./MPIStencil
```

This workflow is triggered by a push or a pull request on the 'main' branch that involves files in the Makefile/MPIStencil/MPI/CPU/ path, or manually by a workflow dispatch. The jobs run on our 'casper' runner, checking out the repository and then navigating to the appropriate directory to compile and run the executable MPIStencil file.

**Successful MPI workflows: **
* https://github.com/NCAR/Siparcs2023_CI_CD/actions/runs/5357484830
* https://github.com/NCAR/Siparcs2023_CI_CD/actions/runs/5359389614

### Utilizing Self-hosted Runners and Containers
In order to operate containers within self-hosted runners, it's essential to have either a Docker or Singularity container. If the runners don't provide you with sudo privileges, a Singularity image will be needed. This is often the case on clusters where most users lack sudo permissions. When setting up a self-hosted runner, it's possible to use a Docker image located on Dockerhub if you have docker installed on your runner and you have sudo access right.

This guide will demonstrate the process of using both Singularity and Docker images on self-hosted runners.

#### Using singularity image

1. To use a Singularity image, which is recommended if you are working on Casper or any other cluster, first log in and initiate an interactive job:

   ```
   ssh username@casper.ucar.edu
   ```
2. To execute a job on Casper using the 'execcasper' command with specific resources, use the following command:
   ```execcasper -A NTDD0005 -l walltime=10:00:00 -l select=1:ncpus=1:mpiprocs=1:ngpus=1:mem=50GB -l gpu_type=v100```
   This command requests a job allocation under the project 'NTDD0005' with a maximum walltime of 10 hours. It also specifies the resources required for the job, including 1 CPU, 1 MPI process, 1 GPU of type 'v100', and 50GB of memory.

3. Next, load the Singularity module:
   ```
   module load singularity
   ```

4. Finally, run your image. If you're sourcing from a Docker image, you will need to pull the image with Singularity:
   ```
   singularity pull docker://nvcr.io/nvidia/nvhpc:23.5-devel-cuda_multi-ubuntu22.04
   ```

5. Once you've pulled the Docker image, launch a Singularity shell session with the 'nvhpc_23.5-devel-cuda_multi-ubuntu22.04.sif' image, while also enabling Nvidia GPU support and binding the '/glade' directory from the host to the same path in the container, use the following command:
   ```
   singularity shell --nv --bind /glade:/glade nvhpc_23.5-devel-cuda_multi-ubuntu22.04.sif
   ```
6. Next, navigate to the directory containing the runner's run.sh script and the the script with the following command:
   ```
   cd /path/to/actions-runner/
   ./run.sh
   ```
7. Sample of workflow: 
   ```
   name: simple_workflow_singularity

   on:
     schedule:
       - cron: '0 0 * * MON' 
     push:
       branches: 
         - main
       paths: 
         - Makefile/matrixMult/FORTRAN/** 
     pull_request:
       branches:
         - main
     workflow_dispatch:

   jobs:
     Build_Makefile:
       runs-on: [self-hosted, Linux, X64, casper]
       steps:
       - uses: actions/checkout@v3
    
       - name: Navigate to directory and build with make
         run: |
           cd Makefile/matrixMult/FORTRAN/ 
           pwd
           make
           echo "Test Run:"
           ./matrix_mult
   ```
   This workflow is named simple_workflow_singularity and it triggers on a schedule (every Monday at midnight), on a push to the 'main' branch that includes changes to the files in the 'Makefile/matrixMult/FORTRAN/' directory, on a pull request to the 'main' branch, and on manual workflow dispatch.

   The workflow has a single job, Build_Makefile, which runs on a self-hosted Linux x64 runner 'casper'. In this job, first, the latest version of your repository is checked out using the 'actions/checkout@v3' action.

   The next step, titled 'Navigate to directory and build with make', involves moving to the 'Makefile/matrixMult/FORTRAN/' directory, verifying the current directory with 'pwd', building the program with 'make', and then running the 'matrix_mult' executable while outputting "Test Run:" to the console.

#### Using docker image 
Given that Casper and most clusters don't have Docker installed (as users usually lack sudo privileges), it's advisable to pull the Docker image as a Singularity image and follow the previous steps. However, if you're using a self-hosted runner where Docker is installed and sudo rights are granted, you can modify the previous workflow as shown below:
   ```
   name: simple_workflow_singularity

   on:
     schedule:
       - cron: '0 0 * * MON' 
     push:
       branches: 
         - main
       paths: 
         - Makefile/matrixMult/FORTRAN/** 
     pull_request:
       branches:
         - main
     workflow_dispatch:

   jobs:
     Build_Makefile:
       runs-on: [self-hosted, Linux, X64, laptop]
       container:
         image: nvcr.io/nvidia/nvhpc:23.5-devel-cuda_multi-ubuntu22.04
       steps:
       - uses: actions/checkout@v3
    
       - name: Navigate to directory and build with make
         run: |
           cd Makefile/matrixMult/FORTRAN/ 
           pwd
           make
           echo "Test Run:"
           ./matrix_mult
   ```


```
Written by: Haniye Kashgarani
            Affiliation: University of Wyoming
            ORCID: 0000-0001-6059-1920
            Date: 2023-07-20T19:51:32+00:00
            Github: haniyeka
```