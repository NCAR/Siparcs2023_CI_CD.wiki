# Some Important Notes

## Using Environment Variables in GitHub Actions

In GitHub Actions, there are certain limitations when setting up environment variables directly within the workflow. It is not feasible to utilize environment variables to define other environment variables. For more information on this limitation, refer to these resources: [Using env vars in env vars](https://brandur.org/fragments/github-actions-env-vars-in-env-vars) and [Environment files in GitHub Actions](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#environment-files).

Here's an example of what won't work:

```
env:
  MURaM_HOME_DIR: /glade/work/$USER/muram_runners/$RUNNER_NAME/_work/MURaM_main/MURaM_main
  FFTW3_HOME: /glade/u/home/$USER/muram_lib/fftw3
  HEFFTE_HOME: /glade/u/home/$USER/muram_lib/heffte
  IMAGE_PATH: /glade/u/home/$USER/selene_latest.sif
```

To work around this, if you need to utilize environment variables when defining another one, you should create a separate step within your job to handle it.

Here's an example:

```
- name: Configure environment variables
  run: | 
    echo "MURaM_HOME_DIR=/glade/work/$USER/muram_runners/$RUNNER_NAME/_work/MURaM_main/MURaM_main" >> $GITHUB_ENV
    echo "FFTW3_HOME=/glade/u/home/$USER/muram_lib/fftw3" >> $GITHUB_ENV
    echo "HEFFTE_HOME=/glade/u/home/$USER/muram_lib/heffte" >> $GITHUB_ENV
```

This method follows the guidance given in [Environment files in GitHub Actions](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#environment-files).

**$GITHUB_ENV** is an environment variable provided by GitHub Actions. It points to an environment file on the runner that is automatically created when the workflow begins. This file is used to set environment variables that should persist across multiple steps in the job.
Remember, though, that these environment variables are scoped to the job, so they won't be available in other jobs or future runs of the workflow. 

## Understanding Environment Variable Scope in GitHub Actions Steps
It's important to note that due to the way environment variables are scoped, a variable set in one step cannot be used within the same step. Here's an example:

```
steps:
- name: Set Image path
  run: |
    # NOTE: We cannot set and use the variable in the same step -- it will be empty
    echo "IMAGE_PATH=/glade/u/home/$USER/selene_latest.sif" >> $GITHUB_ENV
- name: Load Singularity Image
  run: | 
    echo $IMAGE_PATH
    module load singularity
    singularity shell --nv --bind /glade:/glade $IMAGE_PATH
```
In the first step, IMAGE_PATH is set by writing its value to $GITHUB_ENV. Modifications to $GITHUB_ENV, such as adding a new environment variable, are effective only in the following and future steps.

Due to this scope limitation, if we attempt to use the IMAGE_PATH variable within the same step it's set, we'd get an empty value. 

## Executing a GitHub Workflow on a Specific Commit

The key component of running a GitHub Actions workflow on a specific commit involves setting the ref option in the actions/checkout step of the workflow to the SHA of the desired commit. This enables you to control the version of the code that the workflow operates on.

Here's an example of a simplified workflow that illustrates this:

```
jobs:
  Build:
    steps:
    - name: Checkout repository
      uses: actions/checkout@v3
      with:
        ref: 'your_commit_sha'
```

Please replace 'your_commit_sha' with the SHA of your intended commit.

By using this approach, you have the flexibility to execute workflows on any version of the codebase in your repository. This can be particularly useful for re-running tests, rebuilding artifacts, or reproducing behavior from a specific point in your project's history.


## Scheduling GitHub Actions Workflow
In GitHub Actions, workflows can be set up to run automatically at scheduled times using the schedule event and CRON syntax.
Here's an example of a workflow configured to run on a schedule:
```
on:
  schedule:
    # Runs the workflow every Monday at midnight.
    - cron: '0 0 * * MON'
```

The cron syntax in the schedule event follows this format: * * * * *.

The first star represents the minute of the hour (0 - 59).
The second star denotes the hour of the day in 24-hour format (0 - 23).
The third star represents the day of the month (1 - 31).
The fourth star stands for the month of the year (1 - 12).
The fifth star is the day of the week.

In the provided example, the CRON expression '0 0 * * MON' tells the workflow to run at midnight (0 minutes and 0 hours) of every Monday.


## Path-Based Workflow Triggers in GitHub Actions

GitHub Actions workflows can be triggered based on changes to specific files or directories in your repository by using the paths filter. This feature is useful for scenarios where you only want to run a workflow if certain parts of your codebase are modified.

Here's an example:
```
on:
  push:
    branches:
      - main
    paths: 
      - /path/to/directory/or/file
```

The push trigger activates the workflow whenever commits are pushed to the main branch. However, this workflow will only run if there are changes in the root directory (/path/to/directory/or/file) due to the paths filter.

Please follow the list of complete filters and conditions on: https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions


```
Written by: Haniye Kashgarani
            Affiliation: University of Wyoming
            ORCID: 0000-0001-6059-1920
            Date: 2023-07-20T19:51:32+00:00
            Github: haniyeka
```