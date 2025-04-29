# Unauthorized Location-Based Attack SOP

*By Ashwin Shibu*

## Overview

**Attack Category:** Unauthorized Location-Based Attack, Location-Based Attack

**Description:** 
An unauthorized location-based attack occurs when access to an organization's systems is attempted from a geographic location that is not permitted or expected for the user. This may involve the use of stolen credentials or location-masking tools such as VPNs. Monitoring IP addresses and geolocation data is essential for identifying unusual access patterns and preventing unauthorized entry into the system.

## Use Case Procedures

### Login Attempt Detected from Two Geo Locations

#### Trigger Condition
```
event1 : ( Category Outcome = /Success AND 
           Target User Name Is NOT NULL AND 
           Category Behavior = /Authentication/Verify AND 
           NotType = Correlation AND 
           Attacker Geo Country Name Is NOT NULL )
```

#### Alert Threshold
An alert is triggered when:
* 2 matches in 10 minutes

#### Data Correlation
The system correlates events based on the following fields:

**Unique:**
* event1.Attacker Geo Country Code

**Identical:**
* event1.Target User Name
* event1.Customer Resource

#### Rule Description
This rule will trigger when at least 2 successful login attempts within 10 minutes have been detected from two different countries.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Remote access monitoring/Unauthorized location-based access/Login Attempt Detected from Two Geo Location
```

### VPN Access from Suspicious Country

#### Trigger Condition
```
event1 : MatchesFilter("VPN Activity from Suspicious Country")
```

#### Filter Condition
```
event1 : ( Device Product = ASA AND 
           Type != Correlation AND 
           Device Vendor = CISCO AND 
           ( Device Event Class ID = 722032 OR 
             Device Event Class ID = 722034 OR 
             Device Event Class ID = 722033 OR 
             Device Event Class ID StartsWith 611 OR 
             Device Event Class ID = 716001 ) AND 
           NotInActiveList("Valid VPN Countries") AND 
           NotInActiveList("Valid VPN Countries") )
```

#### Alert Threshold
An alert is triggered when:
* 1 match in 1 minute

#### Data Correlation
The system correlates events based on the following fields:

**Unique:**
* event1.Attacker Geo Country Name

**Identical:**
* event1.tgtUserName
* event1.Target Geo Country Name
* event1.Customer Resource
* event1.tgtAddress

#### Rule Description
This rule will trigger when at least 1 successful login attempt happens via VPN from a suspicious country.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Remote access monitoring/Unauthorized location based access/VPN Access from Suspicious Country
```

## Key Data Elements

| Data Element | Description |
|--------------|-------------|
| Attacker Geo Country Name | Geographic origin country of the login attempt |
| Attacker Geo Country Code | Country code of origin location |
| Target User Name | Username of the account being accessed |
| Customer Resource | Information about the targeted resource |
| Target Address | IP address of the system being accessed |
| Device Vendor/Product | Security device that detected the event (e.g., CISCO ASA) |

## Response Procedures

When unauthorized location-based access is detected:

1. Verify if the user has a legitimate reason to access from the unusual location
1. Check if the user is traveling and has notified IT of their location change
1. Confirm if a VPN or proxy might be causing a false geographical indicator
1. If suspicious, lock the affected account immediately
1. Contact the account owner through previously established channels
1. Review recent activities performed by the account for signs of compromise
1. Document the incident and geographic anomaly pattern

## Risk Mitigation Strategies

To reduce the risk of unauthorized location-based attacks:

1. Implement geofencing policies that restrict access to specific countries
1. Maintain and regularly update lists of approved countries for VPN access
1. Require multi-factor authentication for logins from new locations
1. Use adaptive authentication that considers location as a risk factor
1. Establish a travel notification process for users traveling internationally
1. Configure automated alerts for login attempts from high-risk countries
1. Conduct regular reviews of VPN access logs for geographical anomalies

***

[[Home]] | [[Security SOPs]] | [[Network Security]]