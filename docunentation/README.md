# Technical Documentation

## Lab Setup

For this project I used VMware vSphere to create my virtual machines. I installed Windows Server 2025 for my file server and Ubuntu Server 24.04 for Splunk. I used my existing Rocky Linux server for Syslog and my Windows client to test SMB over the network.

| Connection | Port |
| --- | --- |
| Windows client to file server | TCP 445 |
| Windows file server to Splunk | TCP 9997 |
| Rocky Linux to Splunk | TCP 5514 |
| Splunk web interface | TCP 8000 |

## Windows File Server

Once I installed Windows I used ipconfig /all to check my IP configuration and make sure I was using the correct network. I then opened Computer Management and created local users and groups for Accounting, HR and IT.

I used Get-LocalUser to check that the accounts were created. After I created and shared the folders I used Get-SmbShare | Select-Object Name,Path to check the name and location of each share.

I went into the Security tab of each folder and disabled inherited access permissions. I kept Administrators and SYSTEM and gave each department's group access to its own folder.

To test this I signed in as accountinguser and ran these commands in PowerShell.

Get-ChildItem C:&#92;LabShares&#92;HR  
Get-ChildItem C:&#92;LabShares&#92;IT  
Get-ChildItem C:&#92;LabShares&#92;Accounting

The first two commands gave me access denied but I was able to list the Accounting test file. This showed me that the permissions were working because the Accounting user could access its own files and not the other departments' files.

![Department access test](../screenshots/department-access-test.png)

## Windows Auditing

I used auditpol /get /category:&#42; to see which audit policies were already enabled. I then enabled the policies for file system and file share activity so Windows would record successful and failed access requests.

When I tried searching for event 4656 I could not find it at first. I checked the auditing settings on the HR folder and used Get-WinEvent to see if Windows was generating the event. I eventually enabled failure auditing for Handle Manipulation using this command.

auditpol /set /subcategory:"Handle Manipulation" /failure:enable

After I repeated the test I was able to find the event in Splunk. The auditing settings record activity but they do not give users access to the folder.

## Splunk and Rocky Linux

I installed Splunk on Ubuntu and configured it to run as a systemd service under a dedicated Splunk account. On Windows I installed the Universal Forwarder and selected the Application, Security and System logs.

On Rocky Linux I checked that rsyslog was running and created a forwarding rule using TCP. Once I added the rule I ran sudo rsyslogd -N1 to make sure there were no configuration errors. I used sudo systemctl restart rsyslog to apply my changes.

To see if the connection was actually working I ran this command on Rocky Linux.

logger -t sat3611 "SAT3611 Splunk syslog test"

I searched for the same message in Splunk and was able to see that it came from Rocky Linux on TCP port 5514.

![Rocky Linux test](../screenshots/rocky-syslog-test.png)

## Troubleshooting

I was originally using the wrong assigned IP range so I corrected the DHCP and DNS configuration. When Windows gave me system error 1219 I used net use to check for any existing SMB connections. I removed the old connection before trying again with the other account.

Another issue I ran into was that logs I generated were not showing up when I selected the last 15 minutes in Splunk. The VM clocks were about eight hours apart so I used All time and the _index_earliest modifier to find recently indexed logs. If I were to continue the project I would synchronize the clocks and retest my scheduled alerts. I would also configure encrypted log forwarding before using this in a real environment.

## Project Evidence

[Original lab screenshots](../screenshots/README.md)

[Splunk searches](../splunk/README.md)

[Security investigations](../incident-reports/README.md)
