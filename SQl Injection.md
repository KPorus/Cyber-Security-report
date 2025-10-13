# Performing SQL Injection in DVWA

This document explains how to perform SQL Injection attacks on the DVWA (Damn Vulnerable Web Application) using the example of extracting database table names and verifying injection vulnerability, focusing on different security levels.

## Low Security Level

- Insert a simple SQL injection payload to check if the parameters are treated as SQL code:
  
  ```sql
  1' OR 1=1 --
  ```

- If the application accepts this and returns valid results, it is vulnerable.
- Next, extract database table names using a UNION SELECT injection:
  
  ```sql
  1' UNION SELECT null, table_name FROM information_schema.tables WHERE table_schema = database() --
  ```

- This will return the names of the tables in the current database schema, confirming deeper injection access.

## Medium Security Level

- The approach is the same as low security but implemented by inspecting and analyzing the code to automate the injection.
- Use browser developer tools to understand how the parameters are passed.
- Write a script or manual code injection following the same payloads, ensuring to bypass medium security checks by mimicking legitimate requests or escaping filters, if any.

## High Security Level

- The injection method is similar to the low security level.
- Manual testing with the same SQL payloads is usually suitable.
- The high-level security in DVWA may rely on strict input sanitization or parameterized queries, but weaknesses might still exist in some scenarios allowing similar payloads.
