Ops 401 Class 19 Reading Notes


Amazon GuardDuty is a threat detection service that continuously monitors for malicious or unauthorized behavior to help protect your AWS accounts and workloads. Here's the information you're looking for:

## Indicators of Compromise (IoCs) Detected by GuardDuty: GuardDuty can detect various types of IoCs, including but not limited to:

* Unauthorized or unusual API calls
* Attempts to disable security logging or to hide traces of activity
* Compromised EC2 instances that might be crypto mining
* EC2 instances involved in outbound DDoS attacks
* Anomalous behavior, such as traffic from a previously unseen country, a sudden increase in volume or frequency of API calls, etc.
* Malware and command-and-control callbacks
* Unauthorized deployments or infrastructure modifications

## Data Sources Used by GuardDuty: GuardDuty uses the following data sources

* AWS CloudTrail Event Logs: GuardDuty analyzes AWS API calls in your account, looking for unusual or unauthorized behavior.
VPC Flow Logs: GuardDuty analyzes network traffic in your AWS environment, helping to identify suspicious traffic or behavior.
DNS Logs: GuardDuty analyzes DNS request logs to identify possible malicious domains being accessed by resources in your AWS account.


## Detection of Malicious Activity Based on Access Behavior

* GuardDuty uses machine learning to establish a baseline of normal behavior in your AWS environment by analyzing historical AWS CloudTrail data, VPC Flow Logs, and DNS Logs. Once it establishes this baseline, it continuously monitors and analyzes account behavior and network traffic patterns. When it identifies activity that deviates from the norm, it generates a finding. This could include unusual API calls, potentially unauthorized deployments, or unexpected network traffic patterns. For example, if GuardDuty observes data transfer from an EC2 instance to an IP address that is known to be malicious, it will raise a finding.