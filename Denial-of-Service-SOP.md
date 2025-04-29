- Attack Category: Denial of Service (DOS), Network-Based Attack
- Description: A DoS attack is a malicious attempt to overwhelm a system or network with excessive traffic, causing service disruption and making it inaccessible to legitimate users.

- Triggering Condition:
This use case is activated when a specific security event (event1) matches the filter "TippingPoint SMS Denial of Service Attacks" and does not match any of the entries in the "All Network Based Suppression Lists" filter. This condition detects potential denial-of-service activity while avoiding false positives from known, suppressed sources.

- Aggregation: 

&nbsp;&nbsp;&nbsp;&nbsp; <u>__Time-based aggregation__</u> is applied by grouping events that match the triggering condition within a two-minute window, requiring at least one matching event for further analysis or alerting.

&nbsp;&nbsp;&nbsp;&nbsp; <u>**Field-based aggregation**</u> is implemented across several fields associated with the event. These include both attacker and target attributes, enabling detailed correlation and context-based grouping. The fields used are:

These fields collectively help in identifying recurring patterns or repeated attack behaviors based on the involved source and destination entities.


