# Lab 03 – GitHub Actions and CI/CD

## 1. Lab Overview

**Objective:** Learn Continuous Integration (CI) and Continuous Delivery/Deployment (CD) concepts and automate network configuration validation using GitHub Actions.

In this lab, we created a GitHub Actions workflow that automatically executes a Bash validation script whenever changes are pushed to the main branch or a Pull Request targets the main branch.

**Environment:**
- Platform: GitHub
- Repository: `maheshi-netlab/network-cloud-devops-labs`
- Workflow engine: GitHub Actions
- Runner: `ubuntu-latest`
- Validation language: Bash
- Validation script: `scripts/validate_network_config.sh`

## 2. What is CI/CD?

CI/CD is a software development practice that automates code integration, testing, and delivery.

### Continuous Integration (CI)

Continuous Integration automatically validates code whenever developers push changes or create Pull Requests.

Examples:
- Validate configuration files.
- Run shell scripts.
- Execute Python tests.
- Check Terraform configuration.
- Detect errors before merging changes.

### Continuous Delivery (CD)

Continuous Delivery ensures that validated changes are ready for deployment through a controlled release process.

### Continuous Deployment

Continuous Deployment automatically releases validated changes into the target environment without a separate manual deployment approval step.

### Network Security Use Case

Imagine multiple network engineers updating firewall policies.

A CI/CD pipeline can:
1. Detect a configuration change.
2. Validate the configuration.
3. Run automated security checks.
4. Report failures.
5. Allow approved changes to proceed through the deployment process.

This helps reduce configuration errors and unreviewed changes.

## 3. What is GitHub Actions?

GitHub Actions is an automation platform integrated into GitHub.

It allows engineers to automate workflows such as:
- Configuration validation.
- Script execution.
- Unit testing.
- Infrastructure-as-Code validation.
- Build and deployment processes.

A GitHub Actions workflow is defined using a YAML file.

### Workflow File Location

```text
.github/workflows/network-security-validation.yml
```

GitHub automatically detects workflow YAML files stored inside `.github/workflows/`.

## 4. GitHub Actions Architecture

The basic execution flow is:

```text
Developer
   |
   v
Git Push / Pull Request
   |
   v
GitHub Repository
   |
   v
GitHub Actions Trigger
   |
   v
Workflow Execution
   |
   v
Ubuntu Runner
   |
   v
Checkout Repository
   |
   v
Execute Bash Validation Script
   |
   v
Validation Result
   |
   +------------------+
   |                  |
   v                  v
 SUCCESS             FAILURE
   |                  |
   v                  v
 Workflow Pass     Workflow Failed
```

### Important Components

| Component | Description |
|---|---|
| Workflow | Defines the automation process |
| Event | Triggers workflow execution |
| Job | Collection of steps executed together |
| Runner | Machine that executes the job |
| Step | Individual task inside a job |
| Action | Reusable automation component |

## 5. Create the GitHub Actions Workflow

Created the following file:

**File:** `.github/workflows/network-security-validation.yml`

### Workflow Configuration

```yaml
name: Network Security Configuration Validation

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  validate-network-config:
    name: Validate Network Configuration

    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Make Validation Script Executable
        run: chmod +x scripts/validate_network_config.sh

      - name: Run Network Configuration Validation
        run: bash scripts/validate_network_config.sh
```

## 6. Understand the YAML Configuration

### Workflow Name

```yaml
name: Network Security Configuration Validation
```

Defines the workflow name displayed in the GitHub Actions interface.

### Trigger Events

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main
```

The workflow runs when:
- A commit is pushed to `main`.
- A Pull Request targets `main`.

### Job Definition

```yaml
jobs:
  validate-network-config:
```

Defines a job named `validate-network-config`.

### Runner

```yaml
runs-on: ubuntu-latest
```

GitHub executes the job on an Ubuntu-hosted runner.

### Checkout Action

```yaml
- name: Checkout Repository
  uses: actions/checkout@v4
```

Downloads the repository content into the runner's workspace so the workflow can access files and scripts.

### Make Script Executable

```yaml
- name: Make Validation Script Executable
  run: chmod +x scripts/validate_network_config.sh
```

Adds execute permission to the Bash validation script.

### Execute Validation

```yaml
- name: Run Network Configuration Validation
  run: bash scripts/validate_network_config.sh
```

Executes the validation script.

If the script exits with code `0`, the step succeeds. A non-zero exit code causes the step and normally the job to fail.

## 7. CI/CD Testing

We tested the workflow with both valid and invalid network configuration values.

### Test 1 – Valid Configuration

The configuration file contained:

```ini
DNS_PRIMARY=208.67.222.222
DNS_SECONDARY=208.67.220.220
MANAGEMENT_PROTOCOL=SSH
```

Expected result:

```text
PASS: Primary DNS configured
PASS: Secondary DNS configured
PASS: SSH management configured
VALIDATION SUCCESSFUL
```

**Result:** Workflow passed.

### Test 2 – Invalid Configuration

We deliberately modified the DNS configuration to introduce an invalid or missing value.

The workflow executed the Bash validation script and detected the problem.

Expected result:

```text
FAIL: Primary DNS missing
VALIDATION FAILED
```

**Result:** Workflow failed as expected.

This confirmed that the pipeline could prevent invalid configuration changes from passing validation.

### Test 3 – Correct the Configuration

We restored the correct DNS value, pushed the changes, and verified the workflow again.

**Result:** Workflow passed successfully.

The Pull Request was then merged after validation.

## 8. GitHub Actions Interface

To review workflow execution:

1. Open the GitHub repository.
2. Select the Actions tab.
3. Open Network Security Configuration Validation.
4. Select the latest workflow run.
5. Review the job and individual step logs.
6. Confirm whether each step passed or failed.

### Status Indicators

| Status | Meaning |
|---|---|
| Green check | Workflow succeeded |
| Red cross | Workflow failed |
| Yellow indicator | Workflow is running or waiting |

## 9. Common Troubleshooting

### Issue 1 – Workflow does not trigger

Check:
- Workflow file is under `.github/workflows/`.
- YAML syntax is valid.
- The branch matches the configured trigger.
- The workflow file has been committed and pushed.

### Issue 2 – Permission denied

Possible error:

```text
Permission denied
```

Solution:

```bash
chmod +x scripts/validate_network_config.sh
```

The workflow already includes this step.

### Issue 3 – Validation script fails

Check:
- Configuration file path.
- Required configuration values.
- Script logic.
- Exit code.

Run locally:

```bash
bash scripts/validate_network_config.sh
echo $?
```

### Issue 4 – GitHub Actions workflow permission problem

Check repository settings and workflow permissions.

For this lab, the required workflow permission was corrected so the workflow could execute successfully.

Avoid granting unnecessary permissions. Follow the principle of least privilege.

## 10. GitHub Actions vs Jenkins

| Feature | GitHub Actions | Jenkins |
|---|---|---|
| Hosting | GitHub-hosted or self-hosted runners | Usually self-managed |
| Configuration | YAML | Jenkinsfile / Groovy |
| Integration | Native GitHub integration | Integrations and plugins |
| Maintenance | Managed runners available | Infrastructure maintenance often required |
| Use cases | CI/CD and repository automation | General-purpose automation and CI/CD |

## 11. Network Security Automation Use Cases

GitHub Actions can support network and security engineering workflows.

Examples:

**Firewall configuration validation**
- Check required security parameters.
- Detect missing or invalid rules.
- Validate configuration files before merging.

**Terraform validation**
- Run `terraform fmt`.
- Run `terraform validate`.
- Execute security scanning tools.

**Python network automation**
- Run Python unit tests.
- Validate API response handling.
- Check network configuration data.

**Cloud security**
- Validate AWS Security Group configuration.
- Check Azure NSG rules.
- Validate cloud networking infrastructure code.

These are potential extensions of the pipeline; they were not all implemented in this lab.

## 12. Key Learning Outcomes

After completing Lab 03, I learned:

- What CI/CD means.
- The difference between Continuous Integration, Continuous Delivery, and Continuous Deployment.
- How GitHub Actions works.
- How to create workflow YAML files.
- How workflow triggers work.
- How jobs, steps, actions, and runners operate.
- How to execute Bash scripts automatically.
- How to detect invalid network configuration through CI.
- How to inspect workflow logs and troubleshoot failures.
- How Pull Requests can be protected by automated validation.

## 13. Interview and KT Questions

**Q1. What is CI/CD?**

CI/CD is a set of practices that automates integration, testing, and delivery of software or infrastructure changes.

**Q2. What is GitHub Actions?**

GitHub Actions is GitHub's automation platform used to execute workflows based on repository events.

**Q3. What is a runner?**

A runner is the machine that executes GitHub Actions jobs.

**Q4. What is the purpose of `actions/checkout@v4`?**

It checks out the repository so workflow steps can access its files.

**Q5. What happens when a validation script exits with code 1?**

The workflow step fails, and the job normally fails unless failure handling is explicitly configured.

**Q6. What is the difference between a job and a step?**

A job is a collection of steps. A step is an individual task executed within a job.

**Q7. Why should configuration validation happen before merging?**

It detects problems early and reduces the chance of invalid changes entering the main branch.

**Q8. Can GitHub Actions automate Terraform?**

Yes. It can run formatting, validation, testing, security scanning, and deployment workflows for Terraform projects.

## 14. Lab Completion

**Status:** Completed

**Workflow:** `network-security-validation.yml`

**Validation Script:** `scripts/validate_network_config.sh`

**Key Activities:**
- Created GitHub Actions workflow.
- Configured push and pull request triggers.
- Executed Bash validation automatically.
- Tested successful validation.
- Tested deliberate validation failure.
- Corrected the configuration and verified successful execution.
- Merged the validated Pull Request.

**Next Lab:** Lab 04 – Bash Automation, ShellCheck and Script Quality

**Learning Path:**

Linux → Git → Bash → JSON → Python → REST APIs → Terraform → Cloud Networking → CI/CD → DevSecOps
