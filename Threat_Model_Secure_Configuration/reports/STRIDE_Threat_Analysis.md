
# STRIDE Threat Analysis

## Application: Secure Login Web Application

### 1. Spoofing
Threat: An attacker uses stolen credentials to access another user's account.

Prevention:
- Implement strong password policies.
- Use multi-factor authentication.
- Apply login rate limiting.

### 2. Tampering
Threat: An attacker modifies user information or database records.

Prevention:
- Validate all user inputs.
- Use parameterized SQL queries.
- Apply database access controls.

### 3. Repudiation
Threat: A user denies performing a particular action.

Prevention:
- Maintain security audit logs.
- Record login attempts and important account activities.
- Protect logs against unauthorized modification.

### 4. Information Disclosure
Threat: Passwords or personal information are exposed.

Prevention:
- Store passwords using bcrypt hashes.
- Use HTTPS.
- Avoid exposing sensitive information in error messages.

### 5. Denial of Service
Threat: An attacker sends excessive login requests and makes the application unavailable.

Prevention:
- Implement rate limiting.
- Set request size limits.
- Monitor unusual traffic.

### 6. Elevation of Privilege
Threat: A normal user gains unauthorized administrator privileges.

Prevention:
- Implement role-based access control.
- Verify permissions on the server.
- Follow the principle of least privilege.

## Conclusion

STRIDE helps identify security risks systematically.
Applying these defensive controls improves the security
and reliability of the login application.
