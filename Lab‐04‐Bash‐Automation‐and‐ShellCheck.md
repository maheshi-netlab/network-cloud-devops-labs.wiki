<html>
<body>
<!--StartFragment--><h1><span>Lab 04 – Bash Automation, ShellCheck and Script Quality</span></h1><h2><span>1. Lab Overview</span></h2><p><strong><span>Objective:</span></strong><span> Improve Bash scripting skills, validate script quality using ShellCheck, and make scripts reliable regardless of the directory from which they are executed.</span></p><p><strong><span>Environment:</span></strong></p><ul><li><p><span>OS: openSUSE Leap 15.5 (KodeKloud Sandbox)</span></p></li><li><p><span>Shell: Bash 4.4.23</span></p></li><li><p><span>Git: 2.35.3</span></p></li><li><p><span>ShellCheck: 0.8.0</span></p></li><li><p><span>Repository: </span><code><span>network-cloud-devops-labs</span></code></p></li></ul><h3><span>Lab Objectives</span></h3><ul><li><p><span>Understand Bash script structure.</span></p></li><li><p><span>Improve script readability and reliability.</span></p></li><li><p><span>Install and use ShellCheck.</span></p></li><li><p><span>Understand relative and absolute file paths.</span></p></li><li><p><span>Use script location to resolve configuration paths.</span></p></li><li><p><span>Validate scripts from different working directories.</span></p></li><li><p><span>Commit and push improvements to GitHub.</span></p></li></ul><h2><span>2. Bash Scripting Fundamentals</span></h2><p><span>Bash is a command-line shell and scripting language commonly used to automate Linux administration tasks.</span></p><h3><span>Basic Bash Script</span></h3><pre><code><span>#!/bin/bash

echo "Network Security Automation"
echo "Checking firewall configuration"</span></code></pre><p><span>Save the script as:</span></p><pre><code><span>hello.sh</span></code></pre><p><span>Execute it:</span></p><pre><code><span>chmod +x hello.sh
./hello.sh</span></code></pre><p><span>Alternatively:</span></p><pre><code><span>bash hello.sh</span></code></pre><h3><span>Important Bash Elements</span></h3>
Element | Purpose
-- | --
#!/bin/bash | Specifies the Bash interpreter
echo | Prints output
if | Conditional execution
else | Alternative execution
grep | Searches text
exit | Terminates script with an exit code
$? | Previous command's exit code
$0 | Script name or invocation path
$1 | First positional argument
$# | Number of positional arguments

<p><span>This makes the script independent of the directory from which it is launched.</span></p><h2><span>5. Improved Network Configuration Validation Script</span></h2><p><strong><span>File:</span></strong><span> </span><code><span>scripts/validate_network_config.sh</span></code></p><p><span>The script was improved to resolve its own location and validate required network configuration parameters.</span></p><h3><span>Final Script</span></h3><pre><code><span>#!/bin/bash

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" &amp;&amp; pwd)"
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
fi</span></code></pre><h2><span>6. Understand the Validation Logic</span></h2><h3><span>Configuration File Check</span></h3><pre><code><span>if [ ! -f "$CONFIG_FILE" ]; then
    echo "FAIL: Configuration file missing"
    exit 1
fi</span></code></pre><p><span>Checks whether the configuration file exists.</span></p><p><span>If it does not exist, the script exits with status code 1.</span></p><h3><span>DNS Validation</span></h3><pre><code><span>if grep -Eq '^DNS_PRIMARY=[^[:space:]]+$' "$CONFIG_FILE"; then
    echo "PASS: Primary DNS configured"
else
    echo "FAIL: Primary DNS missing"
    FAILURES=$((FAILURES + 1))
fi</span></code></pre><p><span>This checks whether the primary DNS parameter exists and has a non-empty value.</span></p><p><span>The same validation is performed for secondary DNS.</span></p><h3><span>SSH Management Validation</span></h3><pre><code><span>if grep -Eqi '^MANAGEMENT_PROTOCOL=SSH$' "$CONFIG_FILE"; then
    echo "PASS: SSH management configured"
else
    echo "FAIL: SSH management not configured"
    FAILURES=$((FAILURES + 1))
fi</span></code></pre><p><span>Checks whether SSH is configured as the management protocol.</span></p><h3><span>Failure Counter</span></h3><pre><code><span>FAILURES=$((FAILURES + 1))</span></code></pre><p><span>Increments the failure count when a validation check fails.</span></p><h3><span>Final Result</span></h3><pre><code><span>if [ "$FAILURES" -eq 0 ]; then
    echo "VALIDATION SUCCESSFUL"
    exit 0
else
    echo "VALIDATION FAILED: $FAILURES issue(s)"
    exit 1
fi</span></code></pre><p><span>The script returns:</span></p><ul><li><p><code><span>0</span></code><span> when all validation checks pass.</span></p></li><li><p><code><span>1</span></code><span> when one or more checks fail.</span></p></li></ul><h2><span>7. Testing and Validation</span></h2><h3><span>Test 1 – Bash Syntax Validation</span></h3><pre><code><span>bash -n scripts/validate_network_config.sh</span></code></pre><p><span>This checks Bash syntax without executing the script.</span></p><h3><span>Test 2 – ShellCheck</span></h3><pre><code><span>shellcheck scripts/validate_network_config.sh</span></code></pre><p><span>Checks script quality and reports potential issues.</span></p><h3><span>Test 3 – Execute from Repository</span></h3><pre><code><span>bash scripts/validate_network_config.sh</span></code></pre><p><span>Expected result:</span></p><pre><code><span>PASS: Configuration file exists
PASS: Primary DNS configured
PASS: Secondary DNS configured
PASS: SSH management configured
VALIDATION SUCCESSFUL</span></code></pre><h3><span>Test 4 – Execute from Another Directory</span></h3><p><span>We tested the script from </span><code><span>/tmp</span></code><span> to verify that it did not depend on the current working directory.</span></p><pre><code><span>cd /tmp
bash /root/network-cloud-devops-labs/scripts/validate_network_config.sh</span></code></pre><p><span>Expected result: Validation succeeds using the configuration file located in the repository.</span></p><p><strong><span>Important:</span></strong><span> The path above reflects our KodeKloud sandbox directory. If your repository is stored elsewhere, replace it with the actual path.</span></p><h3><span>Test 5 – Check Exit Code</span></h3><pre><code><span>echo $?</span></code></pre><p><span>Expected:</span></p><ul><li><p><code><span>0</span></code><span> – Validation successful.</span></p></li><li><p><code><span>1</span></code><span> – Validation failed.</span></p></li></ul><h2><span>8. Common Troubleshooting</span></h2><h3><span>Issue 1 – ShellCheck command not found</span></h3><p><span>Possible error:</span></p><pre><code><span>shellcheck: command not found</span></code></pre><p><span>Solution:</span></p><pre><code><span>sudo zypper install ShellCheck</span></code></pre><h3><span>Issue 2 – Configuration file missing</span></h3><p><span>Possible error:</span></p><pre><code><span>FAIL: Configuration file missing</span></code></pre><p><span>Check the file:</span></p><pre><code><span>ls -l config/network.conf</span></code></pre><p><span>Also verify that </span><code><span>CONFIG_FILE</span></code><span> is correctly constructed.</span></p><h3><span>Issue 3 – Script works only from one directory</span></h3><p><span>Possible reason: The script uses a relative path based on the current working directory.</span></p><p><span>Solution: Resolve the script's directory using:</span></p><pre><code><span>SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" &amp;&amp; pwd)"</span></code></pre><h3><span>Issue 4 – Permission denied</span></h3><p><span>Solution:</span></p><pre><code><span>chmod +x scripts/validate_network_config.sh</span></code></pre><h3><span>Issue 5 – Script syntax errors</span></h3><p><span>Solution:</span></p><pre><code><span>bash -n scripts/validate_network_config.sh</span></code></pre><p><span>Then review the line reported by Bash.</span></p><h2><span>9. Network Security Engineering Use Cases</span></h2><p><span>The techniques from this lab can be extended to operational automation.</span></p><h3><span>Linux Firewall Checks</span></h3><p><span>Validate:</span></p><ul><li><p><span>Firewall service status.</span></p></li><li><p><span>Required configuration files.</span></p></li><li><p><span>Expected management settings.</span></p></li></ul><h3><span>VPN Troubleshooting</span></h3><p><span>Automate checks for:</span></p><ul><li><p><span>IPsec service status.</span></p></li><li><p><span>Tunnel interface presence.</span></p></li><li><p><span>Routing table entries.</span></p></li><li><p><span>Required configuration files.</span></p></li></ul><h3><span>Routing Validation</span></h3><p><span>Check:</span></p><ul><li><p><span>Default route presence.</span></p></li><li><p><span>Expected network prefixes.</span></p></li><li><p><span>Routing daemon status.</span></p></li></ul><h3><span>Cisco SSE CGS Operations</span></h3><p><span>For a Linux-based Customer Gateway Server, similar scripts could help validate:</span></p><ul><li><p><span>strongSwan service status.</span></p></li><li><p><span>Required IPsec tunnel interfaces.</span></p></li><li><p><span>Expected route entries.</span></p></li><li><p><span>BIND DNS service status.</span></p></li><li><p><span>Required firewall configuration.</span></p></li></ul><p><span>These are possible extensions, not checks implemented by this particular lab script.</span></p><h2><span>10. GitHub Repository Update</span></h2><p><span>Updated file:</span></p><pre><code><span>scripts/validate_network_config.sh</span></code></pre><p><span>The improved script was committed and pushed to the main branch.</span></p><p><strong><span>Commit:</span></strong><span> </span><code><span>15a353a</span></code></p><p><strong><span>Commit message:</span></strong></p><pre><code><span>Lab 04: Improve Bash script path handling</span></code></pre><p><span>Repository:</span></p><p><a href="https://github.com/maheshi-netlab/network-cloud-devops-labs"><span>https://github.com/maheshi-netlab/network-cloud-devops-labs</span></a></p><h2><span>11. Key Learning Outcomes</span></h2><p><span>After completing Lab 04, I learned:</span></p><ul><li><p><span>Bash script structure and execution.</span></p></li><li><p><span>How to use ShellCheck for static analysis.</span></p></li><li><p><span>How to validate Bash syntax.</span></p></li><li><p><span>The difference between relative and absolute paths.</span></p></li><li><p><span>How to resolve a script's own directory.</span></p></li><li><p><span>How to make scripts independent of the current working directory.</span></p></li><li><p><span>How to use conditional statements and failure counters.</span></p></li><li><p><span>How to return meaningful exit codes.</span></p></li><li><p><span>How to validate scripts from different directories.</span></p></li><li><p><span>How to maintain cleaner and more reliable automation scripts.</span></p></li></ul><h2><span>12. Interview and KT Questions</span></h2><p><strong><span>Q1. What is ShellCheck?</span></strong></p><p><span>ShellCheck is a static analysis tool that identifies potential issues in shell scripts.</span></p><p><strong><span>Q2. Does ShellCheck execute the script?</span></strong></p><p><span>No. It analyzes the script source code.</span></p><p><strong><span>Q3. What is the difference between relative and absolute paths?</span></strong></p><p><span>A relative path depends on the current working directory. An absolute path specifies the complete filesystem location.</span></p><p><strong><span>Q4. What is </span></strong><code><strong><span>${BASH_SOURCE[0]}</span></strong></code><strong><span>?</span></strong></p><p><span>It identifies the current Bash script file and is useful for resolving the script's location.</span></p><p><strong><span>Q5. What is the purpose of </span></strong><code><strong><span>bash -n</span></strong></code><strong><span>?</span></strong></p><p><span>It checks script syntax without executing the script.</span></p><p><strong><span>Q6. Why use </span></strong><code><strong><span>grep -Eq</span></strong></code><strong><span>?</span></strong></p><p><span>It performs an extended regular-expression search and suppresses normal matching output, returning a status code that can be used in conditional statements.</span></p><p><strong><span>Q7. Why should scripts return proper exit codes?</span></strong></p><p><span>Exit codes allow other scripts and CI/CD workflows to identify success or failure automatically.</span></p><p><strong><span>Q8. How can a script be made independent of the current working directory?</span></strong></p><p><span>Resolve its own directory and construct file paths relative to that directory.</span></p><h2><span>13. Lab Completion</span></h2><p><strong><span>Status:</span></strong><span> Completed</span></p><p><strong><span>Tools:</span></strong><span> Bash, ShellCheck, Git, GitHub</span></p><p><strong><span>Key Activities:</span></strong></p><ul><li><p><span>Installed ShellCheck.</span></p></li><li><p><span>Checked Bash syntax.</span></p></li><li><p><span>Improved script quality.</span></p></li><li><p><span>Fixed relative path handling.</span></p></li><li><p><span>Tested execution from the repository directory.</span></p></li><li><p><span>Tested execution from </span><code><span>/tmp</span></code><span>.</span></p></li><li><p><span>Verified successful and failed exit-code behavior.</span></p></li><li><p><span>Committed and pushed the changes to GitHub.</span></p></li></ul><p><strong><span>Next Lab:</span></strong><span> Lab 05 – JSON Fundamentals</span></p><p><strong><span>Learning Path:</span></strong></p><p><span>Linux → Git → Bash → JSON → Python → REST APIs → Terraform → Cloud Networking → CI/CD → DevSecOps</span></p><!--EndFragment-->
</body>
</html>