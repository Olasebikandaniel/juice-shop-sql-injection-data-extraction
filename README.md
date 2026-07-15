**SQL Injection Data Extraction in OWASP Juice Shop**

## Overview

This repository documents a SQL Injection (SQLi) vulnerability assessment performed against OWASP Juice Shop, an intentionally vulnerable web application designed for cybersecurity training.
The objective of this exercise was to demonstrate how insecure input validation can allow attackers to manipulate SQL queries and retrieve sensitive information from the application's database.

## Disclaimer

This project was conducted in a controlled lab environment using OWASP Juice Shop. It is intended solely for educational purposes and ethical security research. Do not attempt these techniques against systems without explicit authorization.

## Lab Environment

Operating System: Kali Linux.

Target Application: OWASP Juice Shop.

Intercepting Proxy: Burp Suite Professional.

Browser: Firefox.

Attack Type: SQL Injection (SQLi).

## Objectives

Understand how SQL Injection vulnerabilities occur.

Intercept HTTP requests using Burp Suite.

Modify application requests.

Analyze server responses.

Demonstrate database information disclosure.

Understand the security risks associated with insecure SQL queries.

## Walkthrough

*Step 1 — Launch OWASP Juice Shop*

Start the Juice Shop application and log into the platform.

*Step 2 — Intercept Traffic*

Enable Burp Suite Proxy and configure Firefox to send all traffic through Burp Suite.

Search for:
**"Apple"**

The search request is intercepted by Burp Suite.

*Step 3 — Send Request to Repeater*

Forward the intercepted request to Burp Suite Repeater for manual testing.

This allows repeated modification and testing of HTTP requests without interacting directly with the application.

*Step 4 — Analyze the Request*

Inspect the REST API endpoint responsible for the product search functionality.

Example endpoint:
**"/rest/products/search?q="**

Observe how user input is processed by the application.

*Step 5 — Perform SQL Injection*

Inject a SQL payload into the vulnerable parameter.

The payload manipulates the backend SQL query, allowing unauthorized retrieval of database records.

*Step 6 — Observe the Response*

The server returns multiple user records containing sensitive account information, demonstrating the impact of SQL Injection.

This highlights how attackers may enumerate user accounts when applications fail to properly validate input.

## What I Learned

How Burp Suite intercepts and modifies HTTP requests.

How SQL Injection manipulates backend database queries.

The importance of analyzing server responses.

Why input validation alone is insufficient.

How insecure SQL queries expose sensitive data.

## Security Recommendations

Developers should:

Use prepared statements (Parameterized Queries).

Validate and sanitize user input.

Implement least-privilege database accounts.

Perform regular penetration testing.

Use ORM frameworks where appropriate.

Enable Web Application Firewalls (WAF).

Conduct secure code reviews.

## Screenshots
<img width="3839" height="2159" alt="Screenshot 2026-07-15 141543" src="https://github.com/user-attachments/assets/3ea97625-c911-44a8-beaf-644f66f55857" />
<img width="1600" height="899" alt="WhatsApp Image 2026-07-05 at 10 52 38 AM" src="https://github.com/user-attachments/assets/a7b3d792-b886-4d8e-a87b-a0644140b15e" />

## Skills Demonstrated

SQL Injection

Burp Suite Professional

HTTP Request Analysis

REST API Testing

Web Application Security

Penetration Testing

Vulnerability Assessment

OWASP Top 10

Ethical Hacking

## References

OWASP Juice Shop

OWASP SQL Injection Prevention Cheat Sheet

PortSwigger Web Security Academy

## License

This repository is intended for educational and ethical security research purposes only




















