<html>
<body>
<!--StartFragment--><h1><span>Lab 01 – Linux and Git Fundamentals</span></h1><h2><span>1. Lab Overview</span></h2><p><strong><span>Objective:</span></strong><span> Learn basic Linux commands, understand Git fundamentals, and create a simple Bash script to validate network configuration.</span></p><p><strong><span>Environment:</span></strong></p><ul><li><p><span>OS: openSUSE Leap 15.5 (KodeKloud Sandbox)</span></p></li><li><p><span>Shell: Bash</span></p></li><li><p><span>Git version: 2.35.3</span></p></li></ul><h2><span>2. Linux Fundamentals</span></h2><p><span>Linux is widely used in network infrastructure, firewalls, proxy servers, cloud platforms, and security appliances.</span></p><h3><span>Essential Linux Commands</span></h3>
Command | Purpose
-- | --
pwd | Display current directory
ls -l | List files and permissions
cd | Change directory
mkdir | Create a directory
touch | Create an empty file
cat | Display file contents
cp | Copy files
mv | Move or rename files
rm | Remove files
grep | Search for matching text
chmod | Change file permissions
whoami | Display current user
ip addr | Display network interfaces
ip route | Display routing table
ping | Test IP reachability

<p><span>Check the previous command's exit code:</span></p><pre><code><span>echo $?</span></code></pre><p><span>This is useful in automation and CI/CD pipelines because a non-zero exit code can indicate a failed validation.</span></p><h2><span>7. GitHub Repository</span></h2><p><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/maheshi-netlab/network-cloud-devops-labs"><span>network-cloud-devops-labs</span></a></p><p><strong><span>Lab 01 commit:</span></strong><span> </span><code><span>4654f9c</span></code></p><p><span>Commit message:</span></p><pre><code><span>Lab 01: Add network configuration validation automation</span></code></pre><h2><span>8. Key Learning Outcomes</span></h2><p><span>After completing this lab, I learned:</span></p><ul><li><p><span>Basic Linux navigation and file-management commands.</span></p></li><li><p><span>How to inspect network interfaces and routing tables.</span></p></li><li><p><span>Git repository initialization and version control.</span></p></li><li><p><span>How to create and execute Bash scripts.</span></p></li><li><p><span>How to validate network configuration values.</span></p></li><li><p><span>How exit codes support automated validation.</span></p></li><li><p><span>How to push scripts and configuration files to GitHub.</span></p></li></ul><h2><span>9. Interview and KT Questions</span></h2><p><strong><span>Q1. What is the difference between Linux and Bash?</span></strong></p><p><span>Linux is an operating system kernel; Bash is a command-line shell used to execute commands and scripts.</span></p><p><strong><span>Q2. What is the purpose of </span></strong><code><strong><span>chmod +x</span></strong></code><strong><span>?</span></strong></p><p><span>It adds execute permission to a file.</span></p><p><strong><span>Q3. What is the purpose of Git?</span></strong></p><p><span>Git tracks changes to files and supports collaboration and version control.</span></p><p><strong><span>Q4. What does exit code 0 indicate?</span></strong></p><p><span>Successful execution.</span></p><p><strong><span>Q5. Why do network engineers use Bash scripting?</span></strong></p><p><span>To automate repetitive tasks such as configuration checks, log analysis, connectivity tests, and operational validation.</span></p><p><strong><span>Q6. Does checking a DNS IP in a configuration file prove that DNS is working?</span></strong></p><p><span>No. It only verifies that the value is configured. A separate DNS query is needed to test resolution.</span></p><h2><span>10. Lab Status</span></h2><p><strong><span>Status:</span></strong><span> Completed</span></p><p><strong><span>Next Lab:</span></strong><span> Lab 02 – Advanced Git and GitHub</span></p><p><strong><span>Learning Path:</span></strong><span> Linux → Git → Bash → JSON → Python → REST APIs → Terraform → Cloud Networking → CI/CD → DevSecOps</span></p><!--EndFragment-->
</body>
</html># Lab 01 – Linux and Git Fundamentals

## 1. Lab Overview

**Objective:** Learn basic Linux commands, understand Git fundamentals, and create a simple Bash script to validate network configuration.

**Environment:**
- OS: openSUSE Leap 15.5 (KodeKloud Sandbox)
- Shell: Bash
- Git version: 2.35.3

## 2. Linux Fundamentals

Linux is widely used in network infrastructure, firewalls, proxy servers, cloud platforms, and security appliances.

### Essential Linux Commands

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls -l` | List files and permissions |
| `cd` | Change directory |
| `mkdir` | Create a directory |
| `touch` | Create an empty file |
| `cat` | Display file contents |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `grep` | Search for matching text |
| `chmod` | Change file permissions |
| `whoami` | Display current user |
| `ip addr` | Display network interfaces |
| `ip route` | Display routing table |
| `ping` | Test IP reachability |

### Network Engineer Examples

Check network interfaces:

```bash
ip addr
```

View the routing table:

```bash
ip route
```

Check DNS resolution:

```bash
nslookup example.com
```

Check connectivity:

```bash
ping -c 4 8.8.8.8
```

## 3. Git Fundamentals

Git is a distributed version-control system used to track changes in configuration files, scripts, and infrastructure code.

### Important Git Commands

```bash
git init
git status
git add .
git commit -m "Initial commit"
git log --oneline
git branch
git remote -v
git push
git pull
```

### Basic Git Workflow

1. Modify a file.
2. Check changes using `git status`.
3. Stage changes using `git add`.
4. Commit changes using `git commit`.
5. Push changes to GitHub using `git push`.

### Why Git Matters in Network Security

Git can help engineers:
- Track firewall configuration changes.
- Maintain infrastructure-as-code repositories.
- Review security policy changes.
- Collaborate through branches and pull requests.
- Roll back unwanted configuration changes.

## 4. Practical Lab – Network Configuration

Created the following file:

**File:** `config/network.conf`

```ini
ENVIRONMENT=lab
DEVICE_TYPE=firewall
MANAGEMENT_PROTOCOL=SSH
DNS_PRIMARY=208.67.222.222
DNS_SECONDARY=208.67.220.220
LOG_LEVEL=INFO
```

### Configuration Explanation

| Parameter | Description |
|---|---|
| ENVIRONMENT | Identifies the environment |
| DEVICE_TYPE | Identifies the network device |
| MANAGEMENT_PROTOCOL | Management access protocol |
| DNS_PRIMARY | Primary DNS resolver |
| DNS_SECONDARY | Secondary DNS resolver |
| LOG_LEVEL | Logging level |

## 5. Bash Automation

Created a Bash script:

**File:** `scripts/validate_network_config.sh`

The script checks:
- Whether the configuration file exists.
- Whether primary DNS is configured.
- Whether secondary DNS is configured.
- Whether SSH is configured as the management protocol.

### Execute the Script

```bash
chmod +x scripts/validate_network_config.sh
bash scripts/validate_network_config.sh
```

### Expected Output

```text
PASS: Configuration file exists
PASS: Primary DNS configured
PASS: Secondary DNS configured
PASS: SSH management configured
VALIDATION SUCCESSFUL
```

**Important:** This script validates configuration values. It does not test DNS server reachability or actual SSH connectivity.

## 6. Exit Codes

Linux commands and scripts return exit codes.

| Exit Code | Meaning |
|---|---|
| `0` | Successful execution |
| `1` | Failure in this validation script |

Check the previous command's exit code:

```bash
echo $?
```

This is useful in automation and CI/CD pipelines because a non-zero exit code can indicate a failed validation.

## 7. GitHub Repository

**Repository:** [[network-cloud-devops-labs](https://github.com/maheshi-netlab/network-cloud-devops-labs)](https://github.com/maheshi-netlab/network-cloud-devops-labs)

**Lab 01 commit:** `4654f9c`

Commit message:

```text
Lab 01: Add network configuration validation automation
```

## 8. Key Learning Outcomes

After completing this lab, I learned:

- Basic Linux navigation and file-management commands.
- How to inspect network interfaces and routing tables.
- Git repository initialization and version control.
- How to create and execute Bash scripts.
- How to validate network configuration values.
- How exit codes support automated validation.
- How to push scripts and configuration files to GitHub.

## 9. Interview and KT Questions

**Q1. What is the difference between Linux and Bash?**

Linux is an operating system kernel; Bash is a command-line shell used to execute commands and scripts.

**Q2. What is the purpose of `chmod +x`?**

It adds execute permission to a file.

**Q3. What is the purpose of Git?**

Git tracks changes to files and supports collaboration and version control.

**Q4. What does exit code 0 indicate?**

Successful execution.

**Q5. Why do network engineers use Bash scripting?**

To automate repetitive tasks such as configuration checks, log analysis, connectivity tests, and operational validation.

**Q6. Does checking a DNS IP in a configuration file prove that DNS is working?**

No. It only verifies that the value is configured. A separate DNS query is needed to test resolution.

## 10. Lab Status

**Status:** Completed

**Next Lab:** Lab 02 – Advanced Git and GitHub

**Learning Path:** Linux → Git → Bash → JSON → Python → REST APIs → Terraform → Cloud Networking → CI/CD → DevSecOps