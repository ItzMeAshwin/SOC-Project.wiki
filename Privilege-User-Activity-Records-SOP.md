Privileged User Activity Monitoring - Standard Operating Procedure
Overview
This wiki document outlines the standard procedures for monitoring privileged user activities on Windows and Unix systems to detect potential insider threats.
Key Definitions
TermDefinitionInsider ThreatA security risk originating from within the organization, such as current or former employees, contractors, or business partners who have or had legitimate accessPrivileged UserUsers with elevated access rights to systems, networks, or data beyond those of standard usersHuman-Based AttackSecurity threats that exploit human behavior rather than technical vulnerabilities
Detection Mechanisms
Use Case 1: Privileged User Activity Records - Windows
Trigger Conditions
The system identifies privileged user activity when:

A successful Windows logon event is detected
The target username does not contain a $ character (excludes service accounts)
The user is in either the "All Default Privileged Accounts" or "All Privileged User Accounts" active lists
The event is not a correlation event

Alert Threshold
An alert is triggered when:

1 matching event occurs within 2 minutes

Data Correlation
The system correlates events based on numerous fields, including:

Attacker/Target domain information
Username and User ID
Host information
Network addressing details
Login type
Custom device fields

Purpose
This detection mechanism provides visibility into authentication activities by privileged Windows users, helping establish baselines and detect anomalous behavior patterns that might indicate misuse of privileged access.
Rule Location
/All Rules/MSSP/ENC/Use cases/Compliance monitoring/Privileged user activity records/Privileged Windows User Login Attempt
Use Case 2: Privileged User Activity Records - Unix
Trigger Conditions
The system identifies privileged user activity when:

A successful Unix logon event is detected
The user is identified as a privileged Unix user (e.g., root)

Alert Threshold
An alert is triggered when:

1 matching event occurs within 2 minutes

Data Correlation
The system correlates events based on the same fields as the Windows use case, providing consistent monitoring across different operating systems.
Purpose
This detection mechanism provides visibility into authentication activities by privileged Unix users (particularly root users), helping establish baselines and detect anomalous behavior patterns that might indicate misuse of privileged access.
Rule Location
/All Rules/MSSP/ENC/Use cases/Compliance monitoring/Privileged user activity records/Privileged Unix User Login
Data Collection
Key Data Elements Captured During Detection
Data ElementDescriptionUsernameIdentity of the privileged user accessing the systemSource AddressIP address from which the access originatedTimestampDate and time when the privileged access occurredSystem AccessedTarget system where privileged access was detectedAction PerformedType of action taken during the privileged sessionSession DurationLength of time the privileged session lastedAuthentication MethodMethod used to authenticate the privileged user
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