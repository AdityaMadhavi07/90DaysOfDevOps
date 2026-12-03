
--------------------------------------------------------------------
Task 1: 

flow:
Caller Workflow
      ↓
Reusable Workflow
      ↓
Build version output
      ↓
Caller ka next job

Separate flow:

Workflow step
      ↓
Composite Action
      ↓
Multiple reusable steps

1. reusable workflow: 
   it is complete gh actions workflow that can be called by another workflow

2. workflow_call trigger:
   on:
     workflow_call: # this workflow will be executed when it gets called by another workflow

    reusable workflow must be placed in .github/workflows path and must have workflow_call trigger.
    sub-directories are not supported

3. diff between reusable workflow and regular action (uses:)
   - reusable workflow:
     - this is called on JOB level
        jobs:
          build:
            uses: ./github/workflows/reusable-build.yml
     - jobs can be multiple 
     - different runners
     - inputs, secrets and outputs are supported
     - uses complete CI/CD process

   - regular/composite action
     - this is called in Step Level
        steps:
          - uses: ./.github/actions/setup-and-greet
     - multiple steps are combined
     - separate jobs cannot be defined
     - caller job must have same runner

4. path of reusable workflow file:
    .github/workflows/reusable-build.yml

--------------------------------------------------------------------
Task 2: creating first reusable workflow:

caller workflows will call- app name, env and req secret

1. creation of reusable workflows: .github/workflows/reusable-workflows.yml
2. defining workflow_call, i/p and secret: workflow i/p and secrets are defined inside the workflow_call



name: Reusable Build Workflow

on:   #workflow trigger config
  workflow_call:
    inputs:   #expected i/p values from the caller
      app_name: 
        type: string
        required: true
        description: "App name to build"  #purpose of taking this i/p
      environment:  #defines target env input
        type: string
        required: true
        default: "staging"
        description: "target deployment env"
    secrets:
      docker_token:
        required: true
        description: "Token passed securely by the caller"
    outputs:
      build_version:
        description: "Generated application build version"
        value: ${{ jobs.build.outputs.build_version }}

  jobs:
    build:  #internal ID of build job
      name: Reusable Build
      runs-on: ubuntu-latest

      outputs:
        build_version: ${{ steps.version.outputs.build_version }}
      steps: 
        - name: Checkout source code
          uses: actions/checkout@v4

        - name: Display Build information
          run: |  #executes bash commands
            echo "Building ${{ inputs.app_name }} for ${{ inputs.environment }}"

        - name: Verify Docker Token
          env: #passes secret to step level env var
            DOCKER_TOKEN: ${{ secrets.docker_token }}
          run: |
            if [ -n "$DOCKER_TOKEN" ]; then
              echo "Docker token is set: true"
            else
              echo "Docker token is set; false"
              exit 1
            fi

        - name: Generate Build Version
          id: version #giving id to step so that o/p can be referenced
          shell: bash
          run: |
            SHORT_SHA="${GITHUB_SHA::7}"
            BUILD_VERSION="v1.0-${SHORT_SHA}"
            echo "build_version=${BUILD_VERSION}" >> "$GITHUB_OUTPUT"
            echo "Generated build version: ${BUILD_VERSION}"
 
3. why DOCKER_TOKEN secret?
   - we will just check if the secret is configured
   - repo -> settings -> secret and var -> actions -> new repo secret

4. this file wont run independently as it has trigger on workflow_call:

--------------------------------------------------------------------
Task 3: Creating a caller workflow

10:03 am - 10:24 am

reusable workflow can be understood like a function, caller workflow triggers that function and passes i/p + secrets

1. caller file must be created in the same path as the reusable workflow:
   - touch .github/workflows/call-build.yml

2. vi caller workflow


name: Call reusable build

on: 
  workflow_dispatch:

jobs:
  build: #JOB_ID OF REUSABLE WORKFLOW 
    uses: ./.github/workflows/reusable-build.yml
    with: #this reusable-workflow has app_name and env as required
      app_name: "my-web-app"
      environment: "production"
    secrets: 
      docker_token: ${{ secrets.DOCKER_TOKEN }}

  display-version:
    needs: build
    name: Display Build Version
    runs-on: ubuntu-latest
    steps: 
      - name: Print Build Version
        run: |
          echo "Received build version:${{ needs.build.outputs.build_version }}"

3. run the workflow
4. verification:
    - verify that the actual secret value must not be visible
  
--------------------------------------------------------------------
Task 4: Adding output of reusable workflow

1. adding code to reusable-build.yml:

outputs:
  build_version:
    description: "Generated application build version"
    value: ${{ jobs.build.outputs.build_version }}


this will come under workflow_call: in line with inputs, secrets then outputs:

2. Defining Job output:
   
   outputs:
     build_version: ${{ steps.version.outputs.build_version }}

this is to be added in the reusable workflow, after runs-on

3. generating version:
   Unique build version is generated from git-commit

4. Reading output from caller workflow:

--------------------------------------------------------------------
Task 5: Creating Composite Action

composite action bundle the repeated steps
   
1. creation path of composite action:
   .github/actions/setup-and-greet/action.yml

2. defining composite action inputs:

name: Setup and Greet

description: "Prints a greeting, date and runner operating system"

inputs:
  name: 
    description: "Name of the person to greet"
    required: true

  language:
    description: "language used for greeting"
    required: false
    default: "en"

outputs:
  greeted:
    description: "Shows if greeting is completed"
    value: ${{ steps.greet.outputs.greeted }}

runs:
  using: "composite"
  steps:
    - name: Print Greeting
      id: greet
      shell: bash
      run: |
        if [ "${{ inputs.language }}" = "en" ]; then
          echo "Hello, ${{ inputs.name }}!"
        elif [ "${{ inputs.language }}" = "hi" ]; then
          echo "Namaste, ${{ inputs.name }}!"
        elif [ "${{ inputs.language }}" = "mr" ]; then
          echo "Namaskar, ${{ inputs.name }}!"
        else
          echo "Hello, ${{ inputs.name }}!"
        fi

        echo "greeted=true" >> "$GITHUB_OUTPUT"

    - name: Print current date
      shell: bash
      run: |
        echo "Current Date: $(date -u)"

    - name: Print runner operating system
      shell: bash
      run: |
        echo "Runner OS: $RUNNER_OS"

3.  using composite action in Workflow: vi use-composite-action.yml

name: Use Setup and Greet Action

on: 
  workflow_dispatch:
  push:
    branches:
      - main
    paths:
      - "./github/actions/setup-and-greet/**"
      - ".github/workflows/use-composite-action.yml"

jobs:
  greet:
    name: Test Composite Action
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: run set-up and greet action
        id: greeting
        uses: ./.github/actions/setup-and-greet
        with:
          name: "Aditya"
          language: "hi"

      - name: Display action output
        run: |
          echo "Greeting Completed: ${{ steps.greeting.outputs.greeted }}"

4. run the pipelines

--------------------------------------------------------------------
Task 6: Reusable Workflow vs Composite Action

1. to reuse multiple jobs -> reusable workflow
   to reuse multiple steps -> composite action
