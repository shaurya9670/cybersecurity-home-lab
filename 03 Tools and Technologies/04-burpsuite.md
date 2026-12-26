# Burp Suite (Web Application Security Testing)

## 1. Introduction

Burp Suite is an integrated web application security testing platform developed by PortSwigger. It is widely used by penetration testers and cybersecurity professionals to identify, analyze, and test security vulnerabilities in web applications.

Burp Suite acts as an intermediary proxy between a web browser and a web server, allowing users to intercept, inspect, modify, and forward HTTP and HTTPS requests and responses.

It provides several tools for analyzing web application communication, testing user inputs, examining authentication mechanisms, and identifying potential security weaknesses.

In this cybersecurity home lab, Burp Suite is used on the Kali Linux virtual machine to test and analyze the intentionally vulnerable web applications hosted on the Metasploitable 2 virtual machine.

![Burpsuite Reference](Screenshots4/burp-suite.png)

## 2. Purpose of Burp Suite in the Home Lab

Burp Suite is used to understand how web applications communicate with servers and how security vulnerabilities can occur during this communication.

The primary purposes of using Burp Suite in this lab are:

- To intercept HTTP requests and responses between the browser and web server.
- To analyze web application traffic.
- To examine login forms and authentication mechanisms.
- To inspect parameters submitted through web forms.
- To modify HTTP requests and observe application responses.
- To understand vulnerabilities such as SQL Injection and Cross-Site Scripting (XSS).
- To analyze session cookies and authentication-related information.
- To perform manual web application security testing against vulnerable applications.

## 3. Vulnerable Web Applications in Metasploitable 2

Metasploitable 2 contains several intentionally vulnerable web applications that provide an environment for practicing web application security testing.

These applications can be accessed from the browser in Kali Linux using the IP address of the Metasploitable 2 machine.

The main landing page displays links to different applications and services.

![Metasploitable2 Web Application](Screenshots4/metasploitable2-web-app.png)

### 3.1 DVWA (Damn Vulnerable Web Application)

DVWA is an intentionally vulnerable PHP-based web application designed for practicing common web security vulnerabilities.

It provides different exercises that allow users to understand how vulnerabilities occur and how they can be tested.

Some of the available testing categories include:

- Brute Force
- Command Injection
- Cross-Site Scripting (XSS)
- SQL Injection
- File Inclusion
- File Upload

DVWA also provides different security levels, allowing users to compare vulnerable and more secure implementations.

**Use with Burp Suite:** Intercept login requests, inspect submitted parameters, modify HTTP requests, and analyze how the application responds to different inputs.

### 3.2 Mutillidae

Mutillidae is another intentionally vulnerable web application designed for learning and practicing web application security testing.

It contains multiple security challenges based on common web vulnerabilities and OWASP security categories.

Some of the vulnerability areas include:

- SQL Injection
- Cross-Site Scripting (XSS)
- Authentication weaknesses
- Access control issues
- Security misconfigurations
- Input validation weaknesses

**Use with Burp Suite:** Explore different application pages, intercept requests, examine parameters, and manually test how the application handles user input.

### 3.3 phpMyAdmin

phpMyAdmin is a web-based administration tool used to manage MySQL databases through a graphical interface.

It allows users to create databases, manage tables, execute SQL queries, and perform database administration tasks.

**Use with Burp Suite:** Analyze authentication requests, inspect session cookies, and understand how web-based database administration interfaces communicate with their servers.

### 3.4 TWiki

TWiki is a web-based collaboration and wiki application that allows users to create, edit, and manage content.

**Use with Burp Suite:** Examine login functionality, inspect HTTP requests, and understand how user input and application parameters are handled.

### 3.5 WebDAV

WebDAV (Web Distributed Authoring and Versioning) is an extension of HTTP that allows users to manage and edit files stored on a remote web server.

**Use with Burp Suite:** Inspect HTTP methods and requests associated with WebDAV operations and understand the security implications of improperly configured file access.

## 4. Key Components of Burp Suite

### 4.1 Proxy

The Proxy tool acts as an intermediary between the browser and the target web application.

It allows users to intercept, inspect, modify, and forward HTTP and HTTPS requests and responses.

It is one of the most important features used during web application testing.

### 4.2 Target

The Target tool provides an organized view of the web application being tested.

It displays discovered websites, directories, endpoints, and other application resources.

It helps testers understand the structure and scope of a web application.

### 4.3 Repeater

Repeater allows users to manually modify and resend HTTP requests multiple times.

It is useful for testing different input values, examining server responses, and understanding how an application handles modified requests.

### 4.4 Intruder

Intruder is used to automate customized HTTP requests for testing purposes.

It can be used for controlled parameter testing, input variation, and authentication security assessments.

### 4.5 Decoder

Decoder helps encode and decode data into different formats, such as URL encoding, Base64, and hexadecimal.

It is useful when analyzing encoded parameters and application data.

### 4.6 Sequencer

Sequencer is used to analyze the randomness and quality of session tokens and other security-related tokens generated by web applications.

### 4.7 Comparer

Comparer allows users to compare two different requests or responses and identify differences between them.

### 4.8 Scanner

Burp Scanner automatically checks web applications for security vulnerabilities.

Automated scanning capabilities are available in Burp Suite Professional. Burp Suite Community Edition does not include the full automated vulnerability scanner, so manual testing with Proxy and Repeater is particularly useful in this home lab.

## 5. Commonly Used Burp Suite Features and Operations

### 5.1 Intercepting HTTP Requests

The Intercept feature in the Proxy tool allows users to pause HTTP requests before they reach the web server.

This makes it possible to inspect the request and understand the information being transmitted.

### 5.2 Forwarding Requests

The Forward option sends an intercepted request to the destination web server.

It allows the tester to continue the normal communication process after inspecting the request.

### 5.3 Dropping Requests

The Drop option discards an intercepted request instead of forwarding it to the server.

### 5.4 Sending Requests to Repeater

Users can send intercepted requests to Repeater to modify and resend them for further testing.

### 5.5 HTTP History

The HTTP History feature stores a record of HTTP requests and responses passing through the proxy.

It allows users to review previous application interactions and examine their details.

### 5.6 Modifying Request Parameters

Burp Suite allows testers to modify different parts of an HTTP request, including:

- URL parameters
- Form data
- HTTP headers
- Cookies
- Request body

This helps understand how the application responds when different values are submitted.

## 6. Practical Usage with Metasploitable 2

In this cybersecurity home lab, Burp Suite is used to test the web applications hosted on Metasploitable 2.

Kali Linux acts as the testing machine, while Metasploitable 2 acts as the target web server.

The following practical activities demonstrate how Burp Suite can be used in this environment.

### 6.1 Setting Up Burp Suite with the Browser

Before performing web application testing, the browser must be configured to send its traffic through Burp Suite.

Practical workflow:

1. Start Burp Suite in Kali Linux.
2. Open a temporary project and start Burp Suite.
3. Navigate to the Proxy settings.
4. Confirm that the proxy listener is running.
5. Configure the browser to use the Burp proxy.
6. Access the Metasploitable 2 web application through the browser.
7. Verify that the browser requests appear in Burp Suite.

This setup allows Burp Suite to monitor the communication between the browser and the target web server.

### 6.2 Intercepting Login Requests

Login forms are useful for understanding how authentication information is transmitted between a browser and a web server.

Practical workflow:

1. Open DVWA or Mutillidae in the browser.
2. Navigate to the login page.
3. Enable Intercept in Burp Suite Proxy.
4. Enter test credentials into the login form.
5. Submit the login form.
6. Observe the intercepted HTTP request.
7. Examine the submitted parameters and request headers.
8. Forward the request and observe the server response.

This exercise helps understand authentication requests, HTTP POST methods, and the handling of login information.

### 6.3 Testing SQL Injection

DVWA and Mutillidae provide intentionally vulnerable exercises for understanding SQL Injection.

SQL Injection occurs when an application improperly handles user input and allows it to interfere with database queries.

Practical workflow:

1. Open the SQL Injection exercise in DVWA.
2. Enter a normal test value into the input field.
3. Intercept the generated HTTP request using Burp Suite.
4. Send the request to Repeater.
5. Examine the parameters submitted to the server.
6. Perform controlled input testing within the lab.
7. Compare the responses generated by the application.

This exercise helps understand how user-controlled input can affect database-related operations.

### 6.4 Testing Cross-Site Scripting (XSS)

Cross-Site Scripting is a web application vulnerability that occurs when untrusted input is included in a webpage without proper output encoding.

DVWA and Mutillidae provide exercises for understanding different types of XSS vulnerabilities.

Practical workflow:

1. Open an XSS exercise in DVWA or Mutillidae.
2. Submit normal text through the application input field.
3. Intercept the generated HTTP request.
4. Examine the submitted parameters.
5. Send the request to Repeater for further analysis.
6. Observe how the application processes and returns the submitted input.
7. Document whether the input is properly handled.

This exercise helps understand reflected and stored XSS vulnerabilities and the importance of proper input handling and output encoding.

### 6.5 Analyzing HTTP Requests and Responses

Burp Suite allows users to examine the communication between a browser and the web server.

Practical workflow:

1. Browse different pages of the Metasploitable 2 web applications.
2. Open the HTTP History section in Burp Suite.
3. Select individual requests.
4. Examine the request method, URL, headers, parameters, and cookies.
5. Examine the corresponding server responses.
6. Identify different HTTP response codes and application behavior.

This exercise helps understand the structure of HTTP communication and how web applications process client requests.

### 6.6 Analyzing Session Cookies

Session cookies are used by web applications to maintain user sessions after authentication.

Practical workflow:

1. Log in to DVWA or Mutillidae using test credentials.
2. Capture the login-related HTTP requests.
3. Examine the cookies returned by the server.
4. Observe how the session cookie is included in subsequent requests.
5. Analyze cookie attributes and session management behavior.

This exercise helps understand how web applications maintain authenticated sessions and why session security is important.

### 6.7 Testing Different HTTP Parameters Using Repeater

Repeater allows users to modify and resend requests to observe how the application responds.

Practical workflow:

1. Browse a vulnerable web application.
2. Intercept a request through Burp Suite Proxy.
3. Send the request to Repeater.
4. Modify a parameter using controlled test values.
5. Send the modified request.
6. Compare the server response with the original response.
7. Record any differences in application behavior.

This exercise helps understand server-side input validation and request handling.

## 7. Importance of Burp Suite in Web Application Penetration Testing

Burp Suite is an important tool in web application penetration testing because it provides visibility into the communication between web browsers and web servers.

It helps security professionals understand how applications process user input, manage authentication, handle session information, and respond to modified HTTP requests.

By using Burp Suite with intentionally vulnerable applications such as DVWA and Mutillidae, beginners can gain practical experience in identifying and understanding common web application security weaknesses.

## 8. Role of Burp Suite in the Complete Home Lab

The tools used in this home lab perform different but complementary security-testing activities.

| Tool | Primary Purpose |
|---|---|
| Nmap | Network discovery, port scanning, and service identification. |
| Metasploit Framework | Vulnerability validation and controlled exploitation. |
| Wireshark | Network packet capture and traffic analysis. |
| Burp Suite | Web application traffic interception and security testing. |

Burp Suite adds a dedicated web application testing component to the home lab.

While Nmap and Metasploit are useful for assessing network services and system vulnerabilities, Burp Suite focuses on identifying and understanding weaknesses in web applications.

## 9. Conclusion

Burp Suite is a powerful web application security testing platform that helps cybersecurity professionals intercept, inspect, modify, and analyze HTTP and HTTPS communication.

In this cybersecurity home lab, Burp Suite is used alongside Kali Linux to test the intentionally vulnerable web applications hosted on Metasploitable 2, including DVWA, Mutillidae, phpMyAdmin, TWiki, and WebDAV.

Through practical exercises involving authentication testing, SQL Injection, Cross-Site Scripting, session analysis, and HTTP request inspection, the lab provides hands-on experience in web application penetration testing.

**Note:** All web application testing activities in this project are performed only against intentionally vulnerable applications within an authorized and isolated virtual lab environment. No external websites or unauthorized systems are tested.
