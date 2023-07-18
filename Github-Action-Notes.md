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


