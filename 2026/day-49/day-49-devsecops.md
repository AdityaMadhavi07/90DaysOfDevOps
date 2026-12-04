
------------------------------------------------------------------
Task 1: Scan docker img for vul

1. scanning docker image for vuls:
    - using trivy
    - trivy identifies the known vuls from os-pkg and app-lib of image
    - security scanning must be done after build and before push
2. adding Trivy Image Scanning:
            - name: Scan Docker Image # Step ka readable name
              uses: aquasecurity/trivy-action@v0.36.0 # Trivy scanner action
              with: # Trivy ko inputs provide karta hai
                image-ref: 'my-app:latest' # Locally built Docker image
                format: 'table' # Results table format mein
                exit-code: '1' # Vulnerability milne par step fail
                severity: 'CRITICAL,HIGH' # Sirf HIGH aur CRITICAL check

    image-ref: identifies docker img
    format: o/p format = table, json and sarif
    exit-code: failure control on scan findings
    severity: vul-severity filter
    ignore-unfixed: ignores unfixed vulnerabilities
    vuln-type: os/lib vul categories


------------------------------------------------------------------
Task 2:  enable github secret scanning:

1. we need to detect accidently committed credentials: 
   by enabling secret scanning
2. repo -> settings -> adv security -> secret scanning (enable it)
   Also enable Push button, as it blocks the keys before entering into the repo
3. understanding secret-leakage:
   - github does not detect every pwd, only the detection supported-patterns
   - if the pwd is committed, then deleting the file wont help, since it is already exposed, so we need to revoke/rotate the pwd

------------------------------------------------------------------
Task 3: scan dependencies for vuls

1. github dependency review action: used to auto-detect the vulnerable packages introduced through a PR
2. dependency review: purpose is to identify the dependency risks introduced just before the PR merge
Adding dependency review:
    - PR check must fail when we encounter CRITICAL vulnerable dependency
    dependency-review: # New security job
    runs-on: ubuntu-latest # Ubuntu runner use karega
    permissions: # Job token permissions
      contents: read # Repository read access
    steps: # Job ke execution steps
      - name: Checkout Repository # Source checkout step
        uses: actions/checkout@v4 # Repository checkout karta hai
      - name: Check Dependencies # Dependency scan step
        uses: actions/dependency-review-action@v4 # Review action
        with: # Action configuration
          fail-on-severity: critical # Critical findings par fail

Note: 
- dependency review must run before PULL-Requests, so vuls are not included in project
- 2 github action can run in || if they dont have any dependency defined within themselves
- one job reads other jobs output:
  - needs.<job-id>.outputs.<output-name> 

------------------------------------------------------------------
Task 4: adding permissions to workflows

1. aim is to restrict github actions from having unnessesary repo-permissions
   (principle of least privilege)
   Github_token permissions must be minimum
2. restricting main pp permissions:
   name:
   on:
   permissions:
     contents: read
     packages: write # only if docker-image is being pushed using Github_Token
   jobs:

packages: write | this is req for publishing to GHCR using GITHUB_TOKEN
security-events: write | req to upload SARIF security findings
contents: write | modify repo contents

------------------------------------------------------------------
Task 5: understanding complete secure pp

1. code merged in MAIN branch -> app build + test -> docker image is created -> trivy scans img  -> no blocking vuls then img is pushed -> deployment executed
2. security gate: automated check that blocks the pp progression if any security req FAIL
3. security scanning does not guarantee that app is secure. It only helps detecting known risks

------------------------------------------------------------------
