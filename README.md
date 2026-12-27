# Enterprise Infrastructure Security & Monitoring Lab (EISML)

## Project Overview

For my final infrastructure administration project I created a lab that represents a small business with three departments. My goal was to set up a secure Windows file server so employees could access files in their own department but not confidential files in other departments. I also wanted to be able to monitor activity from Windows and Linux using Splunk.

## Lab Environment

| System | Purpose |
| --- | --- |
| Windows Server 2025 | SMB file server and Windows Security logs |
| Windows client | Remote file access testing |
| Ubuntu Server 24.04 LTS | Splunk Enterprise |
| Rocky Linux | DHCP, DNS and Syslog source |
| Windows Server 2022 | Additional DHCP and DNS infrastructure |

I used VMware vSphere to run the virtual machines on an authorized lab network and used test accounts and files. For the final file server I used local users and groups instead of joining it to Active Directory.

```mermaid
flowchart LR
    C[Windows client] -->|SMB TCP 445| W[Windows file server]
    W -->|Universal Forwarder TCP 9997| S[Splunk on Ubuntu]
    R[Rocky Linux] -->|Rsyslog TCP 5514| S
    B[Browser] -->|TCP 8000| S
```

## File Server Configuration

I created Accounting, HR and IT folders under C:\LabShares and shared them through SMB. I set up local groups for each department and configured both share permissions and NTFS permissions. I disabled inherited access permissions on the departmental folders while keeping access for Administrators and SYSTEM.

I enabled Windows auditing for file system and file share activity as well as credential validation. I also added success and failure auditing to the departmental folders. This allowed me to see what a user attempted to access without giving them additional permissions.

## Centralized Monitoring

I installed Splunk Enterprise on Ubuntu and configured it to run under a dedicated service account with systemd. I restricted the required ports to the lab subnet using UFW. On Windows I installed the Universal Forwarder and configured it to send Application, Security and System events to Splunk. On Rocky Linux I configured rsyslog to forward messages over TCP and verified that a test message appeared in Splunk.

After I set up the log forwarders I ran index=&#42; | stats count by host, sourcetype in Splunk to see which systems were sending logs. I wanted to make sure I was receiving logs from both Windows and Rocky Linux before I started looking at security events.

I used index=&#42; sourcetype="WinEventLog:Security" EventCode=4625 | stats count by host to see how many failed logins there were on each host. To look for denied file access I used the search below.

index=&#42; sourcetype="WinEventLog:Security" EventCode=4656 Keywords="Audit Failure"

I added Audit Failure because event 4656 can also show successful requests. I wanted to only see the requests that were denied.

After I got my searches working I created a dashboard so I could see the total events, successful and failed logins, denied file access and Linux Syslog activity in one place. At one point I received 25,468 events from both systems. These were lab events, not confirmed attacks.

## Testing and Results

| Test | Observed result |
| --- | --- |
| Windows client connects to SMB on TCP 445 | Passed |
| IT user attempts to list HR share | Access denied |
| Accounting user attempts to access HR and IT | Access denied |
| Accounting user accesses Accounting folder | Test file listed successfully |
| Windows event forwarding | Application, Security and System logs received |
| Rocky Linux Syslog forwarding | Test message received |
| Denied object access | Event 4656 with Audit Failure found in Splunk |
| Scheduled Splunk alerts | Configured but automatic triggering was not verified |

## Troubleshooting

I ran into an SMB credential conflict when I tried connecting to the HR share with a different account. I used net use to view and remove the existing connection before testing again. I also corrected a DHCP and DNS addressing mistake and resolved a Splunk startup issue by using the dedicated Splunk service account.

At first I could not find the denied access event. I checked Windows Event Viewer, enabled failure auditing for Handle Manipulation and repeated the test. After that I was able to find event 4656 in Splunk with the account, folder and Audit Failure keyword.

The Windows and Ubuntu clocks were about eight hours apart. I used All time and the _index_earliest time modifier to find recently indexed events. I configured two alerts to run every five minutes for repeated failed logins and denied object access. A manual search returned seven failed logons and two object access requests within 30 minutes, but the alerts did not trigger during my test. I would synchronize the clocks and retest the alerts before deploying this in a real environment.

## What I Learned

The biggest thing I learned was that being able to connect to a server does not mean a user has permission to access everything on it. I also learned how to use Windows auditing and Splunk together to see who was trying to access a file and whether the request was allowed or denied. This project helped me understand how system administration and cybersecurity monitoring work together.

## Project Status

Completed December 2026. Core SMB security and centralized logging were verified. Alert validation, time synchronization and encrypted logging remain future improvements.

## Project Documentation and Evidence

[Technical documentation](docunentation/README.md)

[Splunk configuration and SPL searches](splunk/README.md)

[Security investigation reports](incident-reports/README.md)

[Original screenshots and test evidence](screenshots/README.md)

![My Splunk security monitoring dashboard](screenshots/splunk-dashboard.png)

The dashboard captured 26,382 collected events at this point in the lab.
