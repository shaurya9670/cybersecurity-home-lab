## Web Applications Provided by Metasploitable 2

Metasploitable 2 includes several intentionally vulnerable web applications and services that provide an environment for learning and practicing web application security testing.

These applications are hosted on the Apache web server running inside the Metasploitable 2 virtual machine and can be accessed through a web browser using the machine's IP address.

The web applications provide opportunities to explore common web security weaknesses, understand how web applications handle user input, and practice vulnerability assessment using tools such as Burp Suite.

![Web Application](Screenshots3/metasploitable2-web-app.png)

### 1. Damn Vulnerable Web Application (DVWA)

DVWA is an intentionally vulnerable PHP-based web application designed for practicing common web application security vulnerabilities.

It provides different security exercises, including:

- SQL Injection
- Cross-Site Scripting (XSS)
- Command Injection
- File Inclusion
- File Upload
- Brute Force

DVWA also provides different security levels, allowing users to understand the differences between vulnerable and more secure implementations.

### 2. OWASP Mutillidae II

Mutillidae is an intentionally vulnerable web application designed to help users understand and practice web application security testing.

It contains multiple security challenges based on common web vulnerabilities and OWASP security categories.

It can be used to explore SQL Injection, Cross-Site Scripting, authentication weaknesses, access control issues, and input validation problems.

### 3. phpMyAdmin

phpMyAdmin is a web-based database administration tool used to manage MySQL databases through a graphical interface.

It allows users to create databases, manage tables, execute SQL queries, and perform database administration tasks.

From a security-testing perspective, it provides an opportunity to understand authentication mechanisms, database administration interfaces, and the risks associated with improperly secured database management tools.

### 4. TWiki

TWiki is a web-based collaboration and wiki application that allows users to create, edit, and manage content.

It can be explored to understand web application functionality, user interactions, authentication, and potential security weaknesses in content management systems.

### 5. WebDAV

WebDAV (Web Distributed Authoring and Versioning) is an extension of HTTP that enables users to manage and edit files stored on a remote web server.

It provides an opportunity to understand HTTP-based file management operations and the security risks associated with improperly configured file access and permissions.

### Role of Web Applications in the Home Lab

These applications make Metasploitable 2 useful not only for network penetration testing but also for practical web application security assessment.

In this home lab, the applications are accessed from Kali Linux and tested using different security tools.

The primary activities include:

- Exploring the structure and functionality of vulnerable web applications.
- Identifying application endpoints and input parameters.
- Intercepting and analyzing HTTP requests and responses.
- Testing input validation and authentication mechanisms.
- Understanding vulnerabilities such as SQL Injection and Cross-Site Scripting.
- Performing manual web application security testing using Burp Suite.

**Note:** All web application testing is performed within the authorized and isolated virtual lab environment. These applications are intentionally vulnerable and should not be exposed to public or untrusted networks.
