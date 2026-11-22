# Lab 07 – REST API Fundamentals

## 1. Lab Overview

**Objective:** Understand REST APIs and use Python to communicate with APIs for network and security automation.

**Lab Environment:**

| Component | Version / Details |
|---|---|
| Operating System | openSUSE Leap 15.5 |
| Platform | KodeKloud Sandbox |
| Python | 3.6.15 |
| Git | 2.35.3 |
| curl | 8.0.1 |
| Python Library | Requests 2.27.1 |
| Test API | JSONPlaceholder |

**Repository Location:**

`labs/07-rest-api-fundamentals/`

## 2. Learning Objectives

After completing this lab, you should understand:

- REST API fundamentals.
- HTTP request and response flow.
- HTTP methods: GET, POST, PUT, PATCH and DELETE.
- HTTP status codes.
- HTTP request and response headers.
- Testing APIs using curl.
- Using Python Requests to communicate with APIs.
- Parsing JSON responses.
- Handling HTTP errors, connection errors and timeouts.
- Basic API authentication concepts.

## 3. REST API Fundamentals

REST stands for Representational State Transfer. It is an architectural style that allows applications to communicate using HTTP.

Network security platforms commonly provide APIs to automate:

- Firewall policy retrieval.
- Security rule management.
- Device inventory collection.
- VPN tunnel monitoring.
- Configuration management.
- Security event retrieval.

### API Request and Response Flow

1. Python or curl sends an HTTP request.
2. The request reaches the API server.
3. The server processes the request.
4. The server returns an HTTP status code and response.
5. The client processes the response, commonly in JSON format.

### Important API Components

| Component | Description |
|---|---|
| Endpoint | API URL used to access a resource |
| HTTP Method | Defines the operation |
| Headers | Carry additional request information |
| Request Body | Contains data sent to the API |
| Response | Data returned by the server |
| Status Code | Indicates the result of the request |

## 4. HTTP Methods

HTTP methods define the operation that a client wants to perform on an API resource.

| Method | Purpose | Network Security Example |
|---|---|---|
| GET | Retrieve information | Get firewall policies |
| POST | Create a resource | Create a security rule |
| PUT | Replace a resource | Replace a firewall policy |
| PATCH | Partially update a resource | Update a rule description |
| DELETE | Delete a resource | Delete a security rule |

### Exercise 1 – GET Request

Retrieve a sample post using curl.

```bash
curl -i https://jsonplaceholder.typicode.com/posts/1
```

Expected result: HTTP 200 OK with a JSON response.

### Exercise 2 – POST Request

Create a sample resource.

```bash
curl -i -X POST https://jsonplaceholder.typicode.com/posts \
-H "Content-Type: application/json" \
-d '{"title":"Firewall Lab","body":"Testing REST API","userId":1}'
```

Expected result: HTTP 201 Created.

### PUT Request

```bash
curl -i -X PUT https://jsonplaceholder.typicode.com/posts/1 \
-H "Content-Type: application/json" \
-d '{"id":1,"title":"Updated Firewall","body":"Updated test","userId":1}'
```

Expected result: HTTP 200 OK.

### PATCH Request

```bash
curl -i -X PATCH https://jsonplaceholder.typicode.com/posts/1 \
-H "Content-Type: application/json" \
-d '{"title":"Firewall Policy Updated"}'
```

Expected result: HTTP 200 OK.

### DELETE Request

```bash
curl -i -X DELETE https://jsonplaceholder.typicode.com/posts/1
```

Expected result: HTTP 200 OK.

**Note:** JSONPlaceholder is a mock API. POST, PUT, PATCH and DELETE simulate API operations. They do not persist changes to a real database.

## 5. HTTP Status Codes

HTTP status codes indicate the result of an API request.

| Status Code | Meaning | Troubleshooting Interpretation |
|---|---|---|
| 200 | OK | Request successful |
| 201 | Created | Resource created |
| 204 | No Content | Successful response without a body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required or invalid |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Requested resource does not exist |
| 429 | Too Many Requests | API rate limit exceeded |
| 500 | Internal Server Error | Server-side failure |
| 503 | Service Unavailable | Service temporarily unavailable |

### Exercise – Test HTTP 404

Request a resource that does not exist.

```bash
curl -i https://jsonplaceholder.typicode.com/posts/9999
```

Observed response:

```text
HTTP/2 404
content-type: application/json; charset=utf-8

{}
```

### Important Troubleshooting Distinction

| Error / Response | Meaning |
|---|---|
| DNS resolution failure | Hostname could not be resolved |
| Connection timeout | Server did not respond within the configured time |
| HTTP 401 | Authentication issue |
| HTTP 403 | Authorization or access-control issue |
| HTTP 404 | Resource not found |
| HTTP 500 | Server-side application failure |

A 404 response confirms that an HTTP server returned a response. It is not itself a DNS or routing failure.

## 6. HTTP Headers

HTTP headers provide additional information about API requests and responses.

### Accept Header

Specifies the response format expected by the client.

```bash
curl -i -X GET https://jsonplaceholder.typicode.com/posts/1 \
-H "Accept: application/json"
```

### Content-Type Header

Specifies the format of the request body.

```bash
-H "Content-Type: application/json"
```

### User-Agent Header

Identifies the client application.

```bash
-H "User-Agent: Network-Security-Automation/1.0"
```

### Authorization Header

Carries authentication credentials such as a bearer token.

```bash
-H "Authorization: Bearer YOUR_API_TOKEN"
```

### Accept vs Content-Type

| Header | Purpose |
|---|---|
| Accept | Specifies the response format the client expects |
| Content-Type | Specifies the format of the request body |

## 7. Python Requests Library

Python Requests is a library used to send HTTP requests and communicate with REST APIs.

### Step 1 – Check Python Version

```bash
python3 --version
```

### Step 2 – Check pip

```bash
python3 -m pip --version
```

If pip is not installed, initialize it:

```bash
python3 -m ensurepip --upgrade
```

### Step 3 – Install Requests

The sandbox uses Python 3.6, so install a compatible version:

```bash
python3 -m pip install "requests==2.27.1"
```

### Step 4 – Verify Installation

```bash
python3 -m pip show requests
```

### Step 5 – Create Python API Client

File: `get_api_data.py`

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/1"

try:
    response = requests.get(url, timeout=15)

    print("HTTP Status Code:", response.status_code)

    if response.status_code == 200:
        data = response.json()

        print("API Request Successful")
        print("Post ID:", data["id"])
        print("User ID:", data["userId"])
        print("Title:", data["title"])
        print("Body:", data["body"])

    else:
        print("API Request Failed")

except requests.exceptions.RequestException as error:
    print("API Connection Error:", error)
```

Execute the script:

```bash
python3 get_api_data.py
```

### Important Python Requests Functions

| Function / Attribute | Purpose |
|---|---|
| `requests.get()` | Sends GET request |
| `requests.post()` | Sends POST request |
| `requests.put()` | Sends PUT request |
| `requests.patch()` | Sends PATCH request |
| `requests.delete()` | Sends DELETE request |
| `response.status_code` | Returns HTTP status code |
| `response.json()` | Parses JSON response |
| `response.headers` | Returns response headers |
| `response.text` | Returns response body as text |
| `timeout` | Sets request timeout |

## 8. Python HTTP Error Handling

API clients must handle different HTTP responses and connection failures.

Replace the contents of `get_api_data.py` with the following implementation:

```python
import requests

url = "https://jsonplaceholder.typicode.com/posts/9999"

try:
    response = requests.get(url, timeout=15)

    print("HTTP Status Code:", response.status_code)

    if response.status_code == 200:
        print("SUCCESS: API request completed")
        print(response.json())

    elif response.status_code == 401:
        print("ERROR: Authentication required")

    elif response.status_code == 403:
        print("ERROR: Access forbidden")

    elif response.status_code == 404:
        print("ERROR: Requested resource not found")

    elif response.status_code == 429:
        print("ERROR: API rate limit exceeded")

    elif response.status_code >= 500:
        print("ERROR: API server failure")

    else:
        print("Unexpected HTTP response:", response.status_code)

except requests.exceptions.Timeout:
    print("ERROR: API request timed out")

except requests.exceptions.ConnectionError:
    print("ERROR: Could not connect to API server")

except requests.exceptions.RequestException as error:
    print("API Request Error:", error)
```

Execute:

```bash
python3 get_api_data.py
```

Expected output:

```text
HTTP Status Code: 404
ERROR: Requested resource not found
```

### Exception Handling

| Exception | Purpose |
|---|---|
| `Timeout` | Handles request timeout |
| `ConnectionError` | Handles connection failures |
| `RequestException` | Handles other Requests-related errors |

## 9. API Authentication Concepts

Network security platforms commonly require authentication before allowing API access.

### Common Authentication Methods

| Authentication Method | Description |
|---|---|
| API Key | Unique key used to identify a client |
| Bearer Token | Token passed in the Authorization header |
| Basic Authentication | Username and password |
| OAuth 2.0 | Delegated authorization using access tokens |

### Bearer Token Example

```python
headers = {
    "Authorization": "Bearer YOUR_API_TOKEN",
    "Accept": "application/json"
}
```

A request can include the headers as follows:

```python
response = requests.get(
    url,
    headers=headers,
    timeout=15
)
```

**Security Best Practices:**

- Never hardcode real API tokens in source code.
- Never commit credentials to GitHub.
- Store secrets in environment variables or an approved secrets manager.
- Avoid printing tokens in application logs.
- Use HTTPS for API communication.
- Apply least-privilege permissions to API accounts.

**Important:** JSONPlaceholder does not enforce authentication. Sending a demonstration token to it does not validate authentication.

## 10. Lab Exercises Completed

| Exercise | Task | Result |
|---|---|---|
| 1 | curl GET request | Successful – HTTP 200 |
| 2 | GET, POST, PUT, PATCH and DELETE | Completed |
| 3 | Inspect HTTP headers | Successful |
| 4 | Install Python Requests | Successful |
| 5 | Python GET request and JSON parsing | Successful |
| 6 | Send custom HTTP headers | Successful |
| 7 | Handle HTTP 404 response in Python | Successful |
| 8 | Explore API authentication concepts | Introduced – practical validation pending |

## 11. Network Security Engineering Use Cases

REST APIs are important for network automation and security operations.

Potential use cases include:

1. Retrieve firewall configurations.
2. Collect firewall policy information.
3. Monitor VPN tunnel status.
4. Retrieve device inventory.
5. Automate security policy validation.
6. Collect security events.
7. Generate troubleshooting reports.

### Future API Integration Targets

| Platform | Potential Automation |
|---|---|
| Palo Alto Panorama | Retrieve firewall policies and device information |
| Check Point Management API | Retrieve security policies and management data |
| Fortinet FortiManager | Retrieve managed firewall configuration |
| Cisco Secure Access | Work with supported security and access-management APIs |

Authentication methods, API endpoints and supported operations must be verified using the relevant vendor documentation.

## 12. Important Commands Reference

### Python and pip

```bash
# Check Python version
python3 --version

# Check pip version
python3 -m pip --version

# Verify Requests installation
python3 -m pip show requests

# Install Requests
python3 -m pip install "requests==2.27.1"
```

### curl API Testing

```bash
# GET request
curl -i https://jsonplaceholder.typicode.com/posts/1

# POST request
curl -i -X POST https://jsonplaceholder.typicode.com/posts \
-H "Content-Type: application/json" \
-d '{"title":"Firewall Lab","body":"Testing REST API","userId":1}'

# Test a missing resource
curl -i https://jsonplaceholder.typicode.com/posts/9999

# Display only HTTP status
curl -s -o /dev/null -w "HTTP Status: %{http_code}\n" \
https://jsonplaceholder.typicode.com/posts/9999
```

### Python Script Execution

```bash
python3 get_api_data.py
```

### Create or Replace Files Without vi

Use a heredoc with `cat` to create or replace a file:

```bash
cat <<'EOF' > get_api_data.py
import requests

print("Network Security API Client")
EOF
```

## 13. Lab Outcome

After completing this lab, you should be able to:

- Explain REST API request and response flow.
- Use curl to test API endpoints.
- Understand HTTP methods and status codes.
- Inspect HTTP request and response headers.
- Use Python Requests to communicate with APIs.
- Parse JSON responses.
- Handle common HTTP errors and connection exceptions.
- Explain basic API authentication methods.
- Identify practical REST API use cases in network security automation.

### Next Lab

**Lab 08 – Python REST API Automation for Network Security**

The next lab will build a practical network-security automation client using Python, JSON and REST APIs. The focus will be on retrieving data, validating responses and preparing for integration with real network security platforms.