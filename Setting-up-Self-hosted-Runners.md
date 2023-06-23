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
5. Run the run.sh script in the actions-runner directory of step 3. 
6. You will see: 
  ```
  √ Connected to GitHub

  Current runner version: '2.305.0'
  2023-06-23 14:32:09Z: Listening for Jobs
  ```
7. In the repository's setting >> Actions >> Runners also the new self-hosted runner should be listed: 
  
![image](https://github.com/NCAR/Siparcs2023_CI_CD/assets/60451859/1747d172-429b-404a-8a8a-ccf6ca95b8e6)

8. Now just trigger an event to run a workflow which includes the runner's label. 

  ```
  runs-on: [self-hosted, Linux, X64, casper]
  ```