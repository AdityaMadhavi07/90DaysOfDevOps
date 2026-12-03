
---------------------------------------------
Task 1: set up project

1. required files for testing: working app, automated test and dockerfile
2. creating flask application:
    vi main.py

from flask import Flask, jsonify

app = Flask(__name__)

# defining root endpoint
@app.get("/")
def home():
  return jsonify(message="day 49=8 ci/cd is working"), 200

# defining health point for pipeline and monitoring
@app.get("/health")
def health():
  return jsonify(status="UP"), 200

# development server will auto-start when file gets executed
if __name__ == "__main__"
  app.run(host="0.0.0.0", port=5000)

3. defining dependencies:
   vi requirements.txt

   Flask==3.1.2
   pytest==9.0.1
   gunicorn==23.0.0

   ci runner = reads requirements
   pip flask = installs pytest and gunicorn
   pytest = runs app test
   docker container = starts flask app through gunicorn


4. adding basic automated tests:
    vi test_app.py

from app.main import app

# test to verify the root endpoint
def test_home_endpoint():
  client = app.test_client()  #creating test client of flask
  response = client.get("/")  #snding request to root endpoint
  assert response.status_code == 200  #verify successful http response

# test to verify the health endpoint
def test_health_endpoint():
  client = app.test_client()
  response = client.get("/health")
  assert response.status_code == 200
  assert response.get_json()["status"] == "UP"

5. creating docker file
   dockerfile

#make lightwt python runtime = base image
FROM python:3.12-slim 
# setting working dir in container
WORKDIR /app
# copying dependencies file for better caching
COPY requirements.txt .
# install the required python packages
RUN pip install --no-cache-dir -r requirements.txt
# copy app source code to image
COPY app/ ./app
# documenting app intended container port
EXPOSE 5000
# running gunicorn server after container start
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app.main:app"]

6. adding .dockerignore
   
   .git
   .github
   __pycache__
   *.pyc
   tests
   .venv #excluding virtual env


---------------------------------------------
Task 2: reusable build and test workflow

1. creating build test workflow:
   vi reusable-build-test.yml

name: Reusable Build and test
on:
  workflow_call:
    inputs:
      python_version:
        type:
        default:
        required:
      run_tests:
        type:
        default:
        required:
    outputs:
      test_result:
        description:
        value:
jobs: 

---------------------------------------------
Task 3: reusable docker build and push workflow:

1. creating github reusable workflow:
   reusable-docker.yml

name: reusable docker build and push
on:  
  workflow_call:
    inputs:
      image_name:
        type:
        required:
      tag:
        type:
        required:
    secrets:
      registry_token:
        required:
    outputs:
      image_url:
        description:
        value:

jobs:
  docker:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image_url:
    steps:
      - name:
        uses:

      - name:
        uses:

---------------------------------------------
Task 4: Pull Request Pipeline

1. creating PR pipeline

name: PR pipeline

on:
  pull_request:
    branches:
      - main:
    types:
      - opened
      - synchronize
      
jobs:
  build-test:
    uses: ./.github/workflows/reusable-build-test.yml
    with:
      python-version: "3.12"
      run_test: true

  pr-comment:
    needs: build-test
    runs-on: ubuntu-latest
    steps:
      - name: Print PR checks summary
        env:
          PR_BRANCH: ${{ github.head_ref }}

---------------------------------------------
Task 5: Creating production environment

1. production: deployment protection rules, required reviewers, select reviewer
    - main pp test + docker = completes the publish
    - deploy job production = request env 
    - protection rules enables this will pause the workflow
    - required reviewer = provide approval

2. creating main pp:
    main-pipeline.yml

name: Main CI/CD pp

on:
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  build-test:
    uses: ./.github/workflows/reusable-build-test.yml
    with: #passing workflow i/p
     python_version: "3.12"
     run_tests: true  #automated tests

  # short SHA and lowercase image
  prepare:
    needs: build-test
    runs-on: ubuntu-latest
    outputs:
      image_name: ${{ steps.values.outputs.image_name }}
      image_tag: ${{ steps.values.outputs.image_tag }}
    
    steps:
      - name: Prepare image values
        id: values
        shell: bash
        run: |
          REPOSITORY_NAME=$(echo "$GITHUB_REPOSITORY" | TR '[:upper:]' '[:lower:]')

          # extracting first 7 commit characters
          SHORT_SHA="${GITHUB_SHA::7}"

          echo "image_name=ghcr.io/${REPOSITORY_NAME}" >> "$GITHUB_OUTPUT"

          echo "image_tag=sha-${SHORT_SHA}" >> "$GITHUB_OUTPUT"
    

  docker:
    needs: 
      - build-test
      - prepare
    
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image_name: ${{ needs.prepare.outputs.image_name }}
      tag: ${{ needs.prepare.outputs.image_tag }}
    secrets:
      registry_token: ${{ secrets.GITHUB_TOKEN }}
     


  deploy:
    needs: docker
    environment: production
    runs-on: ubuntu-latest
    steps:
      - name: Deploy published image
        env:
          IMAGE_URL: ${{ needs.docker.outputs.image_url }}
        run: |
          echo "Deploying image:$IMAGE_URL to production"
          echo "deployment simulation completed"

3. build-test -> prepare -> docker -> deploy
   
---------------------------------------------
Task 6: Scheduled Health Check

1. GHCR package visiblity must be public
2. creating health-check workflow:
vi health-check.yml

name: Container Health Check

on: 
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:

jobs:
  health-check:
    runs-on: ubuntu-latest
    steps:
      - name: Prepare image name
        id: image
        shell: bash
        run: |
          REPOSITORY_NAME=$(echo "$GITHUB_REPOSITORY" | tr '[:upper:]' '[:lower:]')

          echo "image_url=ghcr.io/${REPOSITORY_NAME}:latest" >> "$GITHUB_OUTPUT"

      - name: pull latest image
        env: 
          IMAGE_URL: ${{ steps.image.outputs.image_url }}
        run: docker pull "$IMAGE_URL"

      - name: start container
        env:
          IMAGE_URL: ${{ steps.image.outputs.image_url }}
        run: |
          docker run -d \ #starts container in the BG
            --name capstone-health \
            -p 5000:5000 \
            "$IMAGE_URL"

      
      - name: wait for application
        run: sleep 5
      
      - name: check health point
        id: health
        run: |
          echo "health status code: $STATUS_CODE"

          if [ "$STATUS_CODE" = "200" ]; then
            echo "health check passed."
            echo "status=PASSED" >> "$GITHUB_OUTPUT"
          else
            echo "health check failed"
            echo "status=FAILED" >> $GITHUB_OUTPUT"
            exit 1
          fi

      - name: create health check summary
        if: always()
        env:
          IMAGE_URL: ${{ steps.image.outputs.image_url }}
          # if health check is missing, it marks as failed
          HEALTH_STATUS: ${{ steps.health.outputs.status || 'FAILED' }}
          run: |
            echo "## health check report" >> "$GITHUB_STEP_SUMMARY"
            echo "image: $IMAGE_URL" >> "$GITHUB_STEP_SUMMARY"
            echo "status: $HEALTH_STATUS" >> "$GITHUB_STEP_SUMMARY"
            echo "time: $(date -u)" >> "$GITHUB_STEP_SUMMARY"
      
      - name: stop and remove container
        if: always()

        run: docker rm -f capstone-health || true

note: if: always()
        means: this step will run always, summary will be generated always, container removal and resources cleanup will happen always

---------------------------------------------
Task 7: Adding github badges and documentation


Pull Request opened/updated
          ↓
     PR Pipeline
          ↓
Reusable Build and Test
          ↓
      Tests pass
          ↓
   PR summary printed


PR merged to main
          ↓
    Main Pipeline
          ↓
Reusable Build and Test
          ↓
  Prepare image values
          ↓
Reusable Docker Workflow
          ↓
Build and push to GHCR
          ↓
Production environment approval
          ↓
    Deploy simulation


Every 12 hours
          ↓
Scheduled Health Check
          ↓
Pull latest GHCR image
          ↓
Run container
          ↓
Call /health
          ↓
Publish Actions summary







