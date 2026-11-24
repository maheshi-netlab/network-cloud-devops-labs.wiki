# Lab 08 – Python REST API Automation for Network Security

## 1. Lab Overview

This lab demonstrates how Python can be used to interact with REST APIs, retrieve JSON data, validate firewall configurations, identify security policy risks, generate security reports, and automate security checks through GitHub Actions.

The project combines Python programming, REST API fundamentals, JSON processing, network security validation, logging, unit testing, and CI/CD automation.

### Lab Environment

| Component | Details |
|---|---|
| Platform | KodeKloud Sandbox |
| Operating System | openSUSE Leap 15.5 |
| Python Version | 3.6.15 |
| Git Version | 2.35.3 |
| Requests Library | 2.27.1 |
| API Testing Service | JSONPlaceholder |
| CI/CD Platform | GitHub Actions |
| Repository | network-cloud-devops-labs |

## 2. Learning Objectives

By completing this lab, we learned how to:

- Understand REST API communication.
- Perform HTTP GET, POST, PUT, PATCH and DELETE requests.
- Use Python Requests to communicate with REST APIs.
- Understand HTTP headers and status codes.
- Understand API authentication using Bearer tokens.
- Read and validate JSON responses.
- Analyze firewall policies using Python.
- Validate management IP addresses and network CIDRs.
- Identify insecure firewall rules.
- Generate automated security reports.
- Implement Python logging and exception handling.
- Write unit tests using Python unittest.
- Integrate Python validation into GitHub Actions.
- Build a foundation for network security automation.

## 3. Project Architecture

The project uses a test REST API and a local mock firewall configuration.

### Architecture Diagram

```text
                 Python Security Automation
                            |
             +--------------+--------------+
             |                             |
       REST API Client              Local Firewall Data
             |                             |
             v                             v
      JSONPlaceholder API          firewall_policies.json
             |                             |
             v                             v
       HTTP Response                JSON Configuration
             |                             |
             v                             v
       JSON Parsing                 Policy Analysis
             |                             |
             +--------------+--------------+
                            |
                            v
                  Security Analyzer
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
          Logging        Validation      Reporting
             |              |              |
             +--------------+--------------+
                            |
                            v
                    Security Reports
                            |
                            v
                      GitHub Actions
                        CI Pipeline
```

### Architecture Components

| Component | Description |
|---|---|
| REST API Client | Sends HTTP requests to the test API |
| JSONPlaceholder | Provides test API responses |
| Local Firewall Data | Stores mock firewall policies |
| JSON Parser | Reads and processes JSON data |
| Security Analyzer | Analyzes firewall rules |
| Validation | Checks IP addresses and network CIDRs |
| Logging | Records execution events |
| Reporting | Generates security reports |
| GitHub Actions | Automates validation and unit tests |

**Important:** JSONPlaceholder is used as a test API. Firewall policies are read from a local JSON file. This project is not yet connected to a live Palo Alto firewall API.

## 4. REST API Fundamentals

REST stands for Representational State Transfer.

A REST API allows applications to communicate with each other over HTTP.

### Important HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| POST | Create a resource |
| PUT | Replace an existing resource |
| PATCH | Update part of a resource |
| DELETE | Delete a resource |

### Example API Endpoint

```text
https://jsonplaceholder.typicode.com/posts/1
```

### GET Request

```bash
curl -i https://jsonplaceholder.typicode.com/posts/1
```

### POST Request

```bash
curl -X POST \
https://jsonplaceholder.typicode.com/posts \
-H "Content-Type: application/json" \
-d '{"title":"Firewall Lab","body":"Testing REST API","userId":1}'
```

JSONPlaceholder simulates API operations. Created or updated resources are not permanently persisted.

### Network Security Use Case

Network security engineers can use REST APIs to:

- Retrieve firewall configurations.
- Query security policies.
- Retrieve device health information.
- Automate configuration audits.
- Collect security events.
- Integrate network devices with automation platforms.

## 5. HTTP Status Codes

HTTP status codes indicate the result of an API request.

| Status Code | Meaning | Description |
|---|---|---|
| 200 | OK | Request successful |
| 201 | Created | Resource created |
| 204 | No Content | Request successful without response body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required or invalid |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Requested resource not found |
| 500 | Internal Server Error | Server-side error |

### Test a Missing API Resource

```bash
curl -i https://jsonplaceholder.typicode.com/posts/9999
```

Expected result:

```text
HTTP 404 Not Found
```

### Python HTTP Status Handling

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/9999"

response = requests.get(url)

if response.status_code == 200:
    print("API request successful")

elif response.status_code == 404:
    print("Resource not found")

else:
    print("HTTP Error:", response.status_code)
```

Understanding HTTP status codes is important when troubleshooting API connectivity and authentication issues.

## 6. HTTP Headers

HTTP headers provide additional information about an HTTP request or response.

### Important HTTP Headers

| Header | Purpose |
|---|---|
| Accept | Specifies acceptable response formats |
| Content-Type | Specifies the format of the message body |
| Authorization | Provides authentication credentials |
| User-Agent | Identifies the client application |
| Host | Identifies the target server |

### Example Custom Headers

```bash
curl -H "Accept: application/json" \
-H "User-Agent: Network-Security-Lab" \
https://jsonplaceholder.typicode.com/posts/1
```

### Accept vs Content-Type

**Accept**

Specifies the response format that the client expects from the server.

Example:

```text
Accept: application/json
```

**Content-Type**

Specifies the format of the request or response body.

Example:

```text
Content-Type: application/json
```

### Network Security Relevance

When troubleshooting firewall management APIs, verify:

- Correct API endpoint.
- HTTP method.
- Required headers.
- Authorization header.
- Content-Type.
- HTTP response status.

## 7. Python Requests Library

The Python Requests library simplifies HTTP communication.

### Install Requests

```bash
python3 -m pip install "requests==2.27.1"
```

### Verify Installation

```bash
python3 -m pip show requests
```

### Python GET Request

Create the file:

`api_get_request.py`

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

response = requests.get(url)

print("HTTP Status:", response.status_code)

data = response.json()

print("Post ID:", data["id"])
print("User ID:", data["userId"])
print("Title:", data["title"])
print("Body:", data["body"])
```

Execute:

```bash
python3 api_get_request.py
```

### Project Dependency File

File:

`requirements.txt`

```text
requests==2.27.1
```

Install dependencies using:

```bash
python3 -m pip install -r requirements.txt
```

## 8. API Authentication

API authentication verifies the identity of the application or user accessing an API.

Common authentication methods include:

- Basic Authentication.
- API Keys.
- Bearer Token Authentication.
- OAuth 2.0.

### Bearer Token Authentication

A Bearer token is commonly supplied in the HTTP Authorization header.

Example:

```text
Authorization: Bearer YOUR_API_TOKEN
```

### Python Authentication Example

Create:

`api_authentication.py`

```python
import os
import requests

token = os.getenv("FIREWALL_API_TOKEN")

if not token:
    print("API token is missing")

else:
    headers = {
        "Authorization": "Bearer " + token,
        "Accept": "application/json"
    }

    response = requests.get(
        "https://jsonplaceholder.typicode.com/posts/1",
        headers=headers
    )

    print("HTTP Status:", response.status_code)
```

### Configure Environment Variable

```bash
export FIREWALL_API_TOKEN="your_test_token"
```

### Security Best Practices

- Never hardcode API credentials in Python scripts.
- Never commit API tokens to GitHub.
- Use environment variables or GitHub Actions Secrets.
- Use HTTPS for API communication.
- Rotate credentials according to organizational policy.
- Apply least-privilege permissions to API accounts.

**Important:** JSONPlaceholder does not enforce Bearer token authentication. This exercise demonstrates how to construct an authenticated request, not how to validate a real API token.

## 9. Firewall Configuration and Policy Analysis

The project uses a mock firewall configuration stored in JSON format.

File:

`data/firewall_policies.json`

### Firewall Configuration

```json
{
  "firewall": {
    "hostname": "PA-FW-PROD-01",
    "management_ip": "192.168.1.10",
    "vendor": "Palo Alto",
    "environment": "production"
  },
  "policies": [
    {
      "rule_id": 101,
      "name": "Allow-HTTPS",
      "source": "192.168.10.0/24",
      "destination": "10.10.10.0/24",
      "service": "HTTPS",
      "port": 443,
      "action": "allow",
      "enabled": true
    },
    {
      "rule_id": 102,
      "name": "Allow-SSH",
      "source": "192.168.20.0/24",
      "destination": "10.10.20.10/32",
      "service": "SSH",
      "port": 22,
      "action": "allow",
      "enabled": true
    },
    {
      "rule_id": 103,
      "name": "Block-Telnet",
      "source": "any",
      "destination": "any",
      "service": "TELNET",
      "port": 23,
      "action": "deny",
      "enabled": true
    }
  ]
}
```

### Configuration Fields

| Field | Description |
|---|---|
| hostname | Firewall hostname |
| management_ip | Firewall management IP |
| vendor | Firewall vendor |
| environment | Deployment environment |
| rule_id | Unique policy identifier |
| source | Source IP or network |
| destination | Destination IP or network |
| service | Application or network service |
| port | Service port |
| action | Allow or deny |
| enabled | Policy enabled status |

### Policy Analysis Logic

| Condition | Severity | Result |
|---|---|---|
| Enabled Telnet allow rule | CRITICAL | Insecure service permitted |
| Telnet deny rule | SECURE | Telnet traffic denied |
| Other policies | INFO | Policy reviewed |

The analyzer identifies an enabled Telnet allow rule as a critical security finding.

## 10. IP Address and Network Validation

Python provides the `ipaddress` module to validate IP addresses and CIDR networks.

### Management IP Validation

```python
import ipaddress

management_ip = "192.168.1.10"

try:
    ipaddress.ip_address(management_ip)
    print("Valid management IP")

except ValueError:
    print("Invalid management IP")
```

### Network CIDR Validation

```python
import ipaddress

network = "192.168.10.0/24"

try:
    ipaddress.ip_network(network, strict=False)
    print("Valid network")

except ValueError:
    print("Invalid network")
```

### Example Valid and Invalid Networks

| Network | Result |
|---|---|
| 192.168.10.0/24 | Valid |
| 10.10.10.0/24 | Valid |
| 172.16.1.10/32 | Valid |
| 192.168.1.0/99 | Invalid |

The project validates:

- Firewall management IP addresses.
- Policy source networks.
- Policy destination networks.
- Wildcard network values such as `any`.

The wildcard value `any` is handled separately from IP/CIDR validation.

## 11. Integrated Security Analyzer

The integrated analyzer combines API connectivity testing and local firewall policy analysis.

Main file:

`integrated_security_analyzer.py`

### Main Functions

1. Check test API connectivity.
2. Load local firewall configuration.
3. Read firewall policy information.
4. Analyze firewall security rules.
5. Identify enabled Telnet allow rules.
6. Classify policy findings.
7. Generate a timestamped security report.
8. Record execution events in the log file.

### Integrated Processing Flow

```text
       Start Security Analyzer
                  |
                  v
        Test API Connectivity
                  |
                  v
       Load Firewall JSON Data
                  |
                  v
        Analyze Firewall Rules
                  |
                  v
        Classify Policy Findings
                  |
                  v
       Generate Security Report
                  |
                  v
          Write Application Logs
                  |
                  v
             End Process
```

### Generated Files

| File | Purpose |
|---|---|
| reports/integrated_security_report.txt | Integrated security report |
| reports/security_automation.log | Application execution log |
| reports/firewall_security_report.txt | Firewall policy analysis report |

### Example Security Report Summary

| Metric | Result |
|---|---:|
| Total policies | 3 |
| Critical findings | 0 |
| Secure findings | 1 |
| Informational findings | 2 |

The summary represents the original mock configuration where Telnet is denied.

## 12. Python Logging and Exception Handling

Logging helps troubleshoot automation scripts and maintain execution records.

### Python Logging Levels

| Level | Purpose |
|---|---|
| DEBUG | Detailed troubleshooting information |
| INFO | Normal application activity |
| WARNING | Potential issues |
| ERROR | Application errors |
| CRITICAL | Serious failures |

### Logging Example

```python
import logging

logging.basicConfig(
    filename="reports/security_automation.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Security analyzer started")
logging.warning("Potential security issue detected")
logging.error("API request failed")
```

### Exception Handling

The project handles common failures such as:

- Missing configuration files.
- Invalid JSON configuration.
- Missing JSON fields.
- Invalid IP addresses.
- API communication errors.
- Unexpected configuration structures.

Example:

```python
try:
    with open("data/firewall_policies.json", "r") as file:
        print(file.read())

except FileNotFoundError:
    print("Configuration file not found")

except Exception as error:
    print("Unexpected error:", error)
```

Logging and exception handling improve troubleshooting and operational visibility.

## 13. Unit Testing with Python unittest

Unit testing verifies that individual functions behave as expected.

Test file:

`test_firewall_analyzer.py`

### Test Cases

| Test Case | Expected Result |
|---|---|
| Enabled Telnet allow rule | CRITICAL |
| Telnet deny rule | SECURE |
| HTTPS rule | INFO |

### Execute Unit Tests

```bash
python3 -m unittest -v test_firewall_analyzer.py
```

### Expected Output

```text
test_https_is_informational ... ok
test_telnet_allow_is_critical ... ok
test_telnet_deny_is_secure ... ok

Ran 3 tests

OK
```

All three firewall analyzer unit tests passed in the KodeKloud sandbox.

### Why Unit Testing Matters

- Detects coding errors early.
- Validates security analysis logic.
- Prevents regression after code changes.
- Improves automation reliability.
- Supports CI/CD integration.

## 14. GitHub Actions CI/CD Integration

The existing GitHub Actions workflow was extended to include Python security automation testing.

Workflow file:

`.github/workflows/network-security-validation.yml`

### Pipeline Execution Steps

1. Checkout repository.
2. Run existing network configuration validation.
3. Set up Python 3.10.
4. Install Python dependencies.
5. Prepare the reports directory.
6. Run firewall analyzer unit tests.

### Python Workflow Configuration

```yaml
- name: Setup Python
  uses: actions/setup-python@v5
  with:
    python-version: '3.10'

- name: Install Python Dependencies
  run: python -m pip install -r requirements.txt
  working-directory: labs/08-python-rest-api-automation

- name: Prepare Report Directory
  run: mkdir -p reports
  working-directory: labs/08-python-rest-api-automation

- name: Run Firewall Analyzer Unit Tests
  run: python -m unittest -v test_firewall_analyzer.py
  working-directory: labs/08-python-rest-api-automation
```

### CI/CD Execution Flow

```text
              Developer Push
                    |
                    v
                GitHub Repo
                    |
                    v
              GitHub Actions
                    |
                    v
             Checkout Repository
                    |
                    v
          Network Configuration Test
                    |
                    v
              Setup Python
                    |
                    v
          Install Dependencies
                    |
                    v
           Prepare Report Folder
                    |
                    v
             Run Unit Tests
                    |
                    v
              Final Result
                    |
             +------+------+
             |             |
             v             v
          SUCCESS         FAILURE
```

### GitHub Actions Execution Result

| Item | Result |
|---|---|
| GitHub push | Successful |
| Network configuration validation | Passed |
| Python setup | Passed |
| Dependency installation | Passed |
| Firewall analyzer unit tests | Passed |
| Total execution time | 21 seconds |
| Workflow status | SUCCESS |

**Note:** GitHub Actions displayed a Node.js 20 deprecation warning for the action versions used. The warning did not affect the successful workflow execution.

## 15. Project Directory Structure

```text
network-cloud-devops-labs/
|
├── .github/
│   └── workflows/
│       └── network-security-validation.yml
│
└── labs/
    └── 08-python-rest-api-automation/
        |
        ├── data/
        │   └── firewall_policies.json
        |
        ├── reports/
        │   ├── firewall_security_report.txt
        │   ├── integrated_security_report.txt
        │   └── security_automation.log
        |
        ├── api_authentication.py
        ├── api_custom_headers.py
        ├── api_data_validator.py
        ├── api_error_handling.py
        ├── api_get_request.py
        ├── api_response_headers.py
        ├── firewall_analyzer.py
        ├── firewall_api_client.py
        ├── firewall_report.py
        ├── inspect_api_response.py
        ├── integrated_api_client.py
        ├── integrated_security_analyzer.py
        ├── logging_demo.py
        ├── requirements.txt
        ├── test_firewall_analyzer.py
        └── validate_firewall_networks.py
```

## 16. Important Commands Reference

| Command | Purpose |
|---|---|
| `python3 --version` | Check Python version |
| `python3 -m pip show requests` | Check Requests installation |
| `python3 -m pip install -r requirements.txt` | Install project dependencies |
| `python3 -m json.tool data/firewall_policies.json` | Validate JSON syntax |
| `python3 api_get_request.py` | Execute API GET request |
| `python3 firewall_analyzer.py` | Run firewall analyzer |
| `python3 firewall_report.py` | Generate firewall report |
| `python3 integrated_security_analyzer.py` | Run integrated security analyzer |
| `python3 -m unittest -v test_firewall_analyzer.py` | Run unit tests |
| `git status` | Check repository changes |
| `git add .` | Stage repository changes |
| `git commit -m "Lab 08: Add Python REST API security automation"` | Commit changes |
| `git push origin main` | Push changes to GitHub |

## 17. Network Security Engineering Use Cases

The concepts learned in this lab can be extended to practical network security automation projects.

### Firewall Automation

- Retrieve firewall configurations through vendor APIs.
- Audit firewall security policies.
- Detect insecure services and ports.
- Identify overly permissive access rules.
- Validate source and destination IP addresses.
- Generate firewall compliance reports.

### Network Troubleshooting Automation

- Test API connectivity.
- Retrieve network device information.
- Parse JSON responses.
- Identify API communication failures.
- Automate troubleshooting reports.

### Cloud Security Automation

- Retrieve cloud security group configurations.
- Validate allowed ports and protocols.
- Identify risky inbound rules.
- Audit cloud network access policies.
- Automate security checks through CI/CD.

### Future Vendor Integrations

This project provides a foundation for future integration with:

- Palo Alto Networks APIs.
- Fortinet FortiGate APIs.
- Check Point Management APIs.
- Cisco security platform APIs.
- AWS APIs.
- Microsoft Azure APIs.

For production implementation, replace the mock JSON configuration and JSONPlaceholder endpoint with an authorized vendor API integration.

## 18. Lab Outcome

**Lab 08 successfully completed.**

### Skills Practised

- Python REST API automation.
- HTTP communication.
- JSON processing.
- API authentication concepts.
- Network and CIDR validation.
- Firewall security policy analysis.
- Python logging and exception handling.
- Automated security reporting.
- Python unit testing.
- GitHub Actions CI/CD integration.

### Final Project Status

| Activity | Status |
|---|---|
| REST API fundamentals | Completed |
| Python Requests integration | Completed |
| JSON parsing and validation | Completed |
| Firewall policy analysis | Completed |
| IP/CIDR validation | Completed |
| Telnet security detection | Completed |
| Security report generation | Completed |
| Python logging | Completed |
| Unit testing | Completed |
| GitHub Actions integration | Completed |

### GitHub Repository

Repository:

https://github.com/maheshi-netlab/network-cloud-devops-labs

Lab 08 directory:

https://github.com/maheshi-netlab/network-cloud-devops-labs/tree/main/labs/08-python-rest-api-automation

Git commit:

`45d4dc0`

**Final Status: SUCCESS**