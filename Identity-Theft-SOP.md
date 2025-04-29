##   Identity Theft - Standard Operating Procedure

##   Overview

This document outlines the standard procedure for detecting Identity Theft attacks.

##   Key Definitions

| Term   | Definition   |
| :------- | :----------- |
| **Identity Theft** | Identity theft occurs when an attacker illegally obtains and uses someone else's personal or sensitive information—such as login credentials, banking details, or identification numbers—to impersonate them and gain unauthorized access to systems, services, or financial assets. |
| **Social Engineering** | An attack vector that relies heavily on human interaction and involves manipulating people to break normal security procedures and best practices to gain access to systems, networks, or physical locations, or for financial gain |

**Attack Category:** Identity Theft, Social Engineering-Based Attack [cite: 2]

##   Detection Mechanism

###   Use Case: Windows-Simultaneous-Logon

####   Trigger Condition

The system identifies a potential simultaneous logon when:

-   event1 : ( Type != Correlation AND MatchesFilter("Windows-Logon-Events") AND ActiveSession.SourceAddress != Source Address AND ActiveSession.SourceZone != Source Zone ) [cite: 3]

####   Alert Threshold

An alert is triggered when the system detects:

-   1 matching event within a 2-minute timeframe [cite: 3]

####   Purpose

This detection rule is specifically designed to identify potential credential misuse by detecting simultaneous logon sessions from the same user on different machines or sessions. [cite: 3]

###   Use Case: Windows-Logoff-Tracking

####   Trigger Condition

The system identifies a user logoff when:

-   event1 : ( Device Event Class ID = Microsoft-Windows-Security-Auditing:4634 OR Device Event Class ID = Microsoft-Windows-Security-Auditing:4647 OR Device Event Class ID = Microsoft-Windows-Security-Auditing:4779 ) [cite: 4]

####   Alert Threshold

An alert is triggered when the system detects:

-   NO Aggregation Condition [cite: 4]

####   Purpose

This detection rule is specifically designed to track user logoffs from servers. [cite: 4]

###   Use Case: Windows-Logon-Tracking

####   Trigger Condition

The system identifies a user logon when:

-   event1 : ( Device Event Class ID = Microsoft-Windows-Security-Auditing:4624 OR Device Event Class ID = Microsoft-Windows-Security-Auditing:4648 OR Device Event Class ID = Microsoft-Windows-Security-Auditing:4778 ) [cite: 5]

####   Alert Threshold

An alert is triggered when the system detects:

-   NO Aggregation Condition [cite: 5]

####   Purpose

This detection rule is specifically designed to track user logons from servers. [cite: 5]

##   Implementation Reference

###   Rule Locations

-   Windows-Simultaneous-Logon:  /All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Identity Theft/Windows-Simultaneous-Logon [cite: 4]
-   Windows-Logoff-Tracking: /All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Identity Theft/Windows-Logoff-Tracking [cite: 5]
-   Windows-Logon-Tracking:  /All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Identity Theft/Windows-Logon-Tracking [cite: 6]

##   Response Procedures

When a potential Identity Theft is detected:

1.  Review all captured data elements to understand the scope of the potential attack.
2.  Identify the potentially compromised user accounts.
3.  Assess the potential impact on systems and data.
4.  Follow the organization's incident response plan for Identity Theft.