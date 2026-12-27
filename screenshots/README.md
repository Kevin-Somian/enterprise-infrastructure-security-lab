# Project Screenshots

These are screenshots I took while working on my Enterprise Infrastructure Security & Monitoring Lab. The IP addresses and hostnames shown are from an isolated lab environment using test accounts and test files.

## Department Access Test

I signed in as the Accounting test user and tried to access HR and IT. Both requests were denied while I was able to list the test file in Accounting. This shows that the NTFS permissions were working as intended.

![Department access test](department-access-test.png)

## Centralized Windows and Linux Logs

I used Splunk to count events by host and sourcetype. This search returned 25,355 events from Windows and Rocky Linux.

![Centralized log counts](centralized-log-counts.png)

## Rocky Linux Syslog

I sent a test message from Rocky Linux using logger and verified that Splunk received it through TCP port 5514.

![Rocky Linux Syslog test](rocky-syslog-test.png)

## Investigating File Access

I found Windows event 4656 after the Accounting user tried to access HR. This screenshot shows the account involved, the object requested and the PowerShell process. I checked the Audit Failure keyword in the event to determine whether the request was denied.

![Object access event](denied-access-event.png)

## Splunk Dashboard

I created a dashboard to monitor successful and failed logins, file access attempts and Linux Syslog activity. This screenshot shows 26,382 collected lab events at the time I captured it. These counts represent lab activity and are not confirmed attacks.

![Splunk dashboard](splunk-dashboard.png)
