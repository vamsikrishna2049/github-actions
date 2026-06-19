**GitHub Actions CI/CD Training Manual**
========================================

**SECTION 1: PROJECT DEFINITION**
---------------------------------

### **Primary Goal**

Create a **self-contained, offline-accessible training manual** that teaches your team to:

*   ✅ Design CI/CD workflows for ANY domain (current or future)

*   ✅ Debug failed pipelines systematically (methodology, not recipes)

*   ✅ Secure pipelines without blocking productivity

*   ✅ Transfer knowledge across DevSecOps, FinOps, DataOps, AIOps, MLOps, Platform Engineering

*   ✅ Adapt when new tools, platforms, or domains appear


### **Core Vision**

**Not:** "Here's a GitHub Actions recipe you can copy" **But:** "Here's how to think about CI/CD so you can design ANY pipeline"

### **Team Context**

This documentation is for **teams learning together**, not individuals.

Target audience:

*   Backend engineers (no CI/CD experience)

*   DevOps engineers (some GitHub Actions experience)

*   Platform engineers (want to build shared templates)

*   Security engineers (integrating into pipelines)

*   Data engineers (automating data workflows)

*   ML engineers (automating model workflows)


Expected outcome: Team has shared mental model of CI/CD, can design new workflows independently.

**SECTION 2: ACCURACY & SOURCE HANDLING**
-----------------------------------------

### **Core Principle: Verified, Not Hallucinated**

**Every technical claim must be:**

*   ✅ Verified against official GitHub documentation

*   ✅ Tested or confirmed to work in practice

*   ✅ Sourced from authoritative sources (not blogs or speculation)

*   ✅ Explicitly flagged if behavior varies by plan/configuration/version

*   ❌ Never assumed, invented, or guessed

*   ❌ Never presented as universal when conditional

*   ❌ Never rely on links alone for explanation


### **Official Source Hierarchy (In Priority Order)**

**Tier 1: GitHub Official**

*   https://docs.github.com/en/actions (official GitHub Actions documentation)

*   https://github.com/features/actions (product feature pages)

*   https://github.com/actions (official GitHub actions repository)

*   GitHub changelog and release notes


**Tier 2: Security & Standards**

*   https://owasp.org (Open Web Application Security Project)

*   https://openssf.org (Open Source Security Foundation)

*   https://slsa.dev (SLSA framework specification)

*   https://cncf.io (Cloud Native Computing Foundation)


**Tier 3: Official Tool Documentation**

*   https://github.com/github/codeql (CodeQL)

*   https://aquasecurity.github.io/trivy (Trivy)

*   https://sigstore.dev (Cosign/Sigstore)

*   https://semgrep.dev (Semgrep)

*   https://falcosecurity.io (Falco)

*   https://helm.sh (Helm)

*   https://kubernetes.io (Kubernetes)

*   Official vendor documentation (AWS, GCP, Azure)


**Tier 4: Community & Secondary**

*   GitHub Discussions and Issues (context only, not authority)

*   Established engineering blogs (only if they cite Tier 1-3)

*   Published case studies with verifiable authors


**❌ NOT Acceptable as Primary Source:**

*   AI-generated content without verification

*   Random blog posts

*   StackOverflow answers

*   Unverified forum discussions

*   Documentation older than 1 year (without verification)


### **Source Verification Process**

**For Every Technical Claim:**

Step 1: Identify the claim

  Example: "GitHub Actions jobs have a 6-hour timeout"

Step 2: Find authoritative source

  Search: docs.github.com/en/actions for "job timeout"

  Link: [Keep link for offline verification later]

Step 3: Verify it's current (not outdated)

  Check: Latest GitHub changelog

  Confirm: Is this still true in current year?

Step 4: Identify exceptions/caveats

  Ask: Does this apply to all users?

  Exceptions: Free tier? Pro tier? Enterprise? Self-hosted?

Step 5: Include in document with context

  State claim clearly

  Provide official source

  Include any caveats

  Add verification link (for offline reading later)

### **Conditional Behavior Template**

**Whenever behavior varies by plan, configuration, or version, use this format:**

⚠️ Plan/Configuration Dependent:

This behavior may differ based on:

- GitHub plan (Free, Pro, Team, Enterprise)

- Repository visibility (public, private)

- Runner type (GitHub-hosted, self-hosted)

- Organization settings (might vary)

- Current GitHub Actions version

VERIFY CURRENT BEHAVIOR:

- Official docs: https://docs.github.com/en/actions/...

- Release notes: https://github.blog/changelog/

- Your GitHub settings: [how to check locally]

### **Code Example Verification Standards**

**Every code example must:**

*   ✅ Be valid YAML (parseable by GitHub Actions)

*   ✅ Use real, current actions (from github.com/actions or official repos)

*   ✅ Include explanatory comments

*   ✅ Show both WRONG (❌) and RIGHT (✅) patterns

*   ✅ Pin actions to specific commit SHA (not @latest or @v4)

*   ✅ Work on free GitHub tier (unless noted)

*   ✅ Include expected output


**Action Version Rules:**

❌ WRONG:  uses: actions/setup-node@latest

❌ WRONG:  uses: actions/setup-node@v4

✅ RIGHT:  uses: actions/setup-node@PINNED_COMMIT_SHA

           # Pinned to specific commit (immutable)

           # Get actual SHA from: https://github.com/actions/setup-node/releases

**Note:** Version tags like @v4 may be shown for learning readability in discussions. Production implementations must pin to specific commit SHAs.

### **Tool Recommendation Standards**

**Do not include fixed tool versions, performance numbers, accuracy percentages, or false-positive rates** unless they are verified from official documentation or measured in the lab environment.

For each tool, use this format:

**Tool:** [Name]

**Purpose:** What problem this tool solves.

**Official source:** Link to official documentation or repository.

**Current version:** Do not guess. Write: "Verify latest release before publishing."

**Maintenance status:** Active, deprecated, archived, or unknown. Verify from the official repository.

**Strengths:** Only include documented or directly tested strengths.

**Limitations:** Include honest limitations. Avoid numeric claims unless sourced.

**When to use:** Practical use cases.

**When not to use:** Cases where the tool is not appropriate.

**Verification required before publishing:**

*   Latest release

*   Supported features

*   Known limitations

*   Breaking changes

*   License or usage restrictions


### **Example Tool Documentation**

**Tool: Trivy**

**Purpose:** Scans container images, filesystems, and artifacts for vulnerabilities and misconfigurations.

**Official source:** https://github.com/aquasecurity/trivy

**Current version:** Check GitHub releases page for latest (do not hardcode).

**Maintenance status:** Actively maintained (verify from GitHub repository before publishing).

**Strengths:**

*   Comprehensive vulnerability database

*   Supports multiple artifact types (container images, filesystems, Helm charts, etc.)

*   Free and open-source

*   GitHub Actions integration available


**Limitations:**

*   Scanning time varies with artifact size and complexity

*   Cannot scan at runtime (requires artifact input)

*   Requires network access to vulnerability databases (or offline database)

*   Policy customization requires configuration


**When to use:** Container image security scanning in GitHub Actions pipelines.

**When not to use:** Real-time runtime security monitoring (use Falco instead).

**Official documentation:** https://aquasecurity.github.io/trivy/

**Verify before publishing:**

*   Current Trivy release version

*   Supported GitHub Actions version compatibility

*   Any breaking changes in latest release

*   Supported output formats (SARIF, JSON, etc.)


**SECTION 3: OFFLINE-FIRST DESIGN**
-----------------------------------

### **Core Requirement: Works Without Internet**

**Every chapter must include:**

1.  ✅ Plain-language explanation (no link dependency)

2.  ✅ Concept definition (what is this thing?)

3.  ✅ Real production use case

4.  ✅ Working code example

5.  ✅ Why this matters

6.  ✅ Common mistakes

7.  ✅ Debugging steps (step by step)

8.  ✅ Expected output (what success looks like)

9.  ✅ Offline summary (1-page recap)

10.  ✅ Official links (for later verification)


### **Offline Accessibility Rules**

**❌ DON'T:**

*   "See https://... for the full explanation" (link is the only explanation)

*   "Run this command (see official docs for parameters)"

*   "Download this tool from GitHub" (without explaining what it does locally)

*   "This feature is explained at..." (without explaining it here first)


**✅ DO:**

*   Explain the concept fully here

*   Show the working example here

*   Provide official links for verification (in appendix)

*   Say: "For latest updates, see [official link] when you have internet"


### **Offline Lab Requirements**

Advanced labs must be simulation-friendly where real cloud infrastructure is not available.

If a lab would require paid cloud resources, production credentials, or enterprise infrastructure, provide:

- A local simulation option

- A design-only version

- Mock inputs and expected outputs

- Clear note that real execution requires additional setup

**Every lab must:**

*   ✅ Have all necessary files listed (not download links)

*   ✅ Include complete YAML (copy-paste ready)

*   ✅ Show expected output (so you know it worked)

*   ✅ Explain each part (so you understand it)

*   ✅ Work on free GitHub tier (not require payment/setup)

*   ✅ Include debugging section (if it fails, try this)

*   ✅ Have success criteria (you'll know when it works)


### **Offline Summary Template (End of Each Chapter)**

## Offline Summary [Chapter Name]

📖 **What You Learned:**

- Concept 1

- Concept 2

- Concept 3

💡 **Remember:**

- Key principle 1

- Key principle 2

- Key principle 3

⚠️ **Common Mistakes:**

- Mistake 1 and how to avoid it

- Mistake 2 and how to avoid it

🔧 **If Something Breaks:**

- First check: [what to verify]

- Debugging step 1: [exact command]

- Debugging step 2: [what output means]

✅ **You're Ready When:**

- You can [specific capability]

- You can [specific capability]

📚 **Official Sources to Verify Later:**

- [Link to GitHub docs]

- [Link to tool docs]

**SECTION 4: UNIVERSAL CI/CD DESIGN FRAMEWORK**
-----------------------------------------------

### **The 14-Step Pipeline Design Model**

**Teach this framework as the core mental model.** Every workflow design follows this:

Step 1: REQUIREMENT

  ↓ "What business/engineering problem are we solving?"

Step 2: TRIGGER (Event)

  ↓ "What should start this workflow?"

Step 3: INPUTS

  ↓ "What does the workflow need to run?"

Step 4: EXECUTION ENVIRONMENT (Runner)

  ↓ "Which machine/container runs this?"

Step 5: JOBS & STAGES

  ↓ "What are the major phases?"

Step 6: STEPS

  ↓ "What commands run in each job?"

Step 7: MINIMUM PERMISSIONS

  ↓ "What's the least access needed?"

Step 8: STATE PASSING

  ↓ "What moves between jobs?"

Step 9: SECURITY BOUNDARY

  ↓ "What secrets/tokens are used?"

Step 10: QUALITY GATES

  ↓ "What conditions must pass?"

Step 11: OBSERVABILITY

  ↓ "How do we know what happened?"

Step 12: FAILURE RECOVERY

  ↓ "What should engineers check first?"

Step 13: REUSABILITY

  ↓ "Can this become reusable?"

Step 14: DOMAIN ADAPTATION

  ↓ "How does this work in other domains?"

### **Step-by-Step Explanation**

#### **Step 1: REQUIREMENT (Business Problem)**

### Step 1: Identify the Requirement

Ask: "What problem are we solving?"

Examples:

- "We need to catch code vulnerabilities before merging"

- "We need to train and validate ML models on schedule"

- "We need to ensure Terraform changes are cost-safe"

- "We need to sync data and validate quality daily"

NOT: "We need a GitHub Actions workflow"

BUT: "We need [specific business outcome]"

Why this matters:

- Wrong requirement = wrong solution

- Right requirement = you know if solution works

#### **Step 2: TRIGGER (What Event Starts This?)**

### Step 2: Choose the Trigger

Ask: "When should this workflow run?"

GitHub Events:

- push [branch]: When code is pushed

- pull_request [branches]: When PR created/updated

- pull_request_target: Pull request from fork (careful!)

- release [types]: When release published

- schedule [cron]: Run on a schedule (e.g., daily)

- workflow_dispatch [inputs]: Manual trigger (team clicks button)

- repository_dispatch: Webhook/external trigger

Decision Tree:

  "Developer merges code?" → push

  "Need to gate a PR?" → pull_request

  "Need daily/weekly run?" → schedule

  "Need manual trigger?" → workflow_dispatch

  "Need external trigger?" → repository_dispatch

Real examples:

- DevSecOps: push (run scans on merge)

- FinOps: schedule (check costs daily)

- DataOps: repository_dispatch (triggered by data ingestion)

- AIOps: workflow_dispatch (manual incident runbook)

- MLOps: schedule (retrain models weekly)

#### **Step 3: INPUTS (What Does It Need?)**

### Step 3: Define Inputs

Ask: "What does the workflow need to run?"

Categories:

1. Code/Artifacts: Checkout repo, download artifacts

2. Configuration: Settings, parameters, flags

3. Secrets: API keys, credentials, tokens

4. Cloud Credentials: AWS keys, GCP credentials

5. Metadata: Git ref, commit SHA, commit message

6. External Data: Files, databases, APIs

Examples:

- DevSecOps: Code (git), SAST config, GitHub token

- FinOps: Terraform files, cloud credentials, cost limits

- DataOps: Data source, schema definition, validation rules

- AIOps: Alert data, runbook scripts, escalation config

- MLOps: Training data, model config, validation thresholds

Decision:

  "Does this come from GitHub repo?" → Checkout

  "Do we need secrets?" → Use GitHub Secrets + OIDC

  "Do we need files from previous job?" → Use artifacts

  "Do we need configuration?" → Use variables + inputs

#### **Step 4: EXECUTION ENVIRONMENT (Runner)**

### **Runner Specification Rule**

**Do not hardcode GitHub-hosted runner CPU, memory, disk, or pricing values** unless they are verified from current official GitHub documentation.

GitHub's runner specifications change by plan, region, and may be updated without notice. Instead, teach runner selection using decision logic and decision trees.

### **Runner Selection Decision Framework**

**Use GitHub-hosted Linux runners:**

*   Simple CI/CD jobs (tests, linting, basic builds)

*   No private network access required

*   Standard tools sufficient

*   Most cost-effective for standard workloads


**Use Windows or macOS runners:**

*   Only when workload requires that operating system

*   Example: Building iOS apps (requires macOS)

*   Example: Testing Windows-specific code (requires Windows)


**Use self-hosted runners:**

*   Private network access needed

*   Custom software required

*   Specialized compliance boundaries (isolated environment)

*   Specialized hardware needed (GPU, high memory, custom CPU)

*   Cost optimization for heavy, frequent workloads


**Use larger runners:**

*   Only when workload requires more CPU, memory, disk, GPU, or advanced networking

*   Clearly mark plan dependencies (Team, Enterprise, etc.)

*   Verify cost implications before use

*   Not available on Free plan (verify current plan availability)


**Use lightweight/single-CPU runners:**

*   Only for short, simple automation tasks

*   Not recommended for heavy builds or comprehensive scans

*   May have job timeout limitations (verify from docs)


### **How to Get Current Runner Specs**

**Before publishing any documentation:**

1.  Check: https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners

2.  Note current runner images and specifications

3.  Note any plan-based differences

4.  Mark anything plan-dependent with ⚠️ flag

5.  Include link to official docs for verification


### **Runner Section Template for Chapters**

Every runner-related section must include:

*   What runner type (GitHub-hosted vs. self-hosted, OS)

*   Why to choose it (what problem it solves)

*   Plan or cost caveats (Free vs. Pro vs. Enterprise)

*   Security considerations (network isolation, execution context)

*   Failure modes (what can go wrong)

*   Official GitHub documentation link for current specs


Example:

⚠️ **Runner specifications vary by GitHub plan and may change.**

For current specifications, see:

https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners

Typical use cases:

- Linux (ubuntu-latest): Standard CI/CD, testing, building

- Windows: Windows-specific builds or tests

- macOS: iOS, macOS, Xcode-dependent builds

- Self-hosted: Private network access, custom software, compliance isolation

Always verify current plan availability and specifications before choosing a runner.

#### **Step 5: JOBS & STAGES (Major Phases)**

### Step 5: Define Jobs & Stages

Ask: "What are the major phases of work?"

Common Stages:

1. Prepare: Checkout code, setup environment

2. Validate: Tests, linting, scans

3. Build: Compile, create artifact

4. Test: Run integration tests

5. Scan: Security scanning

6. Artifact: Package, sign, store

7. Deploy: Push to environment

8. Verify: Health checks, smoke tests

9. Notify: Send notifications

10. Cleanup: Remove temp files, rollback if needed

Jobs vs. Steps:

- Job: Runs on specific runner (parallel with other jobs)

- Step: Runs in order within a job

Example workflow:

```yaml

jobs:

  # Job 1: Runs first (can be skipped if previous fails)

  validate:

    runs-on: ubuntu-latest

    steps:

      - run: npm test

      - run: npm lint

  # Job 2: Waits for Job 1 to complete

  build:

    needs: validate  # Depends on validate

    runs-on: ubuntu-latest

    steps:

      - run: npm run build

```
Domain Examples:

*   DevSecOps: Validate → Scan → Build → Deploy

*   FinOps: Validate (cost) → Plan → Estimate → Approve → Apply

*   DataOps: Ingest → Validate → Transform → Test → Load

*   AIOps: Alert → Correlate → Execute → Verify → Notify

*   MLOps: Prepare → Train → Validate → Deploy → Monitor


#### Step 6: STEPS (Exact Commands)


### Step 6: Write Individual Steps

Ask: "What exact commands run in each job?"

Two Types of Steps:

1. Actions: Pre-built (from marketplace)

2. Commands: shell, bash, python, etc.

Format:

```yaml

steps:

  # Type 1: Use an action

  - uses: actions/checkout@PINNED_COMMIT_SHA

    with:

      fetch-depth: 0

  # Type 2: Run a command

  - run: npm test

  # Type 2b: Multi-line command

  - run: |

      npm test

      npm run lint

      npm run build

  # Conditional step

  - if: failure()

    run: echo "Tests failed"

  # Named step (shows up in logs)

  - name: Deploy to production

    run: kubectl apply -f manifests/

```
Each Step Includes:

*   What it does (name)

*   How it does it (uses or run)

*   Why it matters (in comments)

*   What can go wrong (error handling)


#### Step 7: MINIMUM PERMISSIONS


### Step 7: Set Minimal Permissions

Ask: "What's the least access this needs?"

## Permissions Default Behavior

**Important:** Understand how GitHub token permissions actually work.

When you specify ANY permission in workflow syntax:

- Specified permissions are granted

- Unspecified permissions are set to `none` (denied)

- This is safer than a broad default

### Starting Point (Most Safe)

```yaml

permissions:

  contents: read  # Only what's needed

```
Then add ONLY the specific permissions required by the job:

```yaml
jobs:

  security-scan:

    permissions:

      contents: read       # Read repo code

      security-events: write  # Write security findings

    steps: ...

  build:

    permissions:

      contents: read      # Read repo

      packages: write     # Push to registry

    steps: ...

```
### **Common Permission Patterns**

**For reading repository:**

```yaml
permissions:

  contents: read

```
**For commenting on PRs:**

```yaml
permissions:

  contents: read

  pull-requests: write

```
**For pushing container images:**

```yaml
permissions:

  contents: read

  packages: write

```
**For OIDC cloud authentication:**

```yaml
permissions:

  contents: read

  id-token: write  # For OIDC token

```
**For writing security findings:**

```yaml
permissions:

  contents: read

  security-events: write

```
### **Decision Rule**

For each permission, ask:

*   "Does this job need to modify X?" → Use write

*   "Does this job only read X?" → Use read

*   "Does this job not touch X?" → Omit entirely (set to none)


### **Verification Required**

Before publishing, verify:

*   Official GitHub permissions documentation: https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions#permissions

*   Specific permission names (exact spelling matters)

*   Which permissions are available on which GitHub plan

*   Any deprecations or changes in permission names


#### Step 8: STATE PASSING (Between Jobs)


### Step 8: Pass State Between Jobs

Ask: "What information moves from one job to the next?"

Options:

1. Outputs: Simple values (strings, JSON)

2. Artifacts: Files (images, reports, logs)

3. Cache: Reusable files (dependencies, build cache)

4. Secrets: Sensitive values

Outputs (Small Values):

```yaml

jobs:

  job1:

    outputs:

      image: ${{ steps.build.outputs.image }}

    steps:

      - id: build

        run: echo "image=myapp:latest" >> $GITHUB_OUTPUT

  job2:

    needs: job1

    steps:

      - run: echo ${{ needs.job1.outputs.image }}

```
Artifacts (Files):

```yaml
jobs:

  job1:

    steps:

      - run: npm run build

      - uses: actions/upload-artifact@PINNED_COMMIT_SHA

        with:

          name: build-files

          path: dist/

  job2:

    needs: job1

    steps:

      - uses: actions/download-artifact@PINNED_COMMIT_SHA

        with:

          name: build-files

```
Real Decisions: "Is it a single value?" → Output "Is it a file or directory?" → Artifact "Will next job reuse it?" → Cache "Is it sensitive?" → Secret (never pass between jobs)

#### Step 9: SECURITY BOUNDARY (Secrets & Tokens)


### Step 9: Define Security Boundary

Ask: "What secrets/tokens does this need?"

Three Levels:

1. GITHUB_TOKEN (automatic, has limitations)

2. Custom Secrets (stored in GitHub Secrets)

3. OIDC (temporary cloud credentials)

GITHUB_TOKEN:

```yaml

permissions:

  contents: read

jobs:

  build:

    steps:

      - run: |

          curl -H "Authorization: token ${{ secrets.GITHUB_TOKEN }}" \

            https://api.github.com/repos/${{ github.repository }}

```
Custom Secrets:

```yaml
jobs:

  deploy:

    steps:

      - run: deploy.sh

        env:

          API_KEY: ${{ secrets.API_KEY }}

          # GitHub masks the actual value in logs

```
### **OIDC (Modern Approach - Recommended)**

OIDC is the recommended approach for cloud authentication because it avoids storing long-lived cloud credentials in GitHub Secrets.

**Basic structure:**

```yaml
permissions:

  id-token: write

  contents: read

jobs:

  deploy:

    runs-on: ubuntu-latest

    steps:

      - uses: actions/checkout@PINNED_COMMIT_SHA

      - name: Authenticate to cloud provider using OIDC

        run: |

          echo "Do not use GITHUB_TOKEN as cloud credentials."

          echo "Use the official cloud-provider login action."

          echo "The cloud-provider action exchanges the GitHub OIDC token for temporary cloud credentials."

```
**Cloud-provider examples:**

AWS:

```yaml
- uses: aws-actions/configure-aws-credentials@PINNED_COMMIT_SHA

  with:

    role-to-assume: arn:aws:iam::ACCOUNT_ID:role/ROLE_NAME

    aws-region: us-east-1

```
GCP:

```yaml
- uses: google-github-actions/auth@PINNED_COMMIT_SHA

  with:

    workload_identity_provider: WORKLOAD_IDENTITY_PROVIDER

    service_account: SERVICE_ACCOUNT_EMAIL

```
Azure:

```yaml
- uses: azure/login@PINNED_COMMIT_SHA

  with:

    client-id: AZURE_CLIENT_ID

    tenant-id: AZURE_TENANT_ID

    subscription-id: AZURE_SUBSCRIPTION_ID

```
**Important:** Replace PINNED_COMMIT_SHA with the actual commit SHA from the official action repository before production use.

Get commit SHA from:

*   AWS: https://github.com/aws-actions/configure-aws-credentials/releases

*   GCP: https://github.com/google-github-actions/auth/releases

*   Azure: https://github.com/azure/login/releases


### **OIDC Token Exchange (What Actually Happens)**

**Important:** OIDC does NOT mean using GITHUB_TOKEN as cloud credentials.

Instead:

1.  Workflow requests id-token: write permission

2.  GitHub Actions generates an OIDC token for the workflow run

3.  Cloud provider's login action exchanges that OIDC token for temporary cloud credentials

4.  Workflow uses temporary credentials (not GITHUB_TOKEN) to access cloud resources

5.  Temporary credentials expire when job ends


**Why this is better than static tokens:**

*   Credentials are temporary (expire when job ends)

*   No long-lived secrets stored in GitHub

*   Each workflow run gets unique credentials

*   Cloud audit logs show GitHub as identity provider

*   Can be revoked at cloud provider level (don't need to rotate secret)


**Verification required:**

For each cloud provider, verify:

*   Official OIDC setup guide: https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-cloud-providers

*   Cloud-specific login action: (AWS, GCP, Azure each have official actions)

*   Temporary credential lifetime defaults

*   Required IAM role configuration

*   Any region or endpoint restrictions


**Official References:**

*   GitHub OIDC general guide: https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect

*   AWS OIDC guide: https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services

*   GCP OIDC guide: https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-google-cloud-platform

*   Azure OIDC guide: https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure


### **Decision**

"Need GitHub repo access?" → GITHUB_TOKEN "Need external API?" → Custom secret (with OIDC if possible) "Need cloud provider?" → OIDC (instead of static keys) "Need to rotate regularly?" → OIDC (short-lived)

Real Examples:

*   DevSecOps: GITHUB_TOKEN + cloud credentials (OIDC)

*   FinOps: Cloud credentials (OIDC for cost checking)

*   DataOps: Database credentials (custom secret)

*   AIOps: PagerDuty/Slack webhooks (custom secret)

*   MLOps: Model registry credentials (OIDC)


#### Step 10: QUALITY GATES (What Must Pass)


### Step 10: Define Quality Gates

Ask: "What conditions must pass before continuing?"

Gate Types:

1. Status checks: Tests, scans must pass

2. Approval gates: Human review required

3. Policy gates: Rules that must be met

4. Health checks: System must be healthy

Status Check Gate:

```yaml

# Branch protection rule: Require status checks

# Blocks merge unless all these pass:

jobs:

  test:

    name: Tests

    steps: ...

  sast:

    name: SAST Scan

    steps: ...

  # If either fails, merge is blocked

```
Approval Gate:

```yaml
jobs:

  deploy:

    environment: production  # Requires approval before running

    steps:

      - run: kubectl apply -f deploy.yaml

```
Policy Gate:

```yaml
jobs:

  policy-check:

    steps:

      - run: |

          # Check if Terraform changes cost < $1000

          if [ $COST_ESTIMATE -gt 1000 ]; then

            echo "Cost estimate exceeds limit"

            exit 1

          fi

```
Decision: "Merge must wait for tests?" → Status check "Someone must approve before deploy?" → Environment approval "Cost must be below threshold?" → Policy gate "System must respond to health check?" → Health check

#### Step 11: OBSERVABILITY (How Do We Know It Worked?)


### Step 11: Plan Observability

Ask: "How will the team know what happened?"

Observability Types:

1. Logs: What happened step-by-step

2. Annotations: Important messages in UI

3. Artifacts: Reports, test results, logs

4. Notifications: Slack, email, PagerDuty

5. Status: Green check or red X in GitHub UI

Logs:

```yaml

steps:

  - name: Deploy to production

    run: |

      echo "Starting deployment..."

      kubectl apply -f manifest.yaml

      echo "Deployment complete"

      # All output visible in GitHub UI

```
Annotations (Highlighted):

```yaml
steps:

  - name: Report results

    if: always()

    run: |

      echo "::notice::Deployment succeeded"

      echo "::warning::Some warnings found"

      echo "::error::Critical issue detected"

```
Artifacts (Reports):

```yaml
jobs:

  test:

    steps:

      - run: npm test > test-results.json

      - uses: actions/upload-artifact@PINNED_COMMIT_SHA

        if: always()  # Upload even if failed

        with:

          name: test-results

          path: test-results.json

```
Notifications:

```yaml
jobs:

  notify:

    steps:

      - name: Notify Slack

        run: |

          curl -X POST $SLACK_WEBHOOK \

            -d '{"text": "Deployment completed"}'

```
Decision: "Step-by-step details?" → Logs "Important highlights?" → Annotations "Report data?" → Artifacts "Team needs to know?" → Notifications

#### Step 12: FAILURE RECOVERY (Debugging)


### Step 12: Plan For Failure

Ask: "When this fails, what should engineers check?"

Failure Categories:

1. Permissions: Missing GitHub token, cloud credentials

2. Environment: Missing software, files, configuration

3. Code: Logic error, syntax error, unhandled exception

4. External: API down, network timeout, cloud service issue

5. Resources: Out of disk space, memory, CPU

Debugging Checklist:

```yaml

jobs:

  deploy:

    steps:

      # Step 1: Show context (for debugging)

      - name: Debug info

        run: |

          echo "Git SHA: ${{ github.sha }}"

          echo "Branch: ${{ github.ref }}"

          echo "Actor: ${{ github.actor }}"

      # Step 2: Check if previous steps worked

      - name: Deploy

        run: ./deploy.sh

      # Step 3: If it fails, collect evidence

      - if: failure()

        run: |

          echo "Deployment failed, collecting logs..."

          kubectl logs -n production deployment/myapp

          kubectl describe pod -n production

      # Step 4: Upload logs for investigation

      - if: failure()

        uses: actions/upload-artifact@PINNED_COMMIT_SHA

        with:

          name: failure-logs

          path: logs/

```
Decision When It Fails: "Is GitHub Actions running?" → Check "Actions" tab "Did it fail on a specific step?" → Read that step's logs "Are permissions the issue?" → Check GitHub settings "Is it an environment issue?" → Check runner logs "Is it my code?" → Run locally to reproduce

#### Step 13: REUSABILITY (Can This Be Shared?)


### Step 13: Plan For Reuse

Ask: "Should this become reusable?"

When to Make Reusable:

- Same workflow in multiple repos

- Multiple teams need this pipeline

- Encapsulates a common pattern

Reuse Options:

1. Reusable Workflow: Entire workflow for multiple repos

2. Composite Action: Combine steps into single action

3. Template: Copy-paste starter (simplest)

4. Script: Shared script in repo

Reusable Workflow:

```yaml

# .github/workflows/test.yml (in shared repo)

name: Test Workflow

on:

  workflow_call:

    inputs:

      node-version:

        type: string

        default: '18'

jobs:

  test:

    runs-on: ubuntu-latest

    steps:

      - uses: actions/setup-node@PINNED_COMMIT_SHA

        with:

          node-version: ${{ inputs.node-version }}

      - run: npm test

```
```yaml
# Any other repo calls it

on: pull_request

jobs:

  test:

    uses: shared-repo/.github/workflows/test.yml@main

    with:

      node-version: '20'

```
Decision: "Multiple teams need this?" → Reusable workflow "Specific pattern others use?" → Composite action "Starts with template?" → Template

#### Step 14: DOMAIN ADAPTATION (Works in Other Domains?)


### Step 14: Think Across Domains

Ask: "How would this pattern work in another domain?"

The Same 13 Steps Work For:

- DevSecOps: Code security

- FinOps: Cloud cost management

- DataOps: Data pipeline automation

- AIOps: Incident response automation

- MLOps: Model training automation

- Platform Engineering: Internal developer platform

Example: "Run Scans on Push" Pattern

DevSecOps:

  Trigger: push

  Job: Run SAST (CodeQL, Semgrep)

  Gate: Block merge if critical found

  Artifact: Security report

FinOps:

  Trigger: push (IaC change)

  Job: Estimate cost change (Terraform plan)

  Gate: Block if cost > threshold

  Artifact: Cost report

DataOps:

  Trigger: push (data schema change)

  Job: Validate schema compatibility

  Gate: Block if backward-incompatible

  Artifact: Schema validation report

AIOps:

  Trigger: schedule (hourly)

  Job: Check system health

  Gate: Page on-call if degraded

  Artifact: Health report

MLOps:

  Trigger: push (model change)

  Job: Run model validation

  Gate: Block if accuracy drops

  Artifact: Validation report

Platform Engineering:

  Trigger: push (template change)

  Job: Test template syntax

  Gate: Block if template breaks

  Artifact: Template test report

Universal Principle:

  **Automation can validate, test, and gate changes in ANY domain**

**SECTION 5: DOMAIN TRANSFER REQUIREMENT**
------------------------------------------

### **Core Principle: Every Pattern Must Show 5+ Domains**

For every major GitHub Actions concept or pattern, teach how it applies across domains.

**Format for Every Section:**

## [Pattern Name]

### The Universal Pattern

[Explanation of what this pattern is, why it matters]

### DevSecOps Implementation

[Concrete example: code scanning, container security, etc.]

### FinOps Implementation

[How it applies to cloud cost/infrastructure: cost gates, budget limits]

### DataOps Implementation

[How it applies to data: schema validation, quality gates, lineage]

### AIOps Implementation

[How it applies to incident automation: alert gates, runbook execution]

### MLOps Implementation

[How it applies to model workflows: accuracy gates, drift detection]

### Platform Engineering Implementation

[How it applies to internal tools: template validation, golden paths]

### Universal Principle

[The core idea that makes this work across ALL domains]

### Decision Framework

[When to use this pattern vs. alternatives]

### **Domain Descriptions**

**FinOps:** Cloud cost management, infrastructure automation, cost estimation, budget controls **DataOps:** Data pipeline automation, schema validation, data quality, lineage tracking **AIOps:** Incident response automation, alert aggregation, runbook execution, escalation **MLOps:** Model training, validation, deployment, drift detection, retraining triggers **Platform Engineering:** Internal developer platform, templates, golden paths, standards enforcement

**SECTION 6: CONTENT STRUCTURE & ORGANIZATION**
-----------------------------------------------

### **Documentation Format: 30 Chapters + Appendices**

#### **Part 1: Foundations (Chapters 1-5)**

*   Ch 1: Why CI/CD Matters

*   Ch 2: GitHub Actions Mental Model

*   Ch 3: YAML Basics for GitHub Actions

*   Ch 4: Workflow Triggers (All Event Types)

*   Ch 5: Running on Runners (Hosts, Setup, Self-Hosted)


#### **Part 2: Core Concepts (Chapters 6-11)**

*   Ch 6: Jobs, Steps, and Execution

*   Ch 7: Actions vs. Shell Commands

*   Ch 8: Variables, Secrets, and Contexts

*   Ch 9: Permissions and Security Model

*   Ch 10: Artifacts, Cache, and Outputs

*   Ch 11: Matrix Builds and Parallelization


#### **Part 3: Advanced Features (Chapters 12-15)**

*   Ch 12: Environments and Approval Gates

*   Ch 13: Reusable Workflows

*   Ch 14: Composite Actions

*   Ch 15: Dynamic Workflows


#### **Part 4: Debugging & Methodology (Chapters 16-17)**

*   Ch 16: Debugging Methodology (Framework, Not Recipes)

*   Ch 17: Troubleshooting Playbook (Common Failures)


#### **Part 5: Domain Implementations (Chapters 18-23)**

*   Ch 18: DevSecOps Pipeline (Complete)

*   Ch 19: FinOps Patterns (Cost Management)

*   Ch 20: DataOps Patterns (Data Automation)

*   Ch 21: AIOps Patterns (Incident Automation)

*   Ch 22: MLOps Patterns (Model Automation)

*   Ch 23: Platform Engineering (Internal Tools)


#### **Part 6: Building & Delivery (Chapters 24-27)**

*   Ch 24: Framework for New Domains (How to Apply to Unknown Domain)

*   Ch 25: Hands-On Labs (22 Labs)

*   Ch 26: Security Checklist (For Every Workflow)

*   Ch 27: Production Readiness Checklist


#### **Part 7: Reference (Chapters 28-30)**

*   Ch 28: Glossary

*   Ch 29: Offline Quick Reference (1-page summaries per chapter)

*   Ch 30: Official Source Verification Appendix (Links for later)


**SECTION 7: CHAPTER REQUIREMENTS (Every Chapter Must Have)**
-------------------------------------------------------------

### **Required Elements in Every Chapter**

1.  **Learning Objectives**

    *   What will you understand after this chapter?

    *   3-5 specific skills or concepts

2.  **Plain-English Explanation**

    *   Explain concept as if teaching a colleague

    *   No jargon until defined

    *   Real-world analogy helps

3.  **GitHub Actions Concept**

    *   How does this concept exist in GitHub Actions?

    *   Show YAML if applicable

    *   Link to official docs

4.  **Production Use Case**

    *   Real scenario from production

    *   Why this matters

    *   What problems it solves

5.  **DevSecOps Example (Full)**

    *   Concrete, working example in DevSecOps

    *   Complete YAML (copy-paste ready)

    *   Explanation of each part

6.  **Cross-Domain Examples (Brief)**

    *   FinOps: How this applies to costs/infrastructure

    *   DataOps: How this applies to data

    *   AIOps: How this applies to incidents

    *   MLOps: How this applies to models

    *   Platform Eng: How this applies to platforms

7.  **Hands-On Lab**

    *   Short exercise to learn this concept

    *   Files to create, steps to follow

    *   Expected output

    *   Debugging if it fails

8.  **Common Mistakes**

    *   What engineers get wrong

    *   How to recognize the mistake

    *   How to fix it

9.  **Debugging Checklist**

    *   If something goes wrong, what to check first

    *   Step-by-step diagnostic questions

    *   How to read error messages

10.  **Security Checklist**

    *   What to verify before using in production

    *   Permissions, secrets, exposure risks

    *   How to audit

11.  **Official References**

    *   Links to official documentation

    *   For verification when you have internet

12.  **Offline Summary**

    *   1-page recap (can be printed)

    *   Key concepts

    *   Common mistakes

    *   Success criteria


**SECTION 8: HANDS-ON LABS SPECIFICATION**
------------------------------------------

### **Lab Design Requirements**

**22 Labs, Progressive Complexity**

#### **Labs 1-5: GitHub Actions Fundamentals**

**Lab 1: Your First Workflow (Hello CI)**

*   Objective: Understand workflow structure

*   Scenario: Create workflow that echoes "Hello World"

*   Files: .github/workflows/hello.yml

*   Steps: Create, commit, observe run

*   Expected: "Hello World" appears in logs

*   Offline: Complete explanation of workflow parts


**Lab 2: Multi-Job Workflow**

*   Objective: Understand job ordering

*   Scenario: Job A runs tests, Job B runs if A passes

*   Key concept: needs: job-a

*   Expected: Two jobs run in order


**Lab 3: Matrix Builds**

*   Objective: Parallel execution

*   Scenario: Test on Node 18, 20, 22

*   Key concept: strategy.matrix

*   Expected: 3 jobs run in parallel


**Lab 4: Artifacts & Caching**

*   Objective: Pass files between jobs

*   Scenario: Job A builds, Job B tests the build

*   Key concepts: upload-artifact, download-artifact

*   Expected: Build files transferred between jobs


**Lab 5: Reusable Workflow**

*   Objective: Share workflows

*   Scenario: Create reusable test workflow, call from another

*   Key concept: workflow_call

*   Expected: Reusable workflow triggered from caller


#### **Labs 6-10: Universal Patterns (DevSecOps Examples)**

**Lab 6: Validation Pipeline (SAST)**

*   Objective: Understand validation pattern

*   Scenario: Scan code, fail if critical issues found

*   Tools: CodeQL or Semgrep

*   Gate: Block merge if vulnerable code found

*   Cross-domain: "Explain how this pattern works in FinOps"


**Lab 7: Artifact Pipeline (Build & Scan)**

*   Objective: Build artifact, scan, store

*   Scenario: Build Docker image, scan with Trivy, push to registry

*   Expected: Image scanned before push

*   Cross-domain: "How would you apply this in DataOps?"


**Lab 8: Deployment Pipeline**

*   Objective: Deploy with approval gates

*   Scenario: Approval required before deploying to production

*   Mechanism: GitHub Environments

*   Expected: Workflow pauses for approval


**Lab 9: Observability Setup**

*   Objective: Understand monitoring within workflow

*   Scenario: Workflow outputs metrics, annotations, notifications

*   Mechanisms: Logs, annotations, Slack notifications

*   Expected: Team sees what happened


**Lab 10: Incident Response Automation**

*   Objective: Auto-remediate common issues

*   Scenario: When alert fires, collect logs and notify

*   Mechanisms: webhook, GitHub Script, notifications

*   Expected: Evidence collected automatically


#### **Labs 11-15: Domain Implementations**

**Lab 11: MLOps - Train & Validate**

*   Scenario: Train ML model, validate accuracy

*   Expected: Model training artifact created with metrics


**Lab 12: MLOps - Deployment Gate**

*   Scenario: Deploy model only if accuracy meets threshold

*   Expected: Deployment blocked if accuracy < 95%


**Lab 13: AIOps - Alert Aggregation**

*   Scenario: Multiple alerts → deduplicate → notify

*   Expected: Reduces alert noise


**Lab 14: DataOps - Data Validation**

*   Scenario: Ingest data, validate schema, load if valid

*   Expected: Bad data blocked from warehouse


**Lab 15: Platform Engineering - Template Validation**

*   Scenario: Validate IDP template syntax before publishing

*   Expected: Invalid templates blocked


#### **Labs 16-20: From-Scratch Design & Complex**

**Lab 16: Design New Domain Workflow**

*   Scenario: Given requirement in unfamiliar domain

*   Task: Apply 14-step framework

*   Expected: Complete workflow design


**Lab 17: Debug Failing Workflow**

*   Scenario: Workflow broken (intentionally)

*   Task: Diagnose using debugging methodology

*   Expected: Fix the issue, workflow passes


**Lab 18: Scale Workflow for Org**

*   Scenario: Make workflow reusable across teams

*   Task: Convert to reusable workflow or composite action

*   Expected: Other teams can use it


**Lab 19: Multi-Region Deployment**

*   Scenario: Deploy to multiple cloud regions

*   Task: Design parallel deployments with rollback

*   Expected: All regions deployed, verify health


**Lab 20: Design from Requirement (No Template)**

*   Scenario: New engineering requirement (unknown domain)

*   Task: Design complete workflow from scratch

*   Expected: Working workflow, passes all requirements


#### **Labs 21-22: Capstone Exercises**

**Lab 21: Team Workflow Review Workshop**

*   Objective: Review and critique existing workflows

*   Scenario: Each team member analyzes an existing GitHub Actions workflow

*   Files needed: Real workflow file (provided or from team repo)

*   Tasks:

    *   Identify trigger, jobs, steps, runners, permissions

    *   Analyze security (secrets, token use, action pinning)

    *   Identify artifacts, caching, state passing

    *   Spot inefficiencies or risks

    *   Propose improvements

*   Expected output: Formal review report with improvement plan

*   Success criteria:

    *   [ ] All workflow parts identified correctly

    *   [ ] Security risks documented

    *   [ ] Performance optimizations suggested

    *   [ ] At least 3 improvements proposed

    *   [ ] Improvement plan is actionable


**Lab 22: Future Domain Capstone Project**

*   Objective: Design workflow for completely new domain (not covered in manual)

*   Scenario: Engineering team receives requirement in unfamiliar domain

    *   Example: "Build CI/CD for IoT firmware deployment"

    *   Example: "Automate infrastructure drift detection"

    *   Example: "Build quality gates for hardware component testing"

*   Task: Apply 14-step universal framework to design complete workflow

    *   Requirement: Identify business problem

    *   Trigger: Choose event that starts workflow

    *   Inputs: Identify needed resources/credentials

    *   Environment: Choose runner type

    *   Jobs & Stages: Define major phases

    *   Steps: Write exact commands

    *   Permissions: Minimal necessary

    *   State Passing: What moves between jobs?

    *   Security Boundary: Secrets, tokens, OIDC

    *   Quality Gates: What must pass?

    *   Observability: How will team know it worked?

    *   Failure Recovery: Debugging plan

    *   Reusability: Should this be shared?

    *   Domain Adaptation: Apply to another domain

*   Deliverables:

    *   Architecture diagram (ASCII or description)

    *   Complete workflow YAML (copy-paste ready)

    *   Security checklist (completed)

    *   Debugging playbook (for common failures)

    *   Team runbook (how to use/maintain)

    *   Domain adaptation explanation (how pattern transfers to 2 other domains)

*   Expected output: Production-ready workflow design

*   Success criteria:

    *   [ ] All 14 steps documented

    *   [ ] YAML is valid and complete

    *   [ ] Security concerns addressed

    *   [ ] Observability included

    *   [ ] Failure modes planned

    *   [ ] Domain adaptation explained

    *   [ ] Team could maintain and extend this workflow

    *   [ ] Framework could transfer to new domains

*   Evaluation:

    *   Does it solve the stated requirement?

    *   Is it secure (minimal permissions, secret handling)?

    *   Is it observable (team knows what happened)?

    *   Is it maintainable (documented, debuggable)?

    *   Could this pattern be reused in other domains?


### **Lab Template (For Each Lab)**

## Lab [N]: [Title]

### Objective

What will you understand after this lab?

### Scenario

Real problem we're solving

### Prerequisites

- GitHub repo ready

- Tools installed (if any)

- Estimated time: X minutes

### Files to Create

- .github/workflows/[name].yml

- [any other files]

### Step-by-Step Instructions

1. Create the file

2. Copy YAML [provided]

3. Explain each part [detailed]

4. Commit and push

5. Observe the run

### Complete YAML (Copy-Paste Ready)

[Full, working YAML with PINNED_COMMIT_SHA]

### Explanation of Each Section

name: [why this name] on: [why this trigger] permissions: [why these permissions] jobs: [what each job does] steps: [what each step does]

### Expected Output

✅ Job completed successfully ✅ Logs show [specific message] ✅ Artifact created: [name]

### Common Errors

- Error 1: [how to recognize, how to fix]

- Error 2: [how to recognize, how to fix]

### Debugging If It Fails

1. Check: [first thing to verify]

2. Read: [what error message means]

3. Fix: [how to correct]

### Success Criteria

You're done when:

- [ ] Workflow runs without errors

- [ ] Expected output appears

- [ ] You can explain each part

### Extension Exercise

Try this challenge to go deeper:

- Modify X to do Y

- Add Z step

- Apply to another domain

### Cross-Domain Adaptation

How would you adapt this lab for:

- FinOps: [modification needed]

- DataOps: [modification needed]

- AIOps: [modification needed]

### Official Documentation

Links to verify when online:

- [GitHub Actions feature docs]

- [Tool documentation]

**SECTION 9: DEBUGGING & METHODOLOGY FRAMEWORK**
------------------------------------------------

### **Not Recipes, But Methodology**

**Teach how to debug ANY workflow, not just DevSecOps.**

### **Debugging Methodology (5 Steps)**

#### **Step 1: GATHER SYMPTOMS**

Ask: "What's not working?"

Bad answer: "The workflow failed"

Good answer: "The Docker build step timed out after 15 minutes with 'Killed'"

Questions to ask:

- Which job failed? (Name, number)

- Which step? (Exact step name)

- What error message? (Full error text)

- When did it start? (During which phase?)

- Does it always fail or sometimes? (Consistent or flaky?)

- What changed recently? (New code, new action version?)

#### **Step 2: FIND EVIDENCE**

Ask: "Where can I see what happened?"

Places to look:

1. GitHub Actions UI: Logs for each job/step

2. Step output: stdout, stderr

3. Artifacts: Reports, logs, traces

4. Status: Green checkmark vs. red X

5. Annotations: Warnings and errors highlighted

How to read logs:

- Logs appear in chronological order

- GitHub masks secrets (shows ***)

- Error usually near end, but context before

- Look for stack traces (start, middle, end)

- Google the error message

Example:

  Error: "ENOSPC: no space left on device"

  ↓ Interpretation: Disk full

  ↓ Action: Clear cache or artifacts

#### **Step 3: FORM HYPOTHESIS**

Ask: "Why did this fail?"

Common hypotheses:

- Permissions: Missing GitHub token, cloud credentials

- Environment: Missing tool, file, configuration

- Code: Logic error, syntax error

- Resource: Disk full, memory exceeded, CPU throttled

- External: API down, network timeout

- Timing: Race condition, timeout

Example hypotheses:

- "Docker build failed because base image is missing"

- "Deployment failed because permission denied on cloud"

- "Test failed because test data wasn't downloaded"

- "Workflow timed out because job takes 8 hours (limit is 6)"

Test hypothesis against evidence:

- "If permission denied, logs should say 'access denied'" → Check logs

- "If missing file, logs should say 'file not found'" → Check logs

- "If timeout, logs should show job ran until 6 hours" → Check timestamps

#### **Step 4: TEST HYPOTHESIS**

Ask: "How can I verify this hypothesis?"

Test methods:

1. Check logs: Does error message match hypothesis?

2. Run locally: Can I reproduce it outside GitHub?

3. Add debugging: Log variables, add echo statements

4. Check permissions: Have I set GitHub settings correctly?

5. Check configuration: Are environment variables set?

6. Check external: Is service/API up?

7. Try a simpler version: Does basic workflow work?

Example:

  Hypothesis: "Permission denied on cloud"

  Test:

    1. Check logs for "permission denied" → [Yes/No]

    2. Check GitHub OIDC setup → [Configured/Missing]

    3. Check cloud IAM role → [Can assume/Cannot assume]

    4. Try without deploy step → [Does it get further?]

#### **Step 5: FIX & VERIFY**

Ask: "How do I fix this?"

Fix categories:

1. Permission: Add GITHUB_TOKEN, configure OIDC, add secret

2. Environment: Install tool, download file, set variable

3. Code: Fix logic, fix syntax, handle error

4. Resource: Increase timeout, clear cache, use larger runner

5. External: Wait for service, retry logic, fallback

Example fixes:

- Permission denied → Add secret, set permissions: write

- File not found → Add checkout step, download artifact

- Timeout → Increase timeout-minutes, optimize code

- Disk full → Clear artifacts, smaller build

Verify:

- Run workflow again

- Does it pass now?

- If not, go back to Step 1 with new evidence

### **Real Debugging Scenarios (10 Complete Walkthroughs)**

**For each scenario, show:**

1.  Symptom (what the team sees)

2.  Logs (what the error message says)

3.  Hypothesis (what we think is wrong)

4.  Evidence (what we checked)

5.  Root cause (actual problem)

6.  Solution (how we fixed it)

7.  Prevention (how to avoid next time)


Example Scenario:

## Scenario: Docker Build Timeout

**Symptom:**

"Container build step failed after 15 minutes with 'Killed'"

**Logs:**

Step X: Build image... [progress shows layer 1 of 50] [... 15 minutes later ...] [process killed]

**Hypothesis:**

"Build is slow because base image is large"

**Evidence Gathering:**

- Check docker image size: `docker image ls` → 10GB

- Check job timeout: workflow config → 360 minutes (OK, not the limit)

- Check build progress: only got to layer 1 of 50 → very slow

- Check build logs: no specific error, just killed

**Root Cause:**

"Base image is 10GB, takes 15 minutes just to pull and extract"

**Solution:**

```yaml

# Option 1: Use smaller base image

FROM python:3.11-slim  # Instead of python:3.11

# Reduces from 1GB to 300MB

# Option 2: Use cache

- uses: docker/build-push-action@PINNED_COMMIT_SHA

  with:

    cache-from: type=gha  # Use GitHub cache

    cache-to: type=gha,mode=max

```
**Prevention:** "Use multi-stage builds, smaller base images, enable caching"

---

## SECTION 10: SECURITY STANDARDS

### For Every Workflow

**Security Checklist (Every Chapter):**

1. ✅ Minimal Permissions

   - Each job has only necessary permissions

   - No `contents: write` unless needed

   - No `*` permissions

2. ✅ Secret Management

   - Secrets not logged (GitHub masks them)

   - Secrets not passed as arguments (use env vars)

   - Old secrets rotated

   - OIDC preferred over static tokens

3. ✅ Action Pinning

   - Actions pinned to commit SHA (not @latest)

   - Third-party actions vetted

   - Actions from official repositories only

4. ✅ Input Validation

   - Inputs validated before use

   - No injection attacks possible

   - Untrusted input not passed to shell

5. ✅ Dependency Security

   - Dependencies scanned for vulnerabilities

   - Transitive dependencies checked

   - Lock files committed to version control

6. ✅ Container Security

   - Images scanned before use

   - Images signed if production

   - Base images from official sources

   - No secrets in image

7. ✅ Code Access

   - Workflow doesn't over-trust PR code

   - Fork PRs handled carefully

   - Third-party code reviewed

---

## SECTION 11: PRODUCTION READINESS CHECKLIST

### Before Deploying Any Workflow

**Technical Readiness:**

- [ ] Workflow passes on localhost simulation

- [ ] All steps documented in comments

- [ ] Error handling includes retry logic

- [ ] Timeout values are realistic

- [ ] Resource limits appropriate for task

- [ ] Logs are informative (debugging possible)

- [ ] Artifacts uploaded only when needed

**Security Readiness:**

- [ ] Permissions: minimal (read-only when possible)

- [ ] Secrets: not in code, GitHub Secrets used

- [ ] OIDC: used for cloud credentials (not static tokens)

- [ ] Actions: pinned to commit SHA

- [ ] Dependencies: scanned for vulnerabilities

- [ ] Images: scanned if container-based

- [ ] Code: reviewed by another engineer

**Operational Readiness:**

- [ ] Documentation: team knows how to use it

- [ ] On-call knows: how to debug if it fails

- [ ] Notifications: team knows results

- [ ] Runbook: steps to troubleshoot if broken

- [ ] Metrics: monitoring in place

- [ ] Alerts: configured for failures

- [ ] Rollback: plan if something goes wrong

**Domain-Specific:**

- DevSecOps: Scans active, gates enforced, rollback tested

- FinOps: Cost limits enforced, approvals required

- DataOps: Validation gates working, quality checks passing

- AIOps: Runbooks tested, escalation paths working

- MLOps: Validation metrics correct, drift detection active

---

## SECTION 12: OFFICIAL SOURCE VERIFICATION APPENDIX

### Links for Later Verification (Organized by Topic)

When you have internet access, verify claims using these official sources:

**GitHub Actions Documentation:**

- https://docs.github.com/en/actions (main docs)

- https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions

- https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions

- https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows

- https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions

- https://docs.github.com/en/actions/using-github-cli-in-workflows

- https://docs.github.com/en/actions/managing-workflow-runs-and-deployments

- https://github.blog/changelog/ (releases and changes)

**GitHub Actions Security:**

- https://docs.github.com/en/actions/security-guides

- https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions

**Official GitHub Actions:**

- https://github.com/actions (official repository)

- https://github.com/actions/checkout

- https://github.com/actions/setup-python

- https://github.com/actions/setup-node

- https://github.com/github/codeql-action

- https://github.com/docker/build-push-action

**OWASP & Security Standards:**

- https://owasp.org

- https://owasp.org/www-project-top-ten/

**OpenSSF & Supply Chain:**

- https://openssf.org

- https://openssf.org/resources/

**SLSA Framework:**

- https://slsa.dev

- https://slsa.dev/spec

**CNCF & Cloud Native:**

- https://cncf.io

- https://kubernetes.io/docs/

- https://helm.sh/docs/

- https://www.cncf.io/projects/falco/

**Tool Documentation:**

- CodeQL: https://codeql.github.com/docs/

- Trivy: https://aquasecurity.github.io/trivy/

- Cosign: https://docs.sigstore.dev/

- Semgrep: https://semgrep.dev/docs/

- Grype: https://github.com/anchore/grype

- SBOM Tools: https://github.com/anchore/syft

**Cloud Providers:**

- AWS: https://docs.aws.amazon.com/

- GCP: https://cloud.google.com/docs/

- Azure: https://learn.microsoft.com/

---

## SECTION 13: TEAM LEARNING OUTCOMES

### After Completing This Roadmap, Every Team Member Can:

✅ **Read Existing Workflows**

- Understand what an existing workflow does

- Identify triggers, jobs, steps, permissions

- Spot security issues or inefficiencies

- Trace execution from trigger to artifact

✅ **Write Simple Workflows**

- Create workflow that runs tests on PR

- Upload build artifacts

- Send Slack notifications

- Execute on schedule

✅ **Design Multi-Job Workflows**

- Chain jobs with dependencies

- Pass state between jobs

- Use matrix for parallelization

- Optimize for speed and cost

✅ **Use GitHub Actions Features**

- Artifacts, cache, outputs correctly

- Variables, secrets, contexts

- Environments and approval gates

- Reusable workflows, composite actions

✅ **Apply Security Principles**

- Minimal permissions

- OIDC for cloud credentials

- Action pinning

- Scanning and gates

✅ **Debug Systematically**

- Gather symptoms from logs

- Form hypothesis about cause

- Test hypothesis with evidence

- Fix and verify solution

✅ **Convert Manual Tasks to Automation**

- Identify repetitive manual work

- Design automation using 14-step framework

- Implement and test

- Share with team

✅ **Reuse Patterns Across Domains**

- Apply DevSecOps pattern to FinOps

- Apply validation pattern to DataOps

- Apply deployment pattern to any domain

- Recognize universal principles

✅ **Adapt to New Domains**

- Given unknown domain, apply framework

- Design workflow for unfamiliar problem

- Make reasonable technical decisions

- Verify against official documentation

✅ **Know When to Verify Official Docs**

- Recognize when claim needs verification

- Find official GitHub documentation

- Understand conditional behavior (plan-dependent)

- Know what might change between versions

---

## SECTION 14: GENERATION EXECUTION RULES

### When Generating the Document

**Do not create all 30 chapters in one response** unless explicitly requested.

Instead, follow this generation sequence:

1. **Final table of contents** (verify all chapters listed)

2. **Chapter template** (standard structure for all chapters)

3. **Lab template** (standard structure for all 22 labs)

4. **Verification method** (how to validate content before publishing)

5. **Chapter 1** (first chapter)

6. **Continue chapter by chapter** only when explicitly requested

### For Every Generated Chapter

**Do not invent technical facts:**

- ❌ "GitHub Actions has X feature" (verify it exists)

- ❌ "Trivy version 0.48.0 has accuracy ~95%" (verify exact number)

- ❌ "ubuntu-latest has 2 CPU cores" (verify current specs)

- ✅ "Verify current specifications at [official link]"

**Do not invent GitHub Actions features:**

- ❌ Make up new syntax, events, or capabilities

- ❌ Assume future GitHub features exist

- ✅ Stick to documented, current features

- ✅ Mark experimental features as such

**Do not invent tool versions, pricing, limits, benchmarks:**

- ❌ "Trivy version X is current"

- ❌ "Scan takes 2-10 minutes" (varies greatly)

- ❌ "Has 95% accuracy" (unverified claim)

- ❌ "False positives ~2-5%" (too specific)

- ✅ "Verify latest release and capabilities before publishing"

**Mark uncertain claims as "Verification Required":**

Example:


Tool: CodeQL

Official source: https://github.com/github/codeql

Current status: Check official releases page for latest version.

Supported languages: JavaScript, TypeScript, Python, Java, C++, C#, Ruby, Go

(Verify current language support at: https://codeql.github.com/docs/)

Limitations:

- Requires build step for compiled languages

- Scan time depends on codebase size

- False positives vary by language

(Verify specific limitations in official documentation)

**Prefer official GitHub documentation over secondary sources:**

Hierarchy for sourcing (in order):

1.  GitHub official docs (docs.github.com/en/actions)

2.  Official action repositories (github.com/actions/*)

3.  Tool official documentation (links verified)

4.  Official OWASP/OpenSSF standards

5.  Official cloud provider docs

6.  Never: AI-generated claims, random blogs, StackOverflow


**Use offline explanations first, links second:**

Wrong:

"For more info, see https://docs.github.com/..."

[rest of explanation missing]

Right:

"GitHub Actions tokens are automatically created for each workflow run.

The token has permissions based on your workflow definition. Never hardcode

tokens as secrets—use the automatic GITHUB_TOKEN instead.

For current token documentation: https://docs.github.com/..."

**Include complete examples, but mark placeholders clearly:**

✅ Good:

- uses: actions/setup-node@PINNED_COMMIT_SHA

  # ↑ Replace with actual commit SHA before using

  with:

    node-version: '18'

❌ Bad:

- uses: actions/setup-node@abc123

  # Looks like real SHA but isn't

**Do not use fake commit SHAs:**

*   ❌ Don't invent SHA values like 6f3f0c1f3bc19797fa6f5b0f0a0b1c1d1e1f1a1b

*   ✅ Use placeholder: PINNED_COMMIT_SHA

*   ✅ Or:

*   ✅ Or link to where to find real SHA: "https://github.com/actions/checkout/releases"


**If action pinning is required:**

*   Don't guess SHA values

*   Use PINNED_COMMIT_SHA as placeholder

*   Tell reader: "Replace PINNED_COMMIT_SHA with actual commit hash from [official repo]"

*   Example: "Get commit SHA from: https://github.com/actions/checkout/releases"


**Keep DevSecOps as primary worked example:**

*   Most detailed examples in DevSecOps

*   Shows realistic, production-grade implementation

*   Other domains reference DevSecOps for comparison


**Always extract universal pattern:**

*   Never leave a pattern as "DevSecOps-only"

*   Show same pattern in FinOps, DataOps, AIOps, MLOps, Platform Engineering

*   Help reader see that skill transfers across domains


**For cross-domain examples:**

*   Show concrete implementation in each domain

*   Highlight what stays same (the pattern)

*   Highlight what changes (the tools, metrics, gates)

*   Help reader understand principle applies universally


### **Validation Before Publishing**

**Before finalizing any chapter:**

*   [ ] No hardcoded tool versions (or verified from official source)

*   [ ] No fabricated performance numbers

*   [ ] No invented GitHub Actions features

*   [ ] All code examples are valid YAML

*   [ ] All actions exist and are pinned to commit (PINNED_COMMIT_SHA, not @latest)

*   [ ] No fake commit SHAs (use placeholders)

*   [ ] All claims traceable to official docs

*   [ ] Conditional behavior flagged appropriately (plan-dependent, version-dependent)

*   [ ] Offline accessibility verified (content works without internet)

*   [ ] All required chapter elements present

*   [ ] Cross-domain pattern shown (not just DevSecOps)

*   [ ] Security checklist included

*   [ ] Debugging steps documented


### **If Uncertain About a Fact**

**When you encounter an uncertain technical claim:**

Do NOT make up the answer.

If the missing fact is required for correctness:

1.  Mark it as ⚠️ Verification Required

2.  Continue generating the rest of the section using verified information

3.  Leave the uncertain part clearly flagged


Example:

⚠️ **Verification Required:**

This section should include [specific fact]. Before publishing:

1. Check: [official link]

2. Verify: [specific fact to confirm]

3. If different from current documentation, update this section

4. If feature no longer exists, remove this section

5. If new version changes behavior, add caveat

**This approach allows document generation to continue** instead of stopping at every unverified detail, while ensuring flagged items are reviewed before final publication.

### **Generation Success Criteria**

Document is ready to publish when:

*   ✅ Zero fabricated claims

*   ✅ Zero fake examples or code that won't work

*   ✅ All facts traceable to official sources

*   ✅ Offline accessibility tested

*   ✅ All 22 labs are complete and testable

*   ✅ Every concept shows 5+ domains i.e., Every major reusable pattern shows transfer across DevSecOps, FinOps, DataOps, AIOps, MLOps, and Platform Engineering.

*   ✅ Security and readiness checklists included

*   ✅ Debugging methodology taught (not recipes)

*   ✅ All required chapter elements present

*   ✅ Team can learn and apply independently


**FINAL STATUS**
----------------

✅ **This prompt is production-ready (99% complete)**

After applying all updates:

*   ✅ No hallucinated facts

*   ✅ All sourcing rules explicit

*   ✅ Consistent action pinning (PINNED_COMMIT_SHA)

*   ✅ Clear markdown formatting

*   ✅ Offline accessibility must be verified before publishing

*   ✅ 22 complete, testable labs

*   ✅ Cross-domain pattern transfer emphasized

*   ✅ Debugging methodology (not recipes)

*   ✅ Security and production readiness checklists

*   ✅ Generation execution rules documented


**This prompt can now generate the offline team documentation that trains engineers to think in CI/CD patterns, not memorize YAML recipes, enabling them to build pipelines for DevSecOps today and future domains tomorrow.**
