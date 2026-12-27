# Technical Documentation

## Environment Setup

I configured my virtual machines in VMware vSphere. The Windows Server 2025 VM provided SMB file sharing, Ubuntu hosted Splunk Enterprise and Rocky Linux forwarded Syslog messages. The Windows client was used to test file access over the network.

| Connection | Transport |
| --- | --- |
| Windows client to file server | TCP 445 |
| Windows Universal Forwarder to Splunk | TCP 9997 |
| Rocky Linux Syslog to Splunk | TCP 5514 |
| Splunk web interface | TCP 8000 |

## Windows File Server

I created local users and groups for Accounting, HR and IT. I created folders under C:\LabShares and configured the SMB and NTFS permissions. I disabled inherited access permissions on departmental folders and kept Administrators and SYSTEM access. I used the following commands to verify the setup.

```powershell
Get-LocalUser
Get-SmbShare | Select-Object Name,Path
Get-ChildItem C:\LabShares\Accounting
```

I enabled the relevant Windows audit policies to record file access and credential activity. I also configured the auditing entries on the shared folders. Auditing records activity without granting access.

## Splunk and Linux

I configured Splunk to run as its own service account with systemd and set up the receiving ports. I installed the Universal Forwarder on Windows and set it to collect Security, Application and System logs. On Rocky Linux I created a TCP forwarding rule in rsyslog, validated the configuration and used logger to send a test message.

```bash
sudo rsyslogd -N1
sudo systemctl restart rsyslog
logger -t sat3611 "SAT3611 Splunk syslog test"
```

## Troubleshooting

I corrected my assigned DHCP and DNS addressing after noticing that I was using the wrong lab subnet. I resolved an SMB connection conflict by removing the cached connection before testing another user's credentials. I also resolved Splunk startup permissions and added failure auditing for Handle Manipulation when the denied-access event did not appear at first.

The VM clocks were not synchronized, so I used All time and _index_earliest when searching recently indexed events. I would synchronize time, validate the scheduled alerts and configure encrypted logging before using this design in a real business environment.

## Project Evidence

[Original lab screenshots](../screenshots/README.md)

[Splunk configuration and searches](../splunk/README.md)

[Security investigation results](../incident-reports/README.md)
