# Splunk Security Monitoring

## Setting Up Splunk

I installed Splunk Enterprise on Ubuntu Server 24.04. I wanted Splunk to start automatically when I turned on the VM so I used a dedicated Splunk account and configured it as a systemd service.

I edited inputs.conf to allow Splunk to receive Windows logs and Syslog from Rocky Linux.

&#91;splunktcp://9997&#93;  
disabled = 0  
  
&#91;tcp://5514&#93;  
disabled = 0  
sourcetype = syslog

I installed the Universal Forwarder on my Windows file server and selected the Application, Security and System logs. I used TCP port 9997 for Windows and TCP port 5514 for Rocky Linux. I also configured UFW to only allow the necessary connections from my lab network.

## Searching the Logs

After I set up the forwarders I wanted to make sure the logs were actually going to Splunk. The first search I ran was index=&#42; | stats count by host, sourcetype. This allowed me to see what systems were sending logs and what type of logs they were sending.

![Logs from both systems](../screenshots/centralized-log-counts.png)

I used EventCode 4624 to see how many successful logins there were and EventCode 4625 to see how many failed logins there were.

index=&#42; sourcetype="WinEventLog:Security" EventCode=4624 | stats count

index=&#42; sourcetype="WinEventLog:Security" EventCode=4625 | stats count

When I tried to look for unauthorized file access I learned that event 4656 does not always mean that a request was denied. This is why I added Keywords="Audit Failure" to my search.

index=&#42; sourcetype="WinEventLog:Security" EventCode=4656 Keywords="Audit Failure"

I was able to find the Accounting user and the HR folder the user tried to access.

![Object access event](../screenshots/denied-access-event.png)

## Creating My Dashboard and Alerts

Once I was able to search through the logs I saved my searches to a Classic Dashboard. I wanted to see how many events were collected, how many logins were successful or failed and how much Linux activity was coming in without having to type the search every time.

![My Splunk dashboard](../screenshots/splunk-dashboard.png)

At the time of this screenshot the dashboard was showing 26,382 lab events. This does not mean that 26,382 attacks took place.

I also wanted Splunk to let me know if someone tried to log in five or more times unsuccessfully within five minutes so I created an alert with this search.

index=&#42; sourcetype="WinEventLog:Security" EventCode=4625 &#95;index&#95;earliest=-5m  
| stats count | where count&gt;=5

For my second alert I wanted to know if someone requested access to a file and Windows denied it. I used the same 4656 search from earlier with _index_earliest=-5m added to it.

index=&#42; sourcetype="WinEventLog:Security" EventCode=4656 Keywords="Audit Failure" &#95;index&#95;earliest=-5m

I scheduled both alerts to run every five minutes. When I searched manually I found seven failed logins and two object access requests indexed within the last 30 minutes. I was able to see the events but the alerts did not trigger. I found that the clocks on the virtual machines were about eight hours apart. If I were to continue this project I would synchronize the clocks and retest the alerts.
