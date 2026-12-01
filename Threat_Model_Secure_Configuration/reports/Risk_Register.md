
# Security Risk Register

Application: Secure Login Web Application

## Risk Rating Method

Likelihood:
1 = Low
2 = Medium
3 = High

Impact:
1 = Low
2 = Medium
3 = High

Risk Score = Likelihood x Impact

Risk Priority:
1-2 = Low
3-4 = Medium
6 = High
9 = Critical

## Identified Risks

| ID | Threat | Likelihood | Impact | Score | Priority |
|----|--------|------------|--------|-------|----------|
| R1 | Account takeover through stolen passwords | 3 | 3 | 9 | Critical |
| R2 | SQL injection through unsafe input | 2 | 3 | 6 | High |
| R3 | Exposure of personal information | 2 | 3 | 6 | High |
| R4 | Session hijacking | 2 | 3 | 6 | High |
| R5 | Excessive login requests (DoS) | 3 | 2 | 6 | High |
| R6 | Unauthorized privilege escalation | 2 | 3 | 6 | High |
| R7 | Modification of audit logs | 1 | 2 | 2 | Low |

## Recommended Mitigation

| ID | Security Control |
|----|------------------|
| R1 | Strong passwords, MFA and login rate limiting |
| R2 | Parameterized SQL queries and input validation |
| R3 | HTTPS and secure error handling |
| R4 | Secure, HttpOnly and SameSite cookies |
| R5 | Rate limiting and request size restrictions |
| R6 | Role-based access control and server-side authorization |
| R7 | Restricted log permissions and protected log storage |

## Conclusion

The risk register identifies critical and high-priority
security risks in the login application.

Critical risks should be addressed first, followed by
high-priority risks and routine security improvements.
