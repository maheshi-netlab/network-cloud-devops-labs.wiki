# Lab 06 – Python Fundamentals for Network Engineers

## 1. Lab Overview

**Objective:** Learn Python fundamentals and apply them to network and firewall configuration validation.

In this lab, we practiced Python variables, data types, conditional statements, loops, functions, error handling, JSON file processing, and input validation.

We also developed an integrated Firewall Configuration Validator project.

**Environment:**
- OS: openSUSE Leap 15.5 (KodeKloud Sandbox)
- Python: 3.6.15
- Git: 2.35.3
- Data format: JSON
- Repository: `maheshi-netlab/network-cloud-devops-labs`

### Lab Objectives

- Understand Python fundamentals.
- Work with variables and data types.
- Use conditional statements.
- Automate repetitive checks using loops.
- Create reusable functions.
- Handle runtime errors and exceptions.
- Read firewall configuration from JSON.
- Validate hostname, management IP, and required services.
- Build a complete firewall configuration validator.

## 2. Why Python for Network Engineers?

Python is widely used in network engineering and security automation.

It can help automate:
- Firewall configuration checks.
- Network device configuration backups.
- API integration.
- DNS and connectivity testing.
- Routing information collection.
- Security policy validation.
- Cloud infrastructure management.

Python is also used with libraries such as Netmiko, Paramiko, Requests, and vendor-specific SDKs.

## 3. Python Environment

Check the installed Python version:

```bash
python3 --version
```

Our lab environment used:

```text
Python 3.6.15
```

Run Python interactively:

```bash
python3
```

Exit the Python interpreter:

```python
exit()
```

Execute a Python script:

```bash
python3 hello_network.py
```

**Important:** Python statements must be entered inside a Python file or Python interpreter, not directly at the Bash prompt.

## 4. Exercise 1 – Python Variables

### What is a Variable?

A variable stores a value that can be reused in a Python program.

### File

`labs/06-python-fundamentals/hello_network.py`

### Code

```python
hostname = "fw-lab-01"
management_ip = "192.168.1.10"
vendor = "Palo Alto"

print("Hostname:", hostname)
print("Management IP:", management_ip)
print("Vendor:", vendor)
```

### Execute

```bash
python3 labs/06-python-fundamentals/hello_network.py
```

### Expected Output

```text
Hostname: fw-lab-01
Management IP: 192.168.1.10
Vendor: Palo Alto
```

### Network Engineering Application

Variables can store:
- Firewall hostname.
- Management IP address.
- Device vendor.
- Interface names.
- DNS server addresses.

## 5. Exercise 2 – Python Data Types

Python supports different data types.

### File

`labs/06-python-fundamentals/data_types.py`

### Important Data Types

| Data Type | Example | Network Engineering Use |
|---|---|---|
| String | `"fw-lab-01"` | Hostname |
| Integer | `443` | Port number |
| Float | `99.5` | CPU utilization |
| Boolean | `True` | Firewall enabled status |
| List | `["SSH", "HTTPS"]` | Allowed services |
| Dictionary | `{"hostname": "fw-01"}` | Device configuration |

### Example

```python
hostname = "fw-lab-01"
port = 443
cpu_usage = 75.5
firewall_enabled = True

allowed_services = ["SSH", "HTTPS", "DNS"]

firewall = {
    "hostname": "fw-lab-01",
    "management_ip": "192.168.1.10"
}

print(type(hostname))
print(type(port))
print(type(cpu_usage))
print(type(firewall_enabled))
print(type(allowed_services))
print(type(firewall))
```

### Key Learning

Use `type()` to identify the data type of a variable.

Lists store multiple values, while dictionaries store information as key-value pairs.

## 6. Exercise 3 – Conditional Statements

### What are Conditional Statements?

Conditional statements allow Python to make decisions based on conditions.

Common keywords:
- `if`
- `elif`
- `else`

### File

`labs/06-python-fundamentals/firewall_policy.py`

### Example

```python
port = 443

if port == 443:
    print("ALLOW: HTTPS traffic")

elif port == 22:
    print("ALLOW: SSH traffic")

else:
    print("BLOCK: Port not permitted")
```

### Test Scenarios

| Port | Expected Result |
|---|---|
| 443 | ALLOW: HTTPS traffic |
| 22 | ALLOW: SSH traffic |
| 8080 | BLOCK: Port not permitted |

### Network Engineering Application

Conditional statements can be used to:
- Check firewall ports.
- Validate management protocols.
- Verify security policy parameters.
- Identify unexpected network configuration values.

## 7. Exercise 4 – Loops

### What is a Loop?

A loop repeats a block of code for multiple values.

Python supports `for` and `while` loops.

### File

`labs/06-python-fundamentals/firewall_port_checker.py`

### Example

```python
ports = [22, 443, 53, 80, 8080]

allowed_ports = [22, 443, 53]

for port in ports:

    if port in allowed_ports:
        print("PASS: Port", port, "is allowed")

    else:
        print("BLOCK: Port", port, "is not allowed")
```

### Expected Output

```text
PASS: Port 22 is allowed
PASS: Port 443 is allowed
PASS: Port 53 is allowed
BLOCK: Port 80 is not allowed
BLOCK: Port 8080 is not allowed
```

### Network Engineering Application

Loops can automate repetitive tasks across:
- Multiple firewall rules.
- Multiple network devices.
- IP address lists.
- DNS server lists.
- Security group configurations.

## 8. Exercise 5 – Python Functions

### What is a Function?

A function is a reusable block of code designed to perform a specific task.

Functions help reduce code duplication and improve readability.

### File

`labs/06-python-fundamentals/firewall_functions.py`

### Example

```python
def validate_firewall_port(port, allowed_ports):

    if port in allowed_ports:
        print("PASS: Port", port, "is allowed")

    else:
        print("BLOCK: Port", port, "is not allowed")


allowed_ports = [22, 443, 53]

validate_firewall_port(22, allowed_ports)
validate_firewall_port(443, allowed_ports)
validate_firewall_port(80, allowed_ports)
validate_firewall_port(8080, allowed_ports)
```

### Expected Output

```text
PASS: Port 22 is allowed
PASS: Port 443 is allowed
BLOCK: Port 80 is not allowed
BLOCK: Port 8080 is not allowed
```

### Important Concepts

| Concept | Description |
|---|---|
| `def` | Defines a function |
| Parameter | Input received by a function |
| Function call | Executes a function |
| Return | Sends a result back to the caller |

### Network Engineering Application

Functions can be created for:
- Firewall rule validation.
- IP address validation.
- DNS checks.
- API authentication.
- Device connectivity checks.

## 9. Exercise 6 – Error Handling

### What is Exception Handling?

Exception handling allows a Python program to handle errors without unexpectedly terminating.

Python uses:
- `try`
- `except`
- `else`
- `finally`

### File

`labs/06-python-fundamentals/error_handling.py`

### Example

```python
import json

try:
    with open("firewall.json", "r") as file:
        config = json.load(file)

    print("Configuration loaded successfully")

except FileNotFoundError:
    print("ERROR: Configuration file not found")

except json.JSONDecodeError:
    print("ERROR: Invalid JSON configuration")

print("Script execution continues")
```

### Important Exceptions

| Exception | Meaning |
|---|---|
| FileNotFoundError | Requested file does not exist |
| JSONDecodeError | JSON data is invalid |
| KeyError | Requested dictionary key is missing |
| ValueError | Value has an inappropriate format |

### Lab Testing

We tested a missing configuration file.

Expected output:

```text
ERROR: Configuration file not found
Script execution continues
```

The script handled the missing file and continued execution.

### Network Engineering Application

Error handling is important when:
- Reading firewall configuration files.
- Communicating with network device APIs.
- Connecting to remote devices.
- Processing JSON responses.
- Handling authentication failures.

## 10. Integrated Project – Firewall Configuration Validator

This was the main project completed during Lab 06.

### Project Objective

Create a Python application that reads firewall configuration from JSON and validates important configuration parameters.

### Project Structure

```text
labs/
└── 06-python-fundamentals/
    ├── hello_network.py
    ├── data_types.py
    ├── firewall_policy.py
    ├── firewall_port_checker.py
    ├── firewall_functions.py
    ├── error_handling.py
    └── project/
        ├── firewall.json
        └── firewall_validator.py
```

## 11. Firewall JSON Configuration

### File

`labs/06-python-fundamentals/project/firewall.json`

### Configuration

```json
{
  "hostname": "fw-prod-01",
  "management_ip": "192.168.1.10",
  "vendor": "Palo Alto",
  "enabled": true,
  "allowed_services": [
    "SSH",
    "HTTPS",
    "DNS"
  ]
}
```

### Configuration Explanation

| Parameter | Description |
|---|---|
| hostname | Firewall hostname |
| management_ip | Firewall management IP |
| vendor | Firewall vendor |
| enabled | Firewall enabled status |
| allowed_services | Required permitted services |

## 12. Firewall Configuration Validator

### File

`labs/06-python-fundamentals/project/firewall_validator.py`

### Final Code

```python
import json
import sys
import ipaddress


def load_firewall_config(file_path):

    try:
        with open(file_path, "r") as file:
            config = json.load(file)

        return config

    except FileNotFoundError:
        print("FAIL: Configuration file not found")
        return None

    except json.JSONDecodeError:
        print("FAIL: Invalid JSON configuration")
        return None


def validate_hostname(config):

    if config.get("hostname"):
        print("PASS: Hostname configured")
        return True

    print("FAIL: Hostname missing")
    return False


def validate_management_ip(config):

    try:
        ipaddress.ip_address(config.get("management_ip", ""))
        print("PASS: Management IP is valid")
        return True

    except ValueError:
        print("FAIL: Management IP is invalid")
        return False


def validate_services(config):

    required_services = ["SSH", "HTTPS", "DNS"]

    configured_services = config.get("allowed_services", [])

    success = True

    for service in required_services:

        if service in configured_services:
            print("PASS:", service, "configured")

        else:
            print("FAIL:", service, "missing")
            success = False

    return success


def main():

    file_path = "labs/06-python-fundamentals/project/firewall.json"

    config = load_firewall_config(file_path)

    if config is None:
        sys.exit(1)

    results = []

    results.append(validate_hostname(config))
    results.append(validate_management_ip(config))
    results.append(validate_services(config))

    if all(results):
        print("FIREWALL CONFIGURATION VALIDATION SUCCESSFUL")
        sys.exit(0)

    else:
        print("FIREWALL CONFIGURATION VALIDATION FAILED")
        sys.exit(1)


if __name__ == "__main__":
    main()
```

## 13. Understanding the Integrated Project

### Import Required Modules

```python
import json
import sys
import ipaddress
```

| Module | Purpose |
|---|---|
| `json` | Reads JSON configuration |
| `sys` | Controls program exit status |
| `ipaddress` | Validates IP addresses |

### Load Configuration

```python
config = json.load(file)
```

Reads JSON and converts it into Python objects.

### Validate Hostname

```python
if config.get("hostname"):
```

Checks whether the hostname is present and non-empty.

### Validate Management IP

```python
ipaddress.ip_address(config.get("management_ip", ""))
```

Checks whether the management IP is a valid IPv4 or IPv6 address.

### Validate Required Services

```python
required_services = ["SSH", "HTTPS", "DNS"]
```

Checks whether all required services are present in the configuration.

### Aggregate Validation Results

```python
if all(results):
```

Returns true only when all validation results are true.

### Program Exit Status

```python
sys.exit(0)
```

Indicates successful validation.

```python
sys.exit(1)
```

Indicates failed validation.

## 14. Testing the Integrated Project

### Test 1 – Valid Configuration

Execute from the repository root:

```bash
python3 labs/06-python-fundamentals/project/firewall_validator.py
```

Expected output:

```text
PASS: Hostname configured
PASS: Management IP is valid
PASS: SSH configured
PASS: HTTPS configured
PASS: DNS configured
FIREWALL CONFIGURATION VALIDATION SUCCESSFUL
```

Exit code: `0`

### Test 2 – Invalid Management IP

We changed the management IP to:

```json
"management_ip": "999.999.999.999"
```

Expected result:

```text
FAIL: Management IP is invalid
FIREWALL CONFIGURATION VALIDATION FAILED
```

Exit code: `1`

### Test 3 – Missing Required Service

We removed HTTPS from the configuration.

Expected result:

```text
PASS: SSH configured
FAIL: HTTPS missing
PASS: DNS configured
FIREWALL CONFIGURATION VALIDATION FAILED
```

Exit code: `1`

### Test 4 – Missing Configuration File

We tested the script with a missing JSON file.

Expected result:

```text
FAIL: Configuration file not found
```

Exit code: `1`

### Test 5 – Invalid JSON

We deliberately introduced a JSON syntax error by removing a required comma.

Expected result:

```text
FAIL: Invalid JSON configuration
```

Exit code: `1`

### Final Positive Test

After restoring the valid configuration, we executed the validator again.

**Result:** All validation checks passed.

## 15. Common Troubleshooting

### Issue 1 – Python command not found

Check:

```bash
python3 --version
```

Use `python3` to execute scripts in our Linux sandbox.

### Issue 2 – FileNotFoundError

Check the current directory:

```bash
pwd
```

Verify the file path:

```bash
ls -l labs/06-python-fundamentals/project/
```

### Issue 3 – JSONDecodeError

Check:
- Missing commas.
- Incorrect quotation marks.
- Missing closing braces.
- Invalid Boolean values.

### Issue 4 – ValueError during IP validation

Check whether the management IP is a valid IPv4 or IPv6 address.

Example:

```python
import ipaddress

ipaddress.ip_address("192.168.1.10")
```

### Issue 5 – KeyError

Use dictionary `.get()` when a key may be missing.

Example:

```python
hostname = config.get("hostname")
```

This avoids an immediate KeyError when the key is absent.

## 16. Network Security Engineering Use Cases

### Firewall Configuration Automation

Python can validate:
- Firewall hostname.
- Management IP.
- Required services.
- Security parameters.

### Cisco SSE and Linux CGS Operations

Python can be extended to:
- Parse strongSwan status output.
- Analyze Linux routing information.
- Process BIND DNS logs.
- Analyze firewall logs.
- Validate configuration files.
- Generate troubleshooting reports.

### Cloud Networking

Python can be used with cloud SDKs and REST APIs to:
- Retrieve security group configurations.
- Inspect Azure NSG rules.
- Validate cloud network settings.
- Generate infrastructure reports.

These are future applications of the concepts learned, not features implemented in this lab.

## 17. GitHub Repository Update

Created the following files:

```text
labs/06-python-fundamentals/
```

The exercises and integrated firewall validator were committed and pushed.

**Commit:** `c3363a2`

**Commit message:**

```text
Lab 06: Add Python fundamentals and firewall validator
```

Repository:

https://github.com/maheshi-netlab/network-cloud-devops-labs/tree/main/labs/06-python-fundamentals

## 18. Key Learning Outcomes

After completing Lab 06, I learned:

- Python variables and data types.
- Lists and dictionaries.
- Conditional statements.
- For loops.
- Reusable functions.
- Exception handling.
- Reading JSON using Python.
- Validating IP addresses using `ipaddress`.
- Validating firewall services.
- Aggregating validation results.
- Returning meaningful exit codes.
- Building an integrated Python automation project.
- Testing valid and invalid configurations.

## 19. Interview and KT Questions

**Q1. Why is Python useful for network automation?**

Python provides libraries and APIs to automate network configuration, monitoring, troubleshooting, and security validation.

**Q2. What is the difference between a list and a dictionary?**

A list stores an ordered collection of values. A dictionary stores key-value pairs.

**Q3. What is the difference between `if` and `for`?**

`if` performs conditional decision-making. `for` repeats code over an iterable.

**Q4. What is a Python function?**

A reusable block of code that performs a specific task.

**Q5. What is exception handling?**

It allows a program to handle runtime errors using mechanisms such as `try` and `except`.

**Q6. What is the purpose of the `ipaddress` module?**

It provides functionality to work with and validate IPv4 and IPv6 addresses and networks.

**Q7. What is the difference between `json.load()` and `json.loads()`?**

`json.load()` reads JSON from a file-like object, whereas `json.loads()` parses a JSON string.

**Q8. Why do we use `sys.exit(1)`?**

It terminates the program with a non-zero exit status, indicating failure to the operating system or automation pipeline.

**Q9. What is the purpose of `if __name__ == "__main__":`?**

It ensures that the `main()` function runs when the script is executed directly, rather than when it is imported as a module.

**Q10. How can Python help troubleshoot firewall issues?**

Python can collect device information, parse logs, validate configuration, process API responses, and generate reports.

## 20. Lab Completion

**Status:** Completed

**Exercises Completed:**
1. Python variables.
2. Python data types.
3. Conditional statements.
4. Loops.
5. Functions.
6. Error handling.
7. Integrated firewall configuration validator.

**Main Project:** Firewall Configuration Validator

**Repository:** `network-cloud-devops-labs`

**Next Lab:** Lab 07 – REST API Fundamentals for Network Engineers

**Learning Path:**

Linux → Git → Bash → JSON → Python → REST APIs → Network Automation → Terraform → Cloud Networking → CI/CD → DevSecOps