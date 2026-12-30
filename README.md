# SafeVault - Secure Web Application

This repository contains the implementation and security tests for the SafeVault application, covering input validation, parameterized database queries, authentication/authorization (RBAC), and vulnerability debugging.

## Security Fixes & Summary

### Vulnerabilities Identified
1. **SQL Injection:** Unvalidated user inputs could manipulate SQL queries if string concatenation were used.
2. **Cross-Site Scripting (XSS):** Raw user inputs rendered directly in HTML could allow script execution.
3. **Plaintext Passwords & Missing Access Control:** Without hashing and role checks, user accounts and administrative routes would be exposed.

### Fixes Applied
- **Input Validation & Sanitization:** Added strict allowlist regex validation for usernames and emails, plus script stripping and HTML encoding (`InputSanitizer.cs`).
- **Parameterized Queries:** Replaced raw SQL strings with `@parameter` placeholders using `MySqlCommand` (`UserRepository.cs`).
- **Authentication & RBAC:** Implemented password hashing/verification using BCrypt and enforced role checks for admin-only functionality (`AuthService.cs`).
- **Security Testing:** Added NUnit tests simulating SQL injection payloads, XSS attempts, invalid logins, and unauthorized role access.

### How Copilot Assisted
Microsoft Copilot helped scaffold the regex validation patterns, convert database queries into parameterized statements, structure the BCrypt authentication logic, and generate unit test cases to verify the fixes against common attack payloads.
