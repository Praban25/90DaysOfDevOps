Day 48 – GitHub Actions Project: End-to-End CI/CD Pipeline

# Task 1: Set Up the Project Repo

Create a new repo called github-actions-capstone (or use your existing github-actions-practice)
Add a simple app — pick any one:
	* A Python Flask/FastAPI app with one endpoint
	* A Node.js Express app with one endpoint
	* Your Dockerized app from Day 36
Add a Dockerfile and a basic test (even a script that curls the health endpoint counts)
Add a README.md with a project description


==>

	* Create Your GitHub Repository
Go to GitHub and log in.
Click the + icon in the top right corner and select New repository.
Name your repository github-actions-capstone.
Choose Public or Private (Public is usually fine for learning projects).
Check the box that says "Add a README file".
Click Create repository.
Clone your new repository to your local machine using your terminal:

git clone https://github.com/YOUR-USERNAME/github-actions-capstone.git


	* Create a new file named app.py
vi app.py

from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/")
def home():
    return jsonify({"message": "Hello from the GitHub Actions Capstone App!"})

@app.route("/health")
def health():
    return jsonify({"status": "healthy"}), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
	
	
	* Create a file named requirements.txt
vi requirements.txt

flask==3.0.2


	* Create a file named Dockerfile
vi Dockerfile

# Use an official lightweight Python image
FROM python:3.11-slim

# Set the working directory inside the container
WORKDIR /app

# Copy requirements and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application code
COPY . .

# Expose the port the app runs on
EXPOSE 5000

# Command to run the application
CMD ["python", "app.py"]



	* Test Locally

docker build -t capstone-app .
docker run -p 5000:5000 capstone-app
Open http://localhost:5000/health in your browser or run 
curl http://localhost:5000/health in another terminal to confirm it returns {"status": "healthy"}. 
Then stop the container (Ctrl + C).


	* Create a script named test_app.py
vi test_app.py

import urllib.request
import json

def test_health():
    url = "http://127.0.0.1:5000/health"
    try:
        response = urllib.request.urlopen(url)
        data = json.loads(response.read().decode())
        assert response.status == 200
        assert data["status"] == "healthy"
        print("✅ Health check test passed successfully!")
    except Exception as e:
        print(f"❌ Test failed: {e}")
        exit(1)

if __name__ == "__main__":
    test_health()
	
	


You can do it on main branch directly or can create feature branch - test locally and then git add, commit, push to feature branch.
Raise PR and merge it to main.


----------------------------------------------------------------------------------------------------------

# Task 2: Reusable Workflow — Build & Test

Create .github/workflows/reusable-build-test.yml:

Trigger: workflow_call
Inputs: python_version (or node_version), run_tests (boolean, default: true)
Steps:
	Check out code
	Set up the language runtime
	Install dependencies
	Run tests (only if run_tests is true)
	Set output: test_result with value passed or failed
This workflow does NOT deploy — it only builds and tests.

==>

Using MAIN branch

Create .github/workflows/ folder structure in root folder.
vi reusable-build-test.yml

name: Reusable Build and Test

on:
  workflow_call:
    inputs:
      python_version:
        description: "Python version to use for setup"
        required: false
        type: string
        default: "3.11"
      run_tests:
        description: "Whether to execute test scripts"
        required: false
        type: boolean
        default: true
    outputs:
      test_result:
        description: "Result of the test execution"
        value: ${{ jobs.build-and-test.outputs.test_status }}

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    outputs:
      test_status: ${{ steps.run-tests.outputs.status }}

    steps:
      # 1. Check out code from the repository
      - name: Checkout Repository
        uses: actions/checkout@v4

      # 2. Set up the Python language runtime
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ inputs.python_version }}

      # 3. Install project dependencies
      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      # 4. Run tests conditionally based on the 'run_tests' input
      - name: Run Tests
        id: run-tests
        if: ${{ inputs.run_tests == true }}
        run: |
          echo "Running application tests..."
          python app.py &
          SERVER_PID=$!
          sleep 2
          python test_app.py
          TEST_EXIT=$?
          kill $SERVER_PID 2>/dev/null || true
          if [ $TEST_EXIT -eq 0 ]; then
            echo "status=passed" >> $GITHUB_OUTPUT
          else
            echo "status=failed" >> $GITHUB_OUTPUT
          fi
          exit $TEST_EXIT

      # 5. Fallback step if tests are skipped
      - name: Skip Tests Note
        if: ${{ inputs.run_tests == false }}
        run: |
          echo "Tests were skipped as per input configuration."
          echo "status=skipped" >> $GITHUB_OUTPUT
		  
		  
git add, commit & push to main branch.

-------------------------------------------------------------------------------------------------------

# Task 3: Reusable Workflow — Docker Build & Push

Create .github/workflows/reusable-docker.yml:

Trigger: workflow_call
Inputs: image_name (string), tag (string)
Secrets: docker_username, docker_token
Steps:
	Check out code
	Log in to Docker Hub
	Build and push the image with the given tag
	Set output: image_url with the full image path	
	
==>

Using MAIN branch ( Or can use feature branch and then merge PR )

Create .github/workflows/ folder structure in root folder.
vi reusable-docker.yml


name: Reusable Docker Build and Push

on:
  workflow_call:
    inputs:
      image_name:
        description: "Docker repository or image name (for example, github-actions-capstone)"
        required: true
        type: string
      tag:
        description: "Image tag to apply (for example, latest or a commit SHA)"
        required: true
        type: string
    secrets:
      docker_username:
        description: "Docker Hub username"
        required: true
      docker_token:
        description: "Docker Hub access token or password"
        required: true
    outputs:
      image_url:
        description: "Full pushed Docker image URL with tag"
        value: ${{ jobs.docker-build-push.outputs.image_url }}

jobs:
  docker-build-push:
    runs-on: ubuntu-latest
    outputs:
      image_url: ${{ steps.set-image-url.outputs.image_url }}

    steps:
      # 1. Check out code from the repository
      - name: Checkout Repository
        uses: actions/checkout@v4

      # 2. Log in to Docker Hub using passed secrets
      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.docker_username }}
          password: ${{ secrets.docker_token }}

      # 3. Build and push the Docker image
      - name: Build and Push Docker Image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ secrets.docker_username }}/${{ inputs.image_name }}:${{ inputs.tag }}

      # 4. Set the full image URL output for caller workflows
      - name: Set Image URL Output
        id: set-image-url
        run: |
          echo "image_url=${{ secrets.docker_username }}/${{ inputs.image_name }}:${{ inputs.tag }}" >> $GITHUB_OUTPUT


git add, commit and push to main.

-------------------------------------------------------------------------------------------------

# Task 4: PR Pipeline

Create .github/workflows/pr-pipeline.yml:

Trigger: pull_request to main (types: opened, synchronize)
Call the reusable build-test workflow:
	Run tests: true
Add a standalone job pr-comment that:
	Runs after the build-test job
	Prints a summary: "PR checks passed for branch: <branch>"
Do NOT build or push Docker images on PRs

Verify: Open a PR — does it run tests only (no Docker push)?

==>

Using MAIN branch ( Or can use feature branch and then merge PR )

vi .github/workflows/reusable-docker.yml 


name: PR Pipeline

on:
  pull_request:
    branches:
      - main
    types: [opened, synchronize]

jobs:
  build-test:
    uses: ./.github/workflows/reusable-build-test.yml
    with:
      python_version: "3.11"
      run_tests: true

  pr-comment:
    needs: build-test
    runs-on: ubuntu-latest
    steps:
      - name: Print PR Summary
        env:
          PR_BRANCH: ${{ github.head_ref }}
          TEST_RESULT: ${{ needs.build-test.outputs.test_result }}
        run: |
          echo "PR checks passed for branch: ${PR_BRANCH}"
          echo "Build and test result: ${TEST_RESULT}"
		  

git add, commit , push to feature branch - create PR and merge to main.

To test pr-pipeline wf
echo "Test PR-Pipeline" >> README.md
git add, commit , push to feature branch - create PR and merge to main.

Check action tab, it shows the PR-Pipeline wf run successfully.

-----------------------------------------------------------------------------------------------------

# Task 5: Main Branch Pipeline

Create .github/workflows/main-pipeline.yml:

Trigger: push to main
Job 1: Call the reusable build-test workflow
Job 2 (depends on Job 1): Call the reusable Docker workflow
	Tag: latest and sha-<short-commit-hash>
Job 3 (depends on Job 2): deploy job that:
	Prints "Deploying image: <image_url> to production"
	Uses environment: production (set this up in repo Settings → Environments)
	Requires manual approval if you've set up environment protection rules
	
Verify: Merge a PR to main — does it run tests → build Docker → deploy in sequence?

==>

Using MAIN branch and then create feature branch - feature/main-pipeline

vi .github/workflows/main-pipeline.yml 


name: Main Branch Pipeline

on:
  push:
    branches:
      # [~] INDENTED 4 SPACES under branches:
      - main

jobs:
  prep:
    runs-on: ubuntu-latest
    outputs:
      short_sha: ${{ steps.short-sha.outputs.short_sha }}
    steps:
      # [~] INDENTED 6 SPACES under steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      # [~] INDENTED 6 SPACES under steps:
      - name: Compute Short Commit Hash
        id: short-sha
        run: |
          echo "short_sha=$(git rev-parse --short=7 ${{ github.sha }})" >> $GITHUB_OUTPUT

  build-test:
    needs: prep
    uses: ./.github/workflows/reusable-build-test.yml
    with:
      python_version: "3.11"
      run_tests: true

  docker-build-push-latest:
    needs: [prep, build-test]
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image_name: github-actions-capstone
      tag: latest
    secrets:
      docker_username: ${{ secrets.DOCKER_USERNAME }}
      docker_token: ${{ secrets.DOCKER_TOKEN }}

  docker-build-push-sha:
    needs: [prep, build-test, docker-build-push-latest]
    # [-] DELETED: outputs: and image_url: lines removed from here
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image_name: github-actions-capstone
      tag: sha-${{ needs.prep.outputs.short_sha }}
    secrets:
      docker_username: ${{ secrets.DOCKER_USERNAME }}
      docker_token: ${{ secrets.DOCKER_TOKEN }}
          
  deploy:
    needs: docker-build-push-sha
    runs-on: ubuntu-latest
    environment: production
    steps:
      # [~] INDENTED 6 SPACES under steps:
      - name: Deploy to Production
        env:
          IMAGE_URL: ${{ needs.docker-build-push-sha.outputs.image_url }}
        run: |
          echo "Deploying image: ${IMAGE_URL} to production"

git add, commit , push to feature branch - create PR and merge to main.

Verification: Once merged into main, the Main Branch Pipeline run in Actions starts with zero syntax errors and runs prep -> build-test -> docker-build-push-latest -> 
docker-build-push-sha -> deploy.

----------------------------------------------------------------------------------------------------

# Task 6: Scheduled Health Check

Create .github/workflows/health-check.yml:

Trigger: schedule with cron '0 */12 * * *' (every 12 hours) + workflow_dispatch for manual testing
Steps:
	Pull your latest Docker image
	Run the container in detached mode
	Wait 5 seconds, then curl the health endpoint
	Print pass/fail based on the response
	Stop and remove the container
Add a step that creates a summary using $GITHUB_STEP_SUMMARY:
	echo "## Health Check Report" >> $GITHUB_STEP_SUMMARY
	echo "- Image: myapp:latest" >> $GITHUB_STEP_SUMMARY
	echo "- Status: PASSED" >> $GITHUB_STEP_SUMMARY
	echo "- Time: $(date)" >> $GITHUB_STEP_SUMMARY
	
	
==>

Switch to MAIN branch and create & switch to new feature branch (health-check-wf)
vi .github/workflows/health-check.yml


name: Scheduled Health Check

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:

jobs:
  health-check:
    runs-on: ubuntu-latest
    steps:
      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Pull Latest Image and Run Health Check
        id: check
        env:
          IMAGE_NAME: ${{ secrets.DOCKER_USERNAME }}/github-actions-capstone:latest
          CONTAINER_NAME: capstone-health-check
        run: |
          echo "Pulling image: ${IMAGE_NAME}"
          docker pull "${IMAGE_NAME}"

          echo "Starting container in detached mode..."
          docker run -d --name "${CONTAINER_NAME}" -p 5000:5000 "${IMAGE_NAME}"

          echo "Waiting 5 seconds for the application to start..."
          sleep 5

          echo "Checking http://127.0.0.1:5000/health..."
          if curl -sf http://127.0.0.1:5000/health > /tmp/health_response.txt; then
            echo "HEALTH CHECK: PASSED"
            cat /tmp/health_response.txt
            echo ""
            echo "status=PASSED" >> $GITHUB_OUTPUT
            exit 0
          else
            echo "HEALTH CHECK: FAILED"
            docker logs "${CONTAINER_NAME}" || true
            echo "status=FAILED" >> $GITHUB_OUTPUT
            exit 1
          fi

      - name: Stop and Remove Container
        if: always()
        env:
          CONTAINER_NAME: capstone-health-check
        run: |
          echo "Stopping and removing container ${CONTAINER_NAME}..."
          docker stop "${CONTAINER_NAME}" 2>/dev/null || true
          docker rm "${CONTAINER_NAME}" 2>/dev/null || true

      - name: Write Health Check Summary
        if: always()
        env:
          IMAGE_NAME: ${{ secrets.DOCKER_USERNAME }}/github-actions-capstone:latest
          CHECK_STATUS: ${{ steps.check.outputs.status || 'FAILED' }}
        run: |
          {
            echo "## Health Check Report"
            echo "- Image: \`${IMAGE_NAME}\`"
            echo "- Status: **${CHECK_STATUS}**"
            echo "- Time: $(date -u '+%Y-%m-%d %H:%M:%S UTC')"
          } >> "$GITHUB_STEP_SUMMARY"
		  
		  
		  
git add, commit and push to feature branch, create PR and push to Main branch.
Can see scheduled health check wf in Github action tab. Click on RUN Workflow tab.
The run pulls <githubuser>/github-actions-capstone:latest, prints HEALTH CHECK: PASSED, removes the container, and displays the Health Check Report on the run's 
Summary page.

-----------------------------------------------------------------------------------------------------------

# Task 7: Add Badges & Documentation

Add status badges for all your workflows to the repo README.md
Add a pipeline architecture diagram in your notes — draw (or describe) the flow:
	PR opened → build & test → PR checks pass
	Merge to main → build & test → Docker build & push → deploy
	Every 12 hours → health check
Fill in your notes: What would you add next? (Slack notifications? Multi-environment? Rollback?)

==>

Can update README.md file from main branch.

Open your README.md and paste these badges right under the main # GitHub Actions Capstone Project title:

# GitHub Actions Capstone Project

[![PR Pipeline](https://github.com/Praban25/github-actions-capstone/actions/workflows/pr-pipeline.yml/badge.svg)](https://github.com/Praban25/github-actions-capstone/actions/workflows/pr-pipeline.yml)
[![Main Branch Pipeline](https://github.com/Praban25/github-actions-capstone/actions/workflows/main-pipeline.yml/badge.svg)](https://github.com/Praban25/github-actions-capstone/actions/workflows/main-pipeline.yml)
[![Scheduled Health Check](https://github.com/Praban25/github-actions-capstone/actions/workflows/health-check.yml/badge.svg)](https://github.com/Praban25/github-actions-capstone/actions/workflows/health-check.yml)


Pipeline Architecture Diagram For Your README.md :

flowchart LR
    subgraph PR["1. Pull Request Flow"]
        A[PR Opened / Updated] --> B[reusable-build-test.yml]
        B --> C[PR Checks Pass & Summary]
    end

    subgraph MAIN["2. Main Branch Release Flow"]
        D[Merge / Push to main] --> E[reusable-build-test.yml]
        E --> F[reusable-docker.yml<br/>Push :latest & :sha-hash]
        F --> G[Deploy to production<br/>Manual Approval Gate]
    end

    subgraph CRON["3. Scheduled Monitoring Flow"]
        H[Every 12 Hours / Manual] --> I[Pull :latest & Run Container]
        I --> J[Curl /health & Write Step Summary]
    end
	
	
* "What Would You Add Next?"
Add a Future Improvements section to your README.md and notes covering the next natural upgrades for a production CI/CD pipeline:

Multi-Environment Promotion (staging -> production): Deploy automatically to a staging environment first, run integration smoke tests against staging, and require 
manual approval only before promoting the verified sha-<hash> image to production.

Automated Rollback Strategy: Because every release pushes an immutable sha-<short-commit-hash> tag alongside latest, add a rollback workflow (workflow_dispatch with 
a target_sha input) that redeploys a previous known-good SHA tag if a post-deploy health check fails.

Slack / Webhook Alerts on Failure: Add a failure notification step (if: failure()) using a webhook or Slack action in main-pipeline.yml and health-check.yml so broken 
builds or unhealthy containers immediately alert the team instead of waiting for someone to check the Actions tab.

Container Vulnerability Scanning & Caching: Add Trivy image scanning inside reusable-docker.yml before pushing to Docker Hub, and enable pip/Docker layer caching 
(cache-from: type=gha) to speed up workflow execution.

--------------------------------------------------------------------------------------------------------------------------

# Add a DevSecOps step to your main pipeline:

1. Add aquasecurity/trivy-action after the Docker build step to scan your image for vulnerabilities
2. Fail the pipeline if any CRITICAL severity CVE is found
3. Upload the scan report as an artifact
This is a preview of what you'll do in depth on Day 49. If you get this working today, you're already thinking like a DevSecOps engineer.

==>

Using MAIN branch and then switch to feature branch - feature/main-pipeline  (Update main-pipeline.yml)

vi .github/workflows/main-pipeline.yml 


name: Main Branch Pipeline

on:
  push:
    branches:
      - main

jobs:
  prep:
    runs-on: ubuntu-latest
    outputs:
      short_sha: ${{ steps.short-sha.outputs.short_sha }}
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Compute Short Commit Hash
        id: short-sha
        run: |
          echo "short_sha=$(git rev-parse --short=7 ${{ github.sha }})" >> $GITHUB_OUTPUT

  build-test:
    needs: prep
    uses: ./.github/workflows/reusable-build-test.yml
    with:
      python_version: "3.11"
      run_tests: true

  docker-build-push-latest:
    needs: [prep, build-test]
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image_name: github-actions-capstone
      tag: latest
    secrets:
      docker_username: ${{ secrets.DOCKER_USERNAME }}
      docker_token: ${{ secrets.DOCKER_TOKEN }}

  docker-build-push-sha:
    needs: [prep, build-test, docker-build-push-latest]
    uses: ./.github/workflows/reusable-docker.yml
    with:
      image_name: github-actions-capstone
      tag: sha-${{ needs.prep.outputs.short_sha }}
    secrets:
      docker_username: ${{ secrets.DOCKER_USERNAME }}
      docker_token: ${{ secrets.DOCKER_TOKEN }}

  security-scan:
    needs: [prep, docker-build-push-sha]
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Scan Image for CRITICAL Vulnerabilities
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          scan-type: "image"
          image-ref: "${{ secrets.DOCKER_USERNAME }}/github-actions-capstone:sha-${{ needs.prep.outputs.short_sha }}"
          format: "table"
          output: "trivy-report.txt"
          severity: "CRITICAL"
          exit-code: "1"

      - name: Upload Trivy Scan Report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: trivy-critical-report-sha-${{ needs.prep.outputs.short_sha }}
          path: trivy-report.txt
          if-no-files-found: warn

  deploy:
    needs: [docker-build-push-sha, security-scan]
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Deploy to Production
        env:
          IMAGE_URL: ${{ needs.docker-build-push-sha.outputs.image_url }}
        run: |
          echo "Deploying image: ${IMAGE_URL} to production"
		  
		  
git add, commit and push to feature branch, create PR and push to Main branch.		  
		  
Verification: In the Main Branch Pipeline run under Actions, security-scan runs after docker-build-push-sha. If no CRITICAL CVEs exist, security-scan passes, uploads 
trivy-critical-report-sha-<short_sha> under Artifacts, and allows deploy to run; if a CRITICAL CVE is found, security-scan fails with exit code 1, still uploads the 
artifact, and blocks deploy.

-----------------------------------------------------------------------------------------------------
