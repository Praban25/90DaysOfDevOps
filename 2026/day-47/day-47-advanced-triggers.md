Day 47 – Advanced Triggers: PR Events, Cron Schedules & Event-Driven Pipelines

# Task 1: Pull Request Event Types

Create .github/workflows/pr-lifecycle.yml that triggers on pull_request with specific activity types:

Trigger on: opened, synchronize, reopened, closed
Add steps that:
Print which event type fired: ${{ github.event.action }}
Print the PR title: ${{ github.event.pull_request.title }}
Print the PR author: ${{ github.event.pull_request.user.login }}
Print the source branch and target branch
Add a conditional step that only runs when the PR is merged (closed + merged = true)
Test it: create a PR, push an update to it, then merge it. Watch the workflow fire each time with a different event type.


==>

Using github-actions-practise repo

Go to main branch and then create branch as feature\pr-lifecycle

Then..
vi .github/workflows/pr-lifecycle.yml


name: PR Lifecycle Tracker

on:
  pull_request:
    types: [opened, synchronize, reopened, closed]

jobs:
  track-lifecycle:
    name: Log PR Event
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Print Pull Request Details
        run: |
          echo "=========================================="
          echo "🚀 Event Type Fired: ${{ github.event.action }}"
          echo "📝 PR Title:         ${{ github.event.pull_request.title }}"
          echo "👤 PR Author:        ${{ github.event.pull_request.user.login }}"
          echo "🌿 Source Branch:    ${{ github.event.pull_request.head.ref }}"
          echo "🎯 Target Branch:    ${{ github.event.pull_request.base.ref }}"
          echo "=========================================="

      - name: Execute on Merge Only
        if: github.event.action == 'closed' && github.event.pull_request.merged == true
        run: |
          echo "🎉 SUCCESS: Pull request #${{ github.event.pull_request.number }} was successfully merged!"
          echo "Merged into target branch: ${{ github.event.pull_request.base.ref }}"
		  
		  
Tested with creating new PR, pushing new commits (synchronize) and merging the PR.. Workflow works as expected.

-----------------------------------------------------------------------------------------------------------------------

# Task 2: PR Validation Workflow

Create .github/workflows/pr-checks.yml — a real-world PR gate:

Trigger on pull_request to main
Add a job file-size-check that:
Checks out the code
Fails if any file in the PR is larger than 1 MB
Add a job branch-name-check that:
Reads the branch name from ${{ github.head_ref }}
Fails if it doesn't follow the pattern feature/*, fix/*, or docs/*
Add a job pr-body-check that:
Reads the PR body: ${{ github.event.pull_request.body }}
Warns (but doesn't fail) if the PR description is empty
Verify: Open a PR from a badly named branch — does the check fail?

==>

Go to main branch and then create branch as feature\pr-validation

Then..
vi .github/workflows/pr-validation-check.yml


name: PR Validation Gate

on:
  pull_request:
    branches:
      - main

jobs:
  file-size-check:
    name: Check File Size
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Verify Changed Files Size (< 1MB)
        run: |
          BASE_BRANCH="${{ github.event.pull_request.base.ref }}"
          git fetch origin "$BASE_BRANCH"
          
          FAILED=0
          # 1 MB in bytes = 1048576
          MAX_SIZE=1048576

          echo "Scanning files changed against origin/$BASE_BRANCH..."
          for file in $(git diff --name-only origin/$BASE_BRANCH HEAD); do
            if [ -f "$file" ]; then
              # Cross-platform file size check (Linux/macOS compatible)
              size=$(stat -c%s "$file" 2>/dev/null || stat -f%z "$file" 2>/dev/null || echo 0)
              if [ "$size" -gt "$MAX_SIZE" ]; then
                echo "❌ File '$file' is too large ($size bytes). Limit is 1MB."
                FAILED=1
              else
                echo "✅ Passed: $file ($size bytes)"
              fi
            fi
          done

          if [ "$FAILED" -eq 1 ]; then
            echo "Error: One or more files exceed the 1MB size limit."
            exit 1
          fi

  branch-name-check:
    name: Check Branch Name
    runs-on: ubuntu-latest
    steps:
      - name: Validate Branch Naming Convention
        run: |
          BRANCH="${{ github.head_ref }}"
          echo "Checking source branch: '$BRANCH'"
          
          # Match feature/*, fix/*, or docs/*
          if [[ ! "$BRANCH" =~ ^(feature|fix|docs)/ ]]; then
            echo "❌ Error: Branch name '$BRANCH' is invalid."
            echo "Branch names must start with 'feature/', 'fix/', or 'docs/'."
            exit 1
          fi
          
          echo "✅ Branch name '$BRANCH' complies with guidelines."

  pr-body-check:
    name: Check PR Description
    runs-on: ubuntu-latest
    steps:
      - name: Verify PR Body Exists
        run: |
          BODY=$(cat << 'EOF'
          ${{ github.event.pull_request.body }}
          EOF
          )
          
          # Strip leading/trailing whitespaces
          BODY_TRIMMED="$(echo -e "$BODY" | tr -d '[:space]')"
          
          if [ -z "$BODY_TRIMMED" ]; then
            echo "⚠️ WARNING: This pull request is missing a description."
            echo "Please add a description to help reviewers understand your changes."
            # Exit 0 so it warns without failing the pipeline
          else
            echo "✅ PR description is present."
          fi
		  
		  
Commit and push to feature\pr-validation and then create PR. Check and observe Action tabs workflows in github.

To cross check, create new branch like test/pr-validation-check and update somehting and try to pust to main. 
Now check Action tab - PR Validation Gate workflow will fail as the branch format is not valid.

-----------------------------------------------------------------------------------------------------------

# Task 3: Scheduled Workflows (Cron Deep Dive)

Create .github/workflows/scheduled-tasks.yml:

Add a schedule trigger with cron: '30 2 * * 1' (every Monday at 2:30 AM UTC)
Add another cron entry: '0 */6 * * *' (every 6 hours)
In the job, print which schedule triggered using ${{ github.event.schedule }}
Add a step that acts as a health check — curl a URL and check the response code
Write in your notes:

	1. The cron expression for: every weekday at 9 AM IST
	2. The cron expression for: first day of every month at midnight
	3. Why GitHub says scheduled workflows may be delayed or skipped on inactive repos
Important: Also add workflow_dispatch so you can test it manually without waiting for the schedule.

==>

Go to main branch and then create branch as feature\scheduled-tasks

Then..
vi .github/workflows/scheduled-tasks.yml


name: Scheduled Health Check & Tasks

on:
  schedule:
    # 1. Every Monday at 2:30 AM UTC
    - cron: '30 2 * * 1'
    # 2. Every 6 hours
    - cron: '0 */6 * * *'
  
  # Allows manual triggering for testing purposes
  workflow_dispatch:

jobs:
  health-check:
    name: Run Health Check
    runs-on: ubuntu-latest
    steps:
      - name: Identify Trigger
        run: |
          echo "=========================================="
          echo "Trigger Event: ${{ github.event_name }}"
          if [ "${{ github.event_name }}" = "schedule" ]; then
            echo "⏰ Matched Cron Schedule: ${{ github.event.schedule }}"
          else
            echo "🛠️ Manually triggered via workflow_dispatch"
          fi
          echo "=========================================="

      - name: Perform Health Check (Curl URL)
        run: |
          echo "Pinging target endpoint..."
          # Example using GitHub's status API as a sample health check target
          URL="https://www.githubstatus.com/api/v2/status.json"
          
          HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$URL")
          
          echo "Target URL: $URL"
          echo "HTTP Response Status Code: $HTTP_STATUS"
          
          if [ "$HTTP_STATUS" -eq 200 ]; then
            echo "✅ Health check passed successfully!"
          else
            echo "❌ Health check failed with status code: $HTTP_STATUS"
            exit 1
          fi


git add, commit and push - create PR and merged to main. Checked in action Tab and run "Scheduled Health Check & Tasks" workflow and it gives expected results.

Notes : 

1. Cron Expression for: Every weekday at 9 AM IST
	* The Time Conversion: IST (Indian Standard Time) is UTC +5:30.
	* 9:00 AM IST minus 5 hours 30 minutes = 3:30 AM UTC.
	* The Weekdays: Monday through Friday corresponds to days 1-5 (or 1,2,3,4,5).

Cron Expression:
30 3 * * 1-5


2. Cron Expression for: First day of every month at midnight
	* Midnight: Hour 0, Minute 0.
	* First day of the month: Day of the month 1.
	* Every month / Any day of the week: Month *, Day of the week *.

Cron Expression:
0 0 1 * *


3. Why GitHub says scheduled workflows may be delayed or skipped on inactive repos
Resource Optimization: GitHub hosts millions of public and private repositories. Running scheduled jobs requires continuous background workers. To prevent resource starvation 
from abandoned or inactive projects, GitHub throttles or deprioritizes repositories that haven't had any repository activity (pushes, code commits, etc.) for a certain period.

Automatic Pause: If a repository goes completely inactive (typically around 60 days of no git push activity), GitHub will automatically pause scheduled workflows until someone 
pushes a new commit or manually triggers the workflow via workflow_dispatch.

------------------------------------------------------------------------------------------------------------

# Task 4: Path & Branch Filters

Create .github/workflows/smart-triggers.yml:

Trigger on push but only when files in src/ or app/ change:
on:
  push:
    paths:
      - 'src/**'
      - 'app/**'
Add paths-ignore in a second workflow that skips runs when only docs change:
paths-ignore:
  - '*.md'
  - 'docs/**'
Add branch filters to only trigger on main and release/* branches
Test it: push a change to a .md file — does the workflow skip?
Write in your notes: When would you use paths vs paths-ignore?

==>

Go to main branch and then create branch as feature\smart-triggers

Then..
vi .github/workflows/smart-triggers.yml


name: Smart Triggers & Filters

on:
  push:
    branches:
      - main
      - 'release/*'
    paths:
      - 'src/**'
      - 'app/**'
      - '!*.md'
      - '!docs/**'

jobs:
  smart-build:
    name: Filtered Build & Test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Build
        run: |
          echo "🚀 Triggered because a change was pushed to src/ or app/ on an allowed branch!"
          echo "Branch: ${{ github.ref_name }}"
          echo "Commit: ${{ github.sha }}"
		  

git add, commit, push and raise PR, merge to main. Then go to main branch and update readme file somehting. commit and push. It ignoring .md file and do nothing.


Notes: When to Use paths vs paths-ignore:

	* Use paths (Whitelist) when:
Your repository contains a monorepo or multiple distinct services/packages, and you want a specific workflow to run only when its respective folder changes (e.g., running 
backend tests only when backend/** changes, ignoring frontend updates).

	* Use paths-ignore (Blacklist) when:
You want your standard CI pipeline to run for most code commits by default, but you want to explicitly exclude non-functional administrative changes like documentation updates 
(*.md), license changes, style guides, or asset-only folder tweaks that don't require code compilation or test execution.

-----------------------------------------------------------------------------------------------------------

# Task 5: workflow_run — Chain Workflows Together

Create two workflows:

	.github/workflows/tests.yml — runs tests on every push
	.github/workflows/deploy-after-tests.yml — triggers only after tests.yml completes successfully:
		on:
		  workflow_run:
			workflows: ["Run Tests"]
			types: [completed]
In the deploy workflow, add a conditional:
	* Only proceed if the triggering workflow succeeded (${{ github.event.workflow_run.conclusion == 'success' }})
	* Print a warning and exit if it failed
Verify: Push a commit — does the test workflow run first, then trigger the deploy workflow?

==>

Go to main branch and then create branch as feature\chain-workflows

Then..
vi .github/workflows/test-before-deploy.yml

name: Run Tests

on:
  push:
    branches:
      - main

jobs:
  test:
    name: Run Unit Tests
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Simulate Test Suite
        run: |
          echo "Running application test suite..."
          echo "All unit tests passed successfully! ✅"



vi .github/workflows/deploy-after-test.yml

name: Deploy After Tests

on:
  workflow_run:
    workflows: ["Run Tests"]
    types:
      - completed

jobs:
  deploy:
    name: Conditional Deployment
    runs-on: ubuntu-latest
    steps:
      - name: Check Upstream Workflow Status
        run: |
          echo "=========================================="
          echo "Upstream Workflow: ${{ github.event.workflow.name }}"
          echo "Upstream Conclusion: ${{ github.event.workflow_run.conclusion }}"
          echo "=========================================="
          
          if [ "${{ github.event.workflow_run.conclusion }}" != "success" ]; then
            echo "⚠️ WARNING: Upstream 'Run Tests' workflow failed or was canceled."
            echo "Conclusion was: ${{ github.event.workflow_run.conclusion }}"
            echo "Aborting deployment step."
            exit 1
          else
            echo "✅ Upstream tests passed successfully!"
          fi

      - name: Checkout code
        uses: actions/checkout@v4

      - name: Simulate Deployment
        run: |
          echo "🚀 Starting deployment to production..."
          echo "Application deployed successfully!"


Git add, commit, push, Raise PR and merge to main branch.


Observe the Actions Tab:
	* Go to your repository's Actions tab on GitHub.
	* You will see Run Tests start and finish first.
	* The moment Run Tests completes with a success status, GitHub automatically triggers the Deploy After Tests workflow.
	* Open the deploy workflow logs to confirm it successfully detected the upstream success conclusion and executed the deployment simulation steps.
	
-----------------------------------------------------------------------------------------------------

# Task 6: repository_dispatch — External Event Triggers

Create .github/workflows/external-trigger.yml with trigger repository_dispatch
Set it to respond to event type: deploy-request
Print the client payload: ${{ github.event.client_payload.environment }}
Trigger it using curl or gh:
	gh api repos/<owner>/<repo>/dispatches \
	  -f event_type=deploy-request \
	  -f client_payload='{"environment":"production"}'
Write in your notes: When would an external system (like a Slack bot or monitoring tool) trigger a pipeline?

==>

Go to main branch and then create branch as feature\external-trigger

Then..
vi .github/workflows/external-trigger.yml


name: External Repository Dispatch

on:
  repository_dispatch:
    types: [deploy-request]

jobs:
  handle-dispatch:
    name: Process External Payload
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Read Client Payload
        run: |
          echo "=========================================="
          echo "🌐 Received repository_dispatch event!"
          echo "📦 Target Environment: ${{ github.event.client_payload.environment }}"
          echo "👤 Triggered By Actor: ${{ github.actor }}"
          echo "📄 Full Payload Data:  ${{ toJson(github.event.client_payload) }}"
          echo "=========================================="

git add, commit, push, raise PR and merge to Main branch.


Run command on local as below: (ignoring environment here)
gh api repos/Praban25/github-actions-practice/dispatches \
  -f event_type=deploy-request \

It will trigger external-trigger workflow as expected.

Notes: When would an external system trigger a pipeline?
	* External webhooks and repository_dispatch triggers are heavily used when CI/CD pipelines need to break out of GitHub's native git-event boundaries (pushes, PRs, tags) 
	and integrate with outside services:

	* ChatOps (Slack/Discord Bots): When a developer types /deploy staging inside a Slack channel, a backend bot listens to the command and fires a repository_dispatch API 
	call to GitHub to start the deployment pipeline.

	* Third-Party CI/CD & Security Scanners: When an external vulnerability scanner (like Snyk, Datadog, or SonarQube) finishes an independent audit and wants to notify your 
	repository to run remediation tasks or build gates.

	* Upstream Project Releases: When a microservice in Repository A updates and needs to programmatically trigger an integration test suite or deployment rollout in Repository 
	B.

	* CMS or Headless Webhooks: When content editors publish a blog post or update a product page on a headless CMS (like Strapi or Contentful), which triggers a webhook to 
	rebuild and redeploy a static site (like Next.js on Vercel or GitHub Pages).
	
	
------------------------------------------------------------------------------------------------------------------------
