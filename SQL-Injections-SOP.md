# SQL Injection SOP

*By Ashwin Shibu*

## Overview

**Attack Category:** SQL Injection, Code Injection Attack

**Description**: 
An SQL injection attack occurs when malicious SQL code is inserted into an application's input fields to manipulate the backend database. This can lead to unauthorized access, data leakage, or modification of sensitive information. Attackers often exploit weak input validation or improperly handled queries. Implementing input sanitization, parameterized queries, and monitoring database activity are essential to detect and prevent SQL injection attempts.

## Use Case Procedures

### Simulate SQL Injection Event

#### Trigger Condition
```
event1 : ( MatchesFilter("SQL Injection") AND Target Asset ID InGroup("Database") )
```

#### Filter Condition
```
event1 : ( ( Device Event Class ID = 17115389 OR 
            Device Event Class ID = 17107965 OR 
            Device Event Class ID = 17113677 OR 
            Device Event Class ID = 17107789 OR 
            Device Event Class ID = 17106940 OR 
            Device Event Class ID = 17107787 ) AND 
            Device Vendor = TippingPoint )
```

#### Alert Threshold
An alert is triggered when:
* 1 match in 2 minutes

#### Data Correlation
The system correlates events based on the following fields:

**Identical:**
* event1.atkHostName
* event1.Target Zone
* event1.Attacker Zone Resource
* event1.Attacker Address
* event1.Device Custom String5
* event1.tgtHostName
* event1.Target Port
* event1.Target Address
* event1.Target Zone Resource
* event1.Attacker Host Name
* event1.Attacker Port
* event1.Device Custom String1
* event1.Customer Resourcex
* event1.Target Host Name

#### Rule Description
This rule triggers when a SQL injection attack has been attempted. It uses the TippingPoint signatures to identify the SQL injection.

#### Rule Location
```
/All Rules/MSSP/ENC/Use cases/Web portal monitoring/SQL injections/SQL Injection Events
```

## Key Data Elements

| Data Element | Description |
|--------------|-------------|
| Attacker Host Name | Name of the host initiating the SQL injection attempt |
| Attacker Address | Source IP address of the attack |
| Target Address | IP address of the targeted database server |
| Target Port | Port number being targeted (typically database port) |
| Target Zone | Network segment containing the targeted database |
| Device Custom Strings | Additional custom information about the attack |

## Response Procedures

When a SQL injection attempt is detected:

1. Validate the alert to confirm it is a genuine SQL injection attempt
1. Identify the affected application and database components
1. Analyze the attack pattern to understand the injection technique used
1. Block the source IP address if the attack is ongoing
1. Review application logs for evidence of successful exploitation
1. Examine database logs for unauthorized or unusual queries
1. Patch vulnerable application code if necessary

## Risk Mitigation Strategies

To reduce the risk of SQL injection attacks:

1. Implement input validation on all user-supplied data
1. Use parameterized queries instead of dynamic SQL
1. Apply the principle of least privilege for database accounts
1. Employ web application firewalls (WAF) to filter malicious SQL
1. Regularly update and patch database management systems
1. Conduct security code reviews focusing on SQL injection vulnerabilities
1. Perform regular penetration testing of web applications

***
