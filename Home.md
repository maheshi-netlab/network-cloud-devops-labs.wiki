# Network, Cloud & DevOps Engineering Labs

Welcome to my hands-on learning repository focused on Network Engineering, Network Security, Cloud Networking, DevOps, and Automation.

The goal of this project is to develop practical engineering skills through structured labs, real-world networking scenarios, automation scripts, troubleshooting exercises, and cloud security projects.

**Learning approach:** Learn → Practice → Validate → Troubleshoot → Document → Automate.

---

## Learning Objectives

- Strengthen Linux administration and troubleshooting skills.
- Develop Bash and Python scripting for network automation.
- Understand JSON, YAML, REST APIs, and API authentication.
- Automate network and firewall operations.
- Build Infrastructure as Code using Terraform.
- Develop AWS and Azure networking skills.
- Implement CI/CD pipelines using GitHub Actions.
- Learn Docker, Kubernetes, and Ansible.
- Develop cloud security and DevSecOps capabilities.
- Build practical network security troubleshooting tools.

---

## Learning Roadmap

| Lab | Topic | Status |
|---|---|---|
| Lab 01 | Linux and Git Fundamentals | Completed |
| Lab 02 | Advanced Git and GitHub | Completed |
| Lab 03 | GitHub Actions and CI/CD | Completed |
| Lab 04 | Bash Automation and ShellCheck | Completed |
| Lab 05 | JSON Fundamentals | Completed |
| Lab 06 | Python Fundamentals | Completed |
| Lab 07 | REST API Fundamentals | In Progress |
| Lab 08 | Python REST API Automation for Network Security | Planned |
| Lab 09 | Python Network Automation | Planned |
| Lab 10 | Terraform Fundamentals | Planned |
| Lab 11 | AWS Cloud Networking | Planned |
| Lab 12 | Azure Cloud Networking | Planned |
| Lab 13 | Advanced CI/CD and DevSecOps | Planned |
| Lab 14 | Docker and Kubernetes | Planned |
| Lab 15 | Ansible Network Automation | Planned |
| Lab 16 | Cloud Network Security Automation Project | Planned |

---

## Completed Labs and Learning Progress

### Lab 01 – Linux and Git Fundamentals

**Topics covered:**
- Linux filesystem navigation and commands.
- Git installation and configuration.
- Git repository initialization.
- Bash fundamentals.
- Network configuration validation.

**Practical project:**

Created a Bash script to validate network configuration values, including DNS resolvers and SSH management settings.

### Lab 02 – Advanced Git and GitHub

**Topics covered:**
- Git branching strategies.
- Feature branches.
- Pull requests.
- Code reviews.
- Merge conflict resolution.
- GitHub Wiki documentation.

**Practical project:**

Created a feature branch, modified firewall configuration files, resolved a simulated merge conflict, and merged the changes through a pull request.

### Lab 03 – GitHub Actions and CI/CD

**Topics covered:**
- GitHub Actions workflows.
- Workflow triggers.
- GitHub-hosted runners.
- Automated script execution.
- CI pipeline troubleshooting.
- Failure analysis and recovery.

**Practical project:**

Created a GitHub Actions workflow to automatically validate network configuration whenever changes are pushed or submitted through a pull request.

Tested successful and intentionally failing configurations.

### Lab 04 – Bash Automation and ShellCheck

**Topics covered:**
- Bash scripting.
- ShellCheck static analysis.
- Bash syntax validation.
- File and configuration validation.
- Script portability.
- Exit codes and error handling.

**Practical project:**

Improved the network configuration validation script to locate its configuration file relative to the script location.

Validated the script from both the repository directory and `/tmp`.

### Lab 05 – JSON Fundamentals

**Topics covered:**
- JSON structure and syntax.
- Objects and arrays.
- Key-value pairs.
- Reading JSON with Python.
- JSON parsing and validation.

**Practical project:**

Created network configuration JSON files and Python scripts to read and validate firewall services.

### Lab 06 – Python Fundamentals

**Topics covered:**
- Python variables and data types.
- Conditional statements.
- Loops and functions.
- Lists and dictionaries.
- Exception handling.
- JSON file handling.
- IP address validation.

**Practical project:**

Developed a firewall configuration validator that checks hostname, management IP address, and required firewall services.

Tested valid configurations, invalid IP addresses, missing services, missing files, and invalid JSON.

### Lab 07 – REST API Fundamentals

**Topics covered:**
- REST API architecture.
- HTTP request and response flow.
- GET, POST, PUT, PATCH, and DELETE.
- HTTP status codes.
- Request and response headers.
- Python Requests library.
- JSON response parsing.
- HTTP error handling.
- API authentication concepts.

**Practical project:**

Built a Python API client using the Requests library and JSONPlaceholder mock API.

Successfully tested:
- GET requests.
- POST, PUT, PATCH, and DELETE operations.
- Custom HTTP headers.
- JSON response parsing.
- HTTP 404 error handling.
- Connection and timeout exception handling.

**Current focus:** Continue with API authentication and practical Python network security API automation.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Operating Systems | Linux, openSUSE, Windows |
| Scripting | Bash, Python |
| Data Formats | JSON, YAML |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| API Automation | REST APIs, Python Requests, curl, Postman |
| Infrastructure as Code | Terraform |
| Cloud Platforms | AWS, Microsoft Azure |
| Containers | Docker, Kubernetes |
| Configuration Management | Ansible |
| Network Security | Firewalls, VPN, routing, DNS, proxy, SSE |
| DevSecOps | Security validation, automation, CI/CD |

---

## Practical Learning Environment

**Tools and platforms:**
- KodeKloud Sandbox.
- openSUSE Linux environment.
- Windows workstation.
- Visual Studio Code.
- GitHub repository and Wiki.
- Python and Bash scripting.
- Docker Desktop.
- AWS and Azure learning environments.

Each lab follows this process:

1. Understand the technical concept.
2. Perform one hands-on exercise.
3. Validate the output.
4. Troubleshoot and understand errors.
5. Document the solution in GitHub Wiki.
6. Commit and push completed work.

---

## Upcoming Learning Areas

### Python Network Automation

- Python network automation fundamentals.
- Working with network device APIs.
- Firewall configuration validation.
- Automating network troubleshooting.
- Parsing network diagnostic outputs.

### REST API Integration

- API authentication.
- Bearer tokens and API keys.
- API response validation.
- Python API clients.
- Network security platform integration.

### Terraform and Cloud Networking

- Terraform fundamentals.
- Infrastructure as Code.
- AWS VPC and networking.
- Azure Virtual Networks.
- Route tables and security groups.
- Cloud firewall deployment.

### DevOps and DevSecOps

- Advanced GitHub Actions.
- CI/CD pipeline development.
- Docker fundamentals.
- Kubernetes fundamentals.
- Ansible automation.
- Automated security validation.

---

## Long-Term Project – Cloud Network Security Troubleshooting Assistant

The planned project will combine Python, JSON, REST APIs, Linux networking, and cloud security.

Potential capabilities:

- Analyze network security diagnostic outputs.
- Parse DNS and connectivity test results.
- Analyze Nginx access and error logs.
- Identify common network and application failures.
- Organize firewall and VPN troubleshooting evidence.
- Integrate with supported security platform APIs.
- Generate structured incident investigation reports.

The project will evolve through practical labs as new skills are acquired.

---

## Repository Structure

```text
network-cloud-devops-labs/
│
├── .github/
│   └── workflows/
│       └── network-security-validation.yml
│
├── config/
│   └── network.conf
│
├── scripts/
│   └── validate_network_config.sh
│
├── labs/
│   ├── 02-advanced-git/
│   ├── 05-json-fundamentals/
│   ├── 06-python-fundamentals/
│   └── 07-rest-api-fundamentals/
│
└── README.md