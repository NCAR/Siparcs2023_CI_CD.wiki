# Setting up Runners
## Casper Runners for Github Actions
1. Log in to Casper: username@casper.ucar.edu
2. Go to the directory you want to save the runner files
  ```
  cd /glade/work/username 
  ```
3. Follow the instructions in the repository's setting >> Actions >> Runners >> New self-hosted runners

![image](https://github.com/NCAR/Siparcs2023_CI_CD/assets/60451859/7cc23d6e-7779-4034-b211-35ce5b3097dc)

4. Load the following modules:
  ```
  module load nvhpc/23.1
  module load openmpi/4.1.4
  ```
5. Run an interactive node with a GPU: 
  ```
  execcasper -A NTDD0005 -l walltime=02:00:00 -l select=1:ncpus=1:ngpus=1:mem=50GB -l gpu_type=v100
  ```
6. Run the run.sh script in the actions-runner directory of step 3. 
7. You will see: 
  ```
  √ Connected to GitHub

  Current runner version: '2.305.0'
  2023-06-23 14:32:09Z: Listening for Jobs
  ```
8. In the repository's setting >> Actions >> Runners also the new self-hosted runner should be listed: 
  
![image](https://github.com/NCAR/Siparcs2023_CI_CD/assets/60451859/1747d172-429b-404a-8a8a-ccf6ca95b8e6)

9. Now just trigger an event to run a workflow which includes the runner's label. 

  ```
  runs-on: [self-hosted, Linux, X64, casper]
  ```


### Example of Github workflow:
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
Successful MPI workflows: 
* https://github.com/NCAR/Siparcs2023_CI_CD/actions/runs/5357484830
 