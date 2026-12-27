# Security Investigation Reports

## Investigation 1: Unauthorized File Access

I signed in as the Accounting test user and tried to access both the HR and IT folders. The requests were denied but I was able to list the files in Accounting.

I used PowerShell to verify the permissions and searched the Windows Security log in Splunk. I found Event 4656 with Audit Failure. The account was accountinguser and the object was C:\LabShares\HR. The process was PowerShell. This showed that Windows blocked the request and the log reached Splunk.

![File access test](../screenshots/department-access-test.png)

![Windows security event](../screenshots/denied-access-event.png)

**Result:** The permission controls worked and the attempt was recorded. These were intentional tests in my isolated lab, not real compromises.

## Investigation 2: Failed Authentication

I entered incorrect passwords for the Accounting test account to generate failed logon events. I searched EventCode 4625 in Splunk and verified that Windows recorded the failed authentication. A later manual search showed seven failed logons over a 30-minute indexing window. I created a scheduled alert for repeated failed logins but it did not trigger during the test.

**Next step:** Synchronize the VM clocks and validate the alert using new test events. In a real environment I would investigate whether the failures were caused by a user mistake or suspicious activity before taking action.
