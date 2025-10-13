
# Performing CSRF Attacks in DVWA

This document explains how to perform Cross-Site Request Forgery (CSRF) attacks on the DVWA (Damn Vulnerable Web Application) specifically for the password change feature at different security levels (Low, Medium, High).

## Low Security Level

- Built a dummy website with an automatic form submission.
- When the victim user visits this page, it automatically redirects to the password change URL.
- Since the security is low, no Referer or Origin header checks are present, so the attack succeeds just by visiting the page.

## Medium Security Level

- DVWA checks the Referer header in the incoming request to match the origin URL.
- To bypass this, the attack needs to trick the browser into sending a Referer header that matches the expected origin.
- This can be done by hosting the malicious CSRF page on a domain or subdomain that matches DVWA's origin or using advanced techniques like DNS rebinding or proxying.

## High Security Level

- DVWA requires a valid user token (likely a CSRF token) along with requests.
- The approach involves first making a legitimate request and intercepting it with a tool like Burp Suite or a browser developer tool.
- From the intercepted request, extract the user token.
- Use this extracted token to construct a new request to change the password.
- Drop or block the original intercepted request to avoid duplicate actions.

