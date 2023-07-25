# Github Actions
* Is a CI/CD platform, automate build, test, deployment pipeline. 
* Lets you run workflows when other events happen in repo
* You can host your own self-hosted runners

## Components
* **Events**: Pull Request, Push, Issues, Schedule, workflow_dispatch etc. 
* Events are tied to **workflows**, they trigger the workflow runs.
* Each Workflow should have at least one “**job**” or more which can run in parallel or sequential
* “Jobs” have different **steps** (abstractions, shell commands)
* Each job is associated with **runners**, runners can run independently. (machine, laptop, container, etc that can be connected to github) 
  * Runners can run in parallel but run step only sequentially
* **Run steps** (logs the sequence of run steps)

## Example
### Simple Workflow Example
* Must have github cli
```
gh repo create haniyeka/actions_practs --public -c -l MIT
cd actions_practs && mkdir .github && cd .github && mkdir workflows && cd workflows
vim hello_world.yaml
```
```
name: Hello world workflow #first we specify a name
#next we specify events that this workflow is triggered on:
on:
  push: 
    branches:
      - main #Whenever a push event happens in the main branch this workflow will trigger.
  pull_request:
    branches:
      - main #Whenever a pull request event happens in the main branch this workflow will trigger.
  workflow_dispatch:
	#this is an interesting event call, this gives a button to click in the UI to run this workflow without to push changes to repo. 

#Then we specify jobs: 
jobs: #list of jobs
  hello: 
    runs-on: ubuntu-latest #specify the runner
    steps: 
      - uses: actions/checkout@v3 #it’s a github repo version 3, some ready-to-use actions, we can also specify a branch 
      - name: hello world #another step with a name, only runs the following shell command.
        run: echo “Hello world”
        shell: bash

  goodbye: #another job
    runs-on: ubuntu-latest
    steps:
      - name: goodbye world
        run: echo “Goodbye world”
        shell: bash
```

Then we need to push changes: 
```
git status
git commit -m “add basic workflow”
git push origin main
```

Then you’ll see it in the “Actions” tab in the repo. 

**Notes:**
* The jobs run in parallel. So, it’s possible the last job finishes sooner than the first!
* Github editor can be useful for syntax validation of the workflows.
 
### Using github API to write a comment on a newly created issue
  * Using Community Action:
    * We use community action to create a comment. 
  * We need an issue ID, so we convert it to JSON file to be able to fetch the issue ID. 
  * toJSON is provided by github actions
  * Jq transforms JSON data to a more readable format
  * We use this action from marketplace: https://github.com/marketplace/actions/create-or-update-comment
```
issue_comment.yaml:
name: Create a comment on new issues
on: 
  issues:
    types: [opened]

jobs: 
  comment-with-action:
    runs-on: ubuntu-latest
    steps: #we use community action to create a comment
      - name: “dump github context”
        run: echo ‘${{ toJSON(github.event) }}’ | jq
        shell: bash
      - name: Create comment
        uses: peter-evans/create-or-update-comment@v3
        with:
          issue-number: ${{ github.event.issue.number }}
          body: |
            This is a multi-line test comment
            - With GitHub **Markdown** :sparkles:
            - Created by [create-or-update-comment][1]

            [1]: https://github.com/peter-evans/create-or-update-comment
          reactions: '+1'

```

```
Written by: Haniye Kashgarani
            Affiliation: University of Wyoming
            ORCID: 0000-0001-6059-1920
            Date: 2023-07-20T19:51:32+00:00
            Github: haniyeka
```