Privileged User Activity Monitoring - Standard Operating Procedure
Overview
This wiki document outlines the standard procedures for monitoring privileged user activities on Windows and Unix systems to detect potential insider threats.

Key Definitions
Term | Definition
-- | --
Insider Threat | A security risk originating from within the organization, such as current or former employees, contractors, or business partners who have or had legitimate access
Privileged User | Users with elevated access rights to systems, networks, or data beyond those of standard users
Human-Based Attack | Security threats that exploit human behavior rather than technical vulnerabilities
Response Procedures
When privileged user activity is detected:

Verify if the login is expected and authorized for that user at that time
Check if the source system is an approved system for privileged access
Verify that the activity following login is consistent with the user's role
Document any unusual patterns or deviations from normal behavior
Escalate suspicious activities according to the incident response protocol
Risk Mitigation Strategies
To reduce the risk of insider threats via privileged accounts:

Implement just-in-time privileged access
Deploy privileged access management (PAM) solutions
Require multi-factor authentication for privileged accounts
Implement session recording for privileged activities
Conduct regular privileged access reviews
Establish and enforce the separation of duties
Compliance Considerations
Monitoring privileged user activity supports compliance with various regulatory frameworks, including:

PCI DSS (Requirement 10 - Track and monitor access)
SOX (Section 404 - Internal controls)
HIPAA (Security Rule - Access controls and audit controls)
ISO 27001 (Access control and logging requirements)