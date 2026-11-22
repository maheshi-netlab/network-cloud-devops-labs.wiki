# Lab 04 – Bash Automation, ShellCheck and Script Quality

## 1. Lab Overview

**Objective:** Improve Bash scripting skills, validate script quality using ShellCheck, and make scripts reliable regardless of the directory from which they are executed.

**Environment:**
- OS: openSUSE Leap 15.5 (KodeKloud Sandbox)
- Shell: Bash 4.4.23
- Git: 2.35.3
- ShellCheck: 0.8.0
- Repository: `network-cloud-devops-labs`

### Lab Objectives

- Understand Bash script structure.
- Improve script readability and reliability.
- Install and use ShellCheck.
- Understand relative and absolute file paths.
- Use script location to resolve configuration paths.
- Validate scripts from different working directories.
- Commit and push improvements to GitHub.

## 2. Bash Scripting Fundamentals

Bash is a command-line shell and scripting language commonly used to automate Linux administration tasks.

### Basic Bash Script

```bash
#!/bin/bash

echo "Network Security Automation"
echo "Checking firewall configuration"
```

Save the script as:

```text
hello.sh
```

Execute it:

```bash
chmod +x hello.sh
./hello.sh
```

Alternatively:

```bash
bash hello.sh
```

### Important Bash Elements

| Element | Purpose |
|---|---|
| `#!/bin/bash` | Specifies the Bash interpreter |
| `echo` | Prints output |
| `if` | Conditional execution |
| `else` | Alternative execution |
| `grep` | Searches text |
| `exit` | Terminates script with an exit code |
| `$?` | Previous command's exit code |
| `$0` | Script name or invocation path |
| `$1` | First positional argument |
| `$#` | Number of positional arguments |

## 3. ShellCheck – Bash Script Static Analysis

### What is ShellCheck?

ShellCheck is a static analysis tool for shell scripts.

It analyzes scripts and identifies potential problems such as:
- Quoting mistakes.
- Incorrect variable usage.
- Common shell scripting errors.
- Portability issues.
- Unnecessary or unsafe syntax.

ShellCheck does not execute the script. It examines the script source code.

### Install ShellCheck on openSUSE

During this lab, ShellCheck was installed using:

```bash
sudo zypper install ShellCheck
```

Verify the installation:

```bash
shellcheck --version
```

Our lab environment used ShellCheck version 0.8.0.

### Run ShellCheck

```bash
shellcheck scripts/validate_network_config.sh
```

If the script has no reported issues, ShellCheck produces no diagnostic messages.

### Why ShellCheck Matters

Consider a script that validates firewall configuration.

A quoting mistake or incorrect variable reference could cause the script to behave differently than expected.

ShellCheck helps identify these problems before the script is used in operational automation.

## 4. Relative Paths vs Absolute Paths

One important issue identified during this lab was script execution from different working directories.

### Relative Path

A relative path is interpreted from the current working directory.

Example:

```bash
CONFIG_FILE="../config/network.conf"
```

This may work when the script is executed from a particular directory.

However, it can fail when the script is executed from another location.

### Absolute Path

An absolute path specifies the complete location of a file.

Example:

```bash
CONFIG_FILE="/root/network-cloud-devops-labs/config/network.conf"
```

Absolute paths avoid dependence on the current directory, but hardcoding a repository location reduces portability.

### Better Approach – Resolve the Script Directory

We improved our script using:

```bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
CONFIG_FILE="${SCRIPT_DIR}/../config/network.conf"
```

Explanation:

| Command | Purpose |
|---|---|
| `${BASH_SOURCE[0]}` | Identifies the current script file |
| `dirname` | Extracts the directory containing the script |
| `cd` | Changes to that directory |
| `pwd` | Returns the absolute directory path |
| `SCRIPT_DIR` | Stores the resolved script directory |
| `CONFIG_FILE` | Builds the configuration file path relative to the script |

This makes the script independent of the directory from which it is launched.

## 5. Improved Network Configuration Validation Script

**File:** `scripts/validate_network_config.sh`

The script was improved to resolve its own location and validate required network configuration parameters.

### Final Script

```bash
#!/bin/bash

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
CONFIG_FILE="${SCRIPT_DIR}/../config/network.conf"
FAILURES=0

if [ ! -f "$CONFIG_FILE" ]; then
    echo "FAIL: Configuration file missing"
    exit 1
fi

echo "===================================="
echo " Network Configuration Validation"
echo "===================================="

echo "PASS: Configuration file exists"

if grep -Eq '^DNS_PRIMARY=[^[:space:]]+$' "$CONFIG_FILE"; then
    echo "PASS: Primary DNS configured"
else
    echo "FAIL: Primary DNS missing"
    FAILURES=$((FAILURES + 1))
fi

if grep -Eq '^DNS_SECONDARY=[^[:space:]]+$' "$CONFIG_FILE"; then
    echo "PASS: Secondary DNS configured"
else
    echo "FAIL: Secondary DNS missing"
    FAILURES=$((FAILURES + 1))
fi

if grep -Eqi '^MANAGEMENT_PROTOCOL=SSH$' "$CONFIG_FILE"; then
    echo "PASS: SSH management configured"
else
    echo "FAIL: SSH management not configured"
    FAILURES=$((FAILURES + 1))
fi

echo "===================================="

if [ "$FAILURES" -eq 0 ]; then
    echo "VALIDATION SUCCESSFUL"
    exit 0
else
    echo "VALIDATION FAILED: $FAILURES issue(s)"
    exit 1
fi
```

## 6. Understand the Validation Logic

### Configuration File Check

```bash
if [ ! -f "$CONFIG_FILE" ]; then
    echo "FAIL: Configuration file missing"
    exit 1
fi
```

Checks whether the configuration file exists.

If it does not exist, the script exits with status code 1.

### DNS Validation

```bash
if grep -Eq '^DNS_PRIMARY=[^[:space:]]+$' "$CONFIG_FILE"; then
    echo "PASS: Primary DNS configured"
else
    echo "FAIL: Primary DNS missing"
    FAILURES=$((FAILURES + 1))
fi
```

This checks whether the primary DNS parameter exists and has a non-empty value.

The same validation is performed for secondary DNS.

### SSH Management Validation

```bash
if grep -Eqi '^MANAGEMENT_PROTOCOL=SSH$' "$CONFIG_FILE"; then
    echo "PASS: SSH management configured"
else
    echo "FAIL: SSH management not configured"
    FAILURES=$((FAILURES + 1))
fi
```

Checks whether SSH is configured as the management protocol.

### Failure Counter

```bash
FAILURES=$((FAILURES + 1))
```

Increments the failure count when a validation check fails.

### Final Result

```bash
if [ "$FAILURES" -eq 0 ]; then
    echo "VALIDATION SUCCESSFUL"
    exit 0
else
    echo "VALIDATION FAILED: $FAILURES issue(s)"
    exit 1
fi
```

The script returns:
- `0` when all validation checks pass.
- `1` when one or more checks fail.

## 7. Testing and Validation

### Test 1 – Bash Syntax Validation

```bash
bash -n scripts/validate_network_config.sh
```

This checks Bash syntax without executing the script.

### Test 2 – ShellCheck

```bash
shellcheck scripts/validate_network_config.sh
```

Checks script quality and reports potential issues.

### Test 3 – Execute from Repository

```bash
bash scripts/validate_network_config.sh
```

Expected result:

```text
PASS: Configuration file exists
PASS: Primary DNS configured
PASS: Secondary DNS configured
PASS: SSH management configured
VALIDATION SUCCESSFUL
```

### Test 4 – Execute from Another Directory

We tested the script from `/tmp` to verify that it did not depend on the current working directory.

```bash
cd /tmp
bash /root/network-cloud-devops-labs/scripts/validate_network_config.sh
```

Expected result: Validation succeeds using the configuration file located in the repository.

**Important:** The path above reflects our KodeKloud sandbox directory. If your repository is stored elsewhere, replace it with the actual path.

### Test 5 – Check Exit Code

```bash
echo $?
```

Expected:
- `0` – Validation successful.
- `1` – Validation failed.

## 8. Common Troubleshooting

### Issue 1 – ShellCheck command not found

Possible error:

```text
shellcheck: command not found
```

Solution:

```bash
sudo zypper install ShellCheck
```

### Issue 2 – Configuration file missing

Possible error:

```text
FAIL: Configuration file missing
```

Check the file:

```bash
ls -l config/network.conf
```

Also verify that `CONFIG_FILE` is correctly constructed.

### Issue 3 – Script works only from one directory

Possible reason: The script uses a relative path based on the current working directory.

Solution: Resolve the script's directory using:

```bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
```

### Issue 4 – Permission denied

Solution:

```bash
chmod +x scripts/validate_network_config.sh
```

### Issue 5 – Script syntax errors

Solution:

```bash
bash -n scripts/validate_network_config.sh
```

Then review the line reported by Bash.

## 9. Network Security Engineering Use Cases

The techniques from this lab can be extended to operational automation.

### Linux Firewall Checks

Validate:
- Firewall service status.
- Required configuration files.
- Expected management settings.

### VPN Troubleshooting

Automate checks for:
- IPsec service status.
- Tunnel interface presence.
- Routing table entries.
- Required configuration files.

### Routing Validation

Check:
- Default route presence.
- Expected network prefixes.
- Routing daemon status.

### Cisco SSE CGS Operations

For a Linux-based Customer Gateway Server, similar scripts could help validate:
- strongSwan service status.
- Required IPsec tunnel interfaces.
- Expected route entries.
- BIND DNS service status.
- Required firewall configuration.

These are possible extensions, not checks implemented by this particular lab script.

## 10. GitHub Repository Update

Updated file:

```text
scripts/validate_network_config.sh
```

The improved script was committed and pushed to the main branch.

**Commit:** `15a353a`

**Commit message:**

```text
Lab 04: Improve Bash script path handling
```

Repository:

https://github.com/maheshi-netlab/network-cloud-devops-labs

## 11. Key Learning Outcomes

After completing Lab 04, I learned:

- Bash script structure and execution.
- How to use ShellCheck for static analysis.
- How to validate Bash syntax.
- The difference between relative and absolute paths.
- How to resolve a script's own directory.
- How to make scripts independent of the current working directory.
- How to use conditional statements and failure counters.
- How to return meaningful exit codes.
- How to validate scripts from different directories.
- How to maintain cleaner and more reliable automation scripts.

## 12. Interview and KT Questions

**Q1. What is ShellCheck?**

ShellCheck is a static analysis tool that identifies potential issues in shell scripts.

**Q2. Does ShellCheck execute the script?**

No. It analyzes the script source code.

**Q3. What is the difference between relative and absolute paths?**

A relative path depends on the current working directory. An absolute path specifies the complete filesystem location.

**Q4. What is `${BASH_SOURCE[0]}`?**

It identifies the current Bash script file and is useful for resolving the script's location.

**Q5. What is the purpose of `bash -n`?**

It checks script syntax without executing the script.

**Q6. Why use `grep -Eq`?**

It performs an extended regular-expression search and suppresses normal matching output, returning a status code that can be used in conditional statements.

**Q7. Why should scripts return proper exit codes?**

Exit codes allow other scripts and CI/CD workflows to identify success or failure automatically.

**Q8. How can a script be made independent of the current working directory?**

Resolve its own directory and construct file paths relative to that directory.

## 13. Lab Completion

**Status:** Completed

**Tools:** Bash, ShellCheck, Git, GitHub

**Key Activities:**
- Installed ShellCheck.
- Checked Bash syntax.
- Improved script quality.
- Fixed relative path handling.
- Tested execution from the repository directory.
- Tested execution from `/tmp`.
- Verified successful and failed exit-code behavior.
- Committed and pushed the changes to GitHub.

**Next Lab:** Lab 05 – JSON Fundamentals

**Learning Path:**

Linux → Git → Bash → JSON → Python → REST APIs → Terraform → Cloud Networking → CI/CD → DevSecOps
