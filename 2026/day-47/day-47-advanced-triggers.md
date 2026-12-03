
--------------------------------------------------------------
Task 1: 

1. pull event lifecycle events:
   - PR can be opened, updated and reopened and closed + merged
   - vi pr-lifecycle.yml
  

name: Pr lifecycle events

on:
  pull_request:
    types:
      - opened #triggered when new PR is created
      - synchronize #triggered when existing PR contains a new commit
      - reopened #when closed PR re-opens
      - closed #when PR is closed/merged

jobs:
  pr-information:
    name: Display PR information
    runs-on: ubuntu-latest
    steps:
      - name: Print PR lifecycle information
        env: 
          PR_ACTION: ${{ github.event.action }}
          PR_TITLE: ${{ github.event.pull_request.title }}
          PR_AUTHOR: ${{ github.event.pull_request.user.login }}
          SOURCE_BRANCH: ${{ github.event.pull_request.head.ref }}
          TARGET_BRANCH: ${{ github.event.pull_request.base.ref }}

        run: |
          echo "PR event type: $PR_ACTION"
          echo "PR title: $PR_TITLE"
          echo "PR Author: $PR_AUTHOR"
          echo "PR Source Branch:$SOURCE_BRANCH"
          echo "PR Target Branch:$TARGET_BRANCH"
          
      - name: run after pr is merged
        if: github.event.action == 'closed' && github.event.pull_request.merged == true
          
- anything related to PR: github.event.pull_request.(search_for _term)
- source branch: head, target branch: base
        
2. testing pr life cycle:
   git checkout main
   git pull origin main
   git checkout -b feature/day47-pr-events

--------------------------------------------------------------
Task 2: Real-World PR validation

why do we need PR validation?
- poor quality changes care detected before getting merged into the main
- oversized files can make the repo heavy
- incorrect branch names make tracking diff
- empty pr body does not give any idea to the reviewers

1. vi pr-checks.yml
   PR targeting main
   ├── file-size-check
   │      ↓
   │   Checkout full history
   │      ↓
   │   Compare base SHA with head SHA
   │      ↓
   │   Check only changed files
   │      ↓
   │   File > 1 MiB? → Fail
   │
   ├── branch-name-check
   │      ↓
   │   Read github.head_ref
   │      ↓
   │   feature/*, fix/* or docs/*?
   │      ├── yes → Pass
   │      └── no  → Fail
   │
   └── pr-body-check
          ↓
       Read body
          ↓
       Empty?
          ├── yes → Warning only
          └── no  → Pass


--------------------------------------------------------------
Task 3: Scheduled Workflows

- used for periodic automation
- health checks, nightly tests cleanup jobs
  
1. vi scheduled-tasks.yml

name: Scheduled Tasks

on: 
  schedule:
    - cron: "30 2 * * 1"
    - cron: "0 */6 * * *"
  workflow_dispatch:

jobs:
  scheduled-health-check:
   name: Schedule Health Check
   runs-on: ubuntu-latest
   steps:
    - name: Print Trigger info
      env:
       EVENT_NAME: ${{ github.event_name }}
       TRIGGERED_SCHEDULE: ${{ github.event.schedule }}
      run: |
        echo "Event name: $EVENT_NAME"

        if [ "$EVENT_NAME" = "schedule" ]; then
          echo "triggered schedule: $TRIGGERED_SCHEDULE"
        else
          echo "workflow was triggered manually."
        fi

--------------------------------------------------------------
Task 4: Path and Branch Filters

1. we should not run the pipeline for every small change
   
   name: smart source triggers
   on: 
     push:
       branches:
         - main
         - "release/**"
       paths:
         - "src/**"
         - "app/**"

2. Skipping selected changes:
   name: skipping documentation changes
   on: 
     push:
       branches:
         - main
         - "release/**"
       paths-ignore:
         - "*.md"
         - "docs/**"

3. paths vs paths-ignore:
    
--------------------------------------------------------------
Task 5: chain workflows using workflow_run:

we do this to trigger a workflow after completion of a workflow

1. workflow_run provides the conclusion and metadata of the completed workflow
   vi tests.yml

   name: Run tests

   here the workflow name is - run tests


2. creating deploy after tests workflow:
   vi deploy-after-tests.yml

Run Tests completes
   ↓
workflow_run event fires
   ↓
Read conclusion
   ├── success
   │      ↓
   │   deploy job runs
   │
   └── failure/cancelled
          ↓
       deployment-blocked runs
          ↓
       warning printed

name: Deploy-after-tests
on:
  workflow_run: 
    workflows:
      - "Run Tests"
    types:
      - completed
jobs:
  deploy:
    if: github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest

  deployment-blocked:
    if: github.event.workflow_run.conclusion != 'success'
    runs-on: ubuntu-latest

3.  workflow_call:
"Ye common workflow logic use karo."

workflow_run:
"Jab wo workflow finish ho jaye, tab mujhe start karo."    

--------------------------------------------------------------
Task 6: external trigger using repository_dispatch

often pipeline needs to be started with external tool like: jenkins migration bridge, servicenow approval, monitoring tool restarting

1. creating external workflow
name: external-deployment request

on:
  repository_workflow:
    types:
      - deploy-request



