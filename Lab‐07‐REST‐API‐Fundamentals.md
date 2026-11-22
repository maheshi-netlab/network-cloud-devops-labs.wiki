<html>
<body>
<!--StartFragment--><h1><span>Lab 07 – REST API Fundamentals</span></h1><h2><span>1. Lab Overview</span></h2><p><strong><span>Objective:</span></strong><span> Learn how REST APIs work and use Python to communicate with APIs for network and security automation.</span></p><p><strong><span>Environment:</span></strong></p><ul><li><p><span>OS: openSUSE Leap 15.5 (KodeKloud Sandbox)</span></p></li><li><p><span>Python: 3.6.15</span></p></li><li><p><span>Git: 2.35.3</span></p></li><li><p><span>curl: 8.0.1</span></p></li><li><p><span>Python library: Requests 2.27.1</span></p></li><li><p><span>Test API: JSONPlaceholder</span></p></li></ul><p><strong><span>Repository location:</span></strong><br><code><span>labs/07-rest-api-fundamentals/</span></code></p><h2><span>2. Learning Objectives</span></h2><p><span>By completing this lab, you will understand:</span></p><ul><li><p><span>REST API fundamentals and request/response flow.</span></p></li><li><p><span>HTTP methods: GET, POST, PUT, PATCH and DELETE.</span></p></li><li><p><span>Common HTTP status codes.</span></p></li><li><p><span>HTTP request and response headers.</span></p></li><li><p><span>Sending API requests using curl.</span></p></li><li><p><span>Sending API requests using Python Requests.</span></p></li><li><p><span>Parsing JSON API responses.</span></p></li><li><p><span>Handling HTTP errors, timeouts and connection failures.</span></p></li><li><p><span>Basic API authentication concepts.</span></p></li></ul><h2><span>3. REST API Fundamentals</span></h2><p><span>REST (Representational State Transfer) is an architectural style used for communication between applications over HTTP.</span></p><p><span>Network security platforms commonly expose APIs to automate:</span></p><ul><li><p><span>Firewall policy retrieval.</span></p></li><li><p><span>Security rule validation.</span></p></li><li><p><span>Device inventory collection.</span></p></li><li><p><span>VPN tunnel monitoring.</span></p></li><li><p><span>Configuration management.</span></p></li><li><p><span>Security event retrieval.</span></p></li></ul><h3><span>API request/response flow</span></h3><ol start="1"><li><p><span>Python or curl sends an HTTP request.</span></p></li><li><p><span>The request reaches the API server.</span></p></li><li><p><span>The server processes the request.</span></p></li><li><p><span>The server returns an HTTP status code and response.</span></p></li><li><p><span>The client processes the response, often in JSON format.</span></p></li></ol><h2><span>4. HTTP Methods</span></h2>
Method | Purpose | Example
-- | -- | --
GET | Retrieve information | Get firewall policies
POST | Create a resource | Create a security rule
PUT | Replace a resource | Replace a policy
PATCH | Partially update a resource | Update a rule description
DELETE | Delete a resource | Delete a security rule

<h2><span>11. Network Security Engineering Use Cases</span></h2><p><span>REST APIs are important for network automation and security operations.</span></p><p><span>Potential use cases include:</span></p><ol start="1"><li><p><span>Retrieve firewall configurations.</span></p></li><li><p><span>Collect firewall policy information.</span></p></li><li><p><span>Monitor VPN tunnel status.</span></p></li><li><p><span>Retrieve device inventory.</span></p></li><li><p><span>Automate security policy validation.</span></p></li><li><p><span>Collect security events.</span></p></li><li><p><span>Generate troubleshooting reports.</span></p></li></ol><p><span>Example future integration targets include Palo Alto Networks Panorama, Check Point Management APIs, Fortinet FortiManager and Cisco Secure Access APIs. Their authentication and API formats must be learned from the relevant vendor documentation.</span></p><h2><span>12. Important Commands Reference</span></h2><pre><code><span># Check Python version
python3 --version

# Check Requests installation
python3 -m pip show requests

# Test API with curl
curl -i https://jsonplaceholder.typicode.com/posts/1

# Check only HTTP status
curl -s -o /dev/null -w "HTTP Status: %{http_code}\n" \
https://jsonplaceholder.typicode.com/posts/9999

# Execute Python API client
python3 get_api_data.py</span></code></pre><h2><span>13. Lab Outcome</span></h2><p><span>After completing this lab, you can:</span></p><ul><li><p><span>Explain REST API request and response flow.</span></p></li><li><p><span>Use curl to test HTTP endpoints.</span></p></li><li><p><span>Work with HTTP methods and status codes.</span></p></li><li><p><span>Send HTTP requests using Python Requests.</span></p></li><li><p><span>Parse JSON responses.</span></p></li><li><p><span>Send custom HTTP headers.</span></p></li><li><p><span>Handle common HTTP and connection errors.</span></p></li><li><p><span>Explain basic API authentication mechanisms.</span></p></li></ul><p><strong><span>Next Lab:</span></strong><span> Lab 08 – Python REST API Automation for Network Security.</span></p><p><span>The next lab will build on these fundamentals to create a practical network-security automation client.</span></p><!--EndFragment-->
</body>
</html>