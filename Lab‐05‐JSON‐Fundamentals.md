# Lab 05 – JSON Fundamentals

## 1. Lab Overview

**Objective:** Understand JSON structure and learn how to read, parse, and validate network configuration data using Python.

In this lab, we created JSON configuration files and Python scripts to read firewall configuration parameters and validate required services.

**Environment:**
- OS: openSUSE Leap 15.5 (KodeKloud Sandbox)
- Python: 3.6.15
- Git: 2.35.3
- Data format: JSON
- Repository: `maheshi-netlab/network-cloud-devops-labs`

### Lab Objectives

- Understand JSON syntax and structure.
- Learn JSON objects, arrays, strings, numbers, and Boolean values.
- Create network configuration using JSON.
- Read JSON files using Python.
- Understand `json.load()`.
- Validate required firewall services.
- Test valid and invalid configurations.

## 2. What is JSON?

JSON stands for JavaScript Object Notation.

It is a lightweight data-interchange format used to store and exchange structured information.

JSON is widely used in:
- REST APIs.
- Network device configuration.
- Firewall management APIs.
- Cloud infrastructure automation.
- Configuration management.
- Application development.

### Why Network Engineers Need JSON

Modern network and security platforms expose configuration and operational information through APIs.

Examples:
- Firewall policies.
- Security group rules.
- Network interfaces.
- Routing information.
- DNS configuration.
- VPN settings.

JSON provides a structured way to represent this information.

## 3. JSON Data Types

JSON supports the following data types:

| Data Type | Example | Description |
|---|---|---|
| String | `"firewall"` | Text value |
| Number | `443` | Numeric value |
| Boolean | `true` | True or false |
| Object | `{"hostname":"fw-01"}` | Key-value collection |
| Array | `["SSH","HTTPS"]` | Ordered collection |
| Null | `null` | No value |

### JSON Object Example

```json
{
  "hostname": "fw-lab-01",
  "management_ip": "192.168.1.10",
  "enabled": true
}
```

An object contains key-value pairs.

### JSON Array Example

```json
{
  "allowed_services": [
    "SSH",
    "HTTPS",
    "DNS"
  ]
}
```

An array stores multiple values in an ordered list.

## 4. Create Network Configuration in JSON

Created the following file:

**File:** `labs/05-json-fundamentals/network-config.json`

### Configuration

```json
{
  "environment": "lab",
  "device_type": "firewall",
  "hostname": "fw-lab-01",
  "management_protocol": "SSH",
  "dns": {
    "primary": "208.67.222.222",
    "secondary": "208.67.220.220"
  },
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
| environment | Identifies the environment |
| device_type | Identifies the device type |
| hostname | Firewall hostname |
| management_protocol | Management protocol |
| dns.primary | Primary DNS resolver |
| dns.secondary | Secondary DNS resolver |
| allowed_services | List of permitted services |

### Nested JSON Objects

The `dns` field contains another JSON object:

```json
"dns": {
  "primary": "208.67.222.222",
  "secondary": "208.67.220.220"
}
```

Nested objects allow related configuration parameters to be grouped together.

## 5. Reading JSON Using Python

Python provides a built-in module called `json` for handling JSON data.

### Important JSON Functions

| Function | Purpose |
|---|---|
| `json.load()` | Read JSON from a file |
| `json.loads()` | Parse JSON from a string |
| `json.dump()` | Write JSON data to a file |
| `json.dumps()` | Convert Python data into a JSON string |

### Create Python Script

**File:** `labs/05-json-fundamentals/read_network_config.py`

```python
import json

with open("labs/05-json-fundamentals/network-config.json", "r") as file:
    config = json.load(file)

print("Firewall Hostname:", config["hostname"])
print("Primary DNS:", config["dns"]["primary"])

print("Allowed Services:")

for service in config["allowed_services"]:
    print("-", service)
```

### Execute the Script

From the repository root:

```bash
python3 labs/05-json-fundamentals/read_network_config.py
```

### Expected Output

```text
Firewall Hostname: fw-lab-01
Primary DNS: 208.67.222.222
Allowed Services:
- SSH
- HTTPS
- DNS
```

### Understanding the Code

**Import JSON module**

```python
import json
```

Imports Python's built-in JSON module.

**Open the JSON file**

```python
with open("labs/05-json-fundamentals/network-config.json", "r") as file:
```

Opens the configuration file in read mode.

**Parse JSON**

```python
config = json.load(file)
```

Reads the JSON file and converts it into Python objects.

**Access nested values**

```python
config["dns"]["primary"]
```

Accesses the primary DNS value inside the nested `dns` object.

**Loop through services**

```python
for service in config["allowed_services"]:
    print("-", service)
```

Iterates through the allowed services array.

## 6. Firewall Service Validation

The next exercise was to validate whether the firewall configuration contains the required services.

### Required Services

- SSH
- HTTPS
- DNS

### Create Python Script

**File:** `labs/05-json-fundamentals/validate_firewall_services.py`

```python
import json
import sys

with open("labs/05-json-fundamentals/network-config.json", "r") as file:
    config = json.load(file)

required_services = ["SSH", "HTTPS", "DNS"]

configured_services = config["allowed_services"]

failures = 0

for service in required_services:
    if service in configured_services:
        print("PASS:", service, "is configured")
    else:
        print("FAIL:", service, "is missing")
        failures += 1

if failures == 0:
    print("VALIDATION SUCCESSFUL")
    sys.exit(0)
else:
    print("VALIDATION FAILED:", failures, "issue(s)")
    sys.exit(1)
```

### Execute the Script

```bash
python3 labs/05-json-fundamentals/validate_firewall_services.py
```

### Expected Successful Output

```text
PASS: SSH is configured
PASS: HTTPS is configured
PASS: DNS is configured
VALIDATION SUCCESSFUL
```

## 7. Positive and Negative Testing

Testing both valid and invalid configurations helps confirm that validation logic works correctly.

### Test 1 – Valid Configuration

The configuration contains all required services:

```json
"allowed_services": [
  "SSH",
  "HTTPS",
  "DNS"
]
```

Expected result:

```text
VALIDATION SUCCESSFUL
```

Exit code:

```text
0
```

### Test 2 – Invalid Configuration

We deliberately removed HTTPS from the configuration.

Modified example:

```json
"allowed_services": [
  "SSH",
  "DNS"
]
```

Expected result:

```text
PASS: SSH is configured
FAIL: HTTPS is missing
PASS: DNS is configured
VALIDATION FAILED: 1 issue(s)
```

Exit code:

```text
1
```

### Test 3 – Restore Configuration

We restored HTTPS and executed the validation script again.

Expected result:

```text
VALIDATION SUCCESSFUL
```

This confirmed that the script correctly detects missing services and passes when the required services are restored.

## 8. JSON vs Python Dictionary

JSON and Python dictionaries look similar, but they are not identical.

| JSON | Python |
|---|---|
| `true` | `True` |
| `false` | `False` |
| `null` | `None` |
| Double-quoted strings | Single or double-quoted strings |
| JSON object | Python dictionary |

Example JSON:

```json
{
  "enabled": true,
  "hostname": "fw-lab-01"
}
```

Equivalent Python dictionary:

```python
config = {
    "enabled": True,
    "hostname": "fw-lab-01"
}
```

When Python reads JSON using `json.load()`, it converts JSON values into corresponding Python data types.

## 9. Common Troubleshooting

### Issue 1 – Invalid JSON syntax

Common mistakes:
- Missing commas.
- Missing quotation marks.
- Incorrect brackets.
- Using single quotes for JSON strings.
- Using `True` instead of `true`.

Correct JSON:

```json
{
  "hostname": "fw-lab-01",
  "enabled": true
}
```

### Issue 2 – FileNotFoundError

Possible reason: Incorrect file path or running the script from a different directory.

Check:

```bash
pwd
ls -l labs/05-json-fundamentals/
```

### Issue 3 – KeyError

Possible reason: The requested JSON key does not exist.

Example:

```python
print(config["hostname"])
```

Verify that the JSON file contains the `hostname` key.

### Issue 4 – JSONDecodeError

Possible reason: The JSON file contains invalid syntax.

Use a JSON validation tool or inspect the file carefully.

### Issue 5 – Incorrect service validation

Check:
- Service names.
- Capitalization.
- JSON array contents.
- Required service list.

The validation performed in this lab uses exact string matching.

## 10. Network Security Engineering Use Cases

JSON fundamentals are essential for modern network automation.

### Firewall Automation

Read firewall configuration and validate:
- Allowed services.
- Management protocols.
- Device information.
- Security parameters.

### Cisco SSE Automation

JSON is commonly used when working with APIs to exchange structured configuration and operational information.

Potential applications include:
- Retrieving policy information.
- Processing API responses.
- Validating configuration data.
- Generating operational reports.

### Cloud Networking

JSON is used in many cloud API responses and configuration workflows.

Examples:
- AWS network resource information.
- Azure networking resources.
- Security group configuration.
- Cloud firewall policy data.

These are potential applications of the concepts learned; they were not implemented as API integrations in this lab.

## 11. GitHub Repository Update

Created the following files:

```text
labs/
└── 05-json-fundamentals/
    ├── network-config.json
    ├── read_network_config.py
    └── validate_firewall_services.py
```

**Commit:** `1d1104a`

**Commit message:**

```text
Lab 05: Add JSON fundamentals and firewall validation
```

Repository:

https://github.com/maheshi-netlab/network-cloud-devops-labs/tree/main/labs/05-json-fundamentals

## 12. Key Learning Outcomes

After completing Lab 05, I learned:

- What JSON is and why it is used.
- JSON objects, arrays, strings, numbers, Booleans, and null.
- How nested JSON objects work.
- How to create network configuration using JSON.
- How to read JSON files using Python.
- How `json.load()` works.
- How to access nested JSON values.
- How to iterate through JSON arrays.
- How to validate required firewall services.
- How to perform positive and negative testing.
- How Python converts JSON data into Python objects.

## 13. Interview and KT Questions

**Q1. What is JSON?**

JSON is a lightweight data-interchange format used to represent structured data.

**Q2. Why is JSON important for network automation?**

It provides a structured format for configuration data and API communication.

**Q3. What is the difference between `json.load()` and `json.loads()`?**

`json.load()` reads JSON from a file-like object. `json.loads()` parses a JSON string.

**Q4. What is the difference between a JSON object and an array?**

An object contains key-value pairs. An array contains an ordered collection of values.

**Q5. How do you access a nested JSON value in Python?**

Use chained dictionary access, for example:

```python
config["dns"]["primary"]
```

**Q6. What is JSONDecodeError?**

It is an exception raised when Python cannot parse invalid JSON data.

**Q7. What happens when a required service is missing?**

The validation script reports the missing service and exits with status code 1.

**Q8. Where is JSON used in cloud networking?**

JSON is commonly used in cloud APIs, resource configuration, automation tools, and API responses.

## 14. Lab Completion

**Status:** Completed

**Files Created:**
- `network-config.json`
- `read_network_config.py`
- `validate_firewall_services.py`

**Key Activities:**
- Created firewall configuration in JSON.
- Read JSON using Python.
- Accessed nested JSON values.
- Iterated through allowed services.
- Validated required firewall services.
- Tested valid and invalid configurations.
- Verified success and failure exit codes.
- Committed and pushed the lab to GitHub.

**Next Lab:** Lab 06 – Python Fundamentals

**Learning Path:**

Linux → Git → Bash → JSON → Python → REST APIs → Terraform → Cloud Networking → CI/CD → DevSecOps
