# Splunk Security Monitoring

## Log Collection

I installed Splunk Enterprise on Ubuntu Server 24.04 and configured it to run under a dedicated service account. I used these inputs to receive Windows logs and Rocky Linux Syslog messages.

```ini
[splunktcp://9997]
disabled = 0

[tcp://5514]
disabled = 0
sourcetype = syslog
```

The Windows Universal Forwarder sent Application, Security and System logs to TCP 9997. I used rsyslog on Rocky Linux to send messages over TCP 5514. I verified both sources in Splunk and restricted the required ports to my lab network using UFW.

## Searches I Used

### Events by Host and Source
```spl
index=* | stats count by host, sourcetype
```

### Successful Logins
```spl
index=* sourcetype="WinEventLog:Security" EventCode=4624 | stats count
```

### Failed Logins
```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625 | stats count
```

### Denied File Access
```spl
index=* sourcetype="WinEventLog:Security" EventCode=4656 Keywords="Audit Failure"
```

I learned that not every 4656 event is a denied request. I had to check the Audit Failure keyword to identify the denied object access attempts.

## Alert Configuration

I configured both searches to run every five minutes with the time range set to All time and the following index time filter.

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625 _index_earliest=-5m
| stats count | where count>=5
```

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4656 Keywords="Audit Failure" _index_earliest=-5m
```

The manual searches returned seven failed logins and two object access requests in a 30-minute indexing window. Neither alert triggered during my test. I found that two of the virtual machine clocks were about eight hours apart and I would synchronize them and retest the alerts before relying on them.

## Dashboard

![My Splunk security monitoring dashboard](../screenshots/splunk-dashboard.png)

The dashboard screenshot shows 26,382 lab events. I configured panels for logons, denied file access, Syslog activity and host counts. I did not treat every collected event or failed logon as an attack.
