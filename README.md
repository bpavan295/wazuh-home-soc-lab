
# Home SOC Lab Using Wazuh

## About This Project

I built this home SOC lab to get hands-on experience with security monitoring and understand how a SIEM collects and analyzes events from different systems.

I used VMware Fusion on my MacBook to set up Windows 11, Ubuntu, and a Wazuh server. My main focus was collecting Windows security events, monitoring process activity using Sysmon, and checking how those events appeared in the Wazuh dashboard.

I also wanted to understand what happens when an alert doesn't appear as expected and how to troubleshoot it.

## Tools and Environment

- VMware Fusion
- Wazuh SIEM
- Windows 11 Pro
- Ubuntu Linux
- Sysmon
- macOS

## Lab Setup

I started by creating the virtual machines in VMware Fusion.

After installing the operating systems, I configured the virtual network and checked connectivity between the machines.

I then installed Wazuh and configured the Windows endpoint to send security events to the server.

On Windows, I enabled security auditing and installed Sysmon to collect additional process activity.

I also installed a Wazuh agent on Ubuntu.

### Lab Architecture

```text
               MacBook Pro
               VMware Fusion
                     |
          +----------+----------+
          |                     |
       Windows 11             Ubuntu
       Wazuh Agent          Wazuh Agent
       Sysmon               Linux Logs
          |                     |
          +----------+----------+
                     |
                Wazuh Server
                     |
               Wazuh Dashboard
```

## Testing Windows Login Events

One of my first tests was generating failed login attempts on the Windows VM.

I checked the Windows Security logs and searched for the same events in Wazuh.

The event details included:

- Event ID: 4625
- Logon Type: 2 (Interactive)
- Status: 0xC000006D
- Substatus: 0xC000006A

These were failed interactive logins generated during testing, not a remote brute-force attack.

This test helped me understand how Windows authentication events are recorded and how they can be investigated through Wazuh.

## Custom Wazuh Detection Rules

I created two custom detection rules in Wazuh to monitor Windows endpoint activity.

### Rule 100010 - whoami.exe Execution

This rule uses Sysmon Event ID 1 (Process Creation) to detect when `whoami.exe` is executed on the Windows endpoint.

- Rule ID: 100010
- Alert Level: 5
- Data Source: Sysmon
- Detection: whoami.exe process execution

I tested this rule by running `whoami.exe` on Windows and checking the Wazuh dashboard to confirm that the activity was detected.

This was a basic detection test. Running `whoami.exe` is not necessarily malicious because it is also used for legitimate administrative tasks.

### Rule 100011 - Windows Failed Logon

This rule monitors Windows failed authentication events.

- Rule ID: 100011
- Alert Level: 7
- Data Source: Windows Security Events
- Detection: Event ID 4625

The rule uses the existing Wazuh rule ID 60105 as its parent rule.

I generated failed login attempts on my Windows VM and confirmed that Event ID 4625 appeared in Wazuh.

The login attempts were performed locally, so they should not be interpreted as evidence of a remote attack.

### Detection Rule Configuration

The original custom rule configuration is available here:

[View Wazuh Custom Detection Rules](configurations/local_rules.xml)

The file also contains a default example rule provided by Wazuh.

## Issues I Faced

Not everything worked correctly the first time.

Some of the issues I ran into were:

- The Wazuh agent was not showing as active initially.
- I had to troubleshoot network connectivity between virtual machines.
- The Wazuh dashboard was temporarily unavailable after restarting the environment.
- Some events did not appear immediately in the dashboard.
- I had to check the time range and indexing before I could find the expected events.

Working through these problems helped me understand how different parts of the logging pipeline work together.

## What I Learned

This project helped me get practical experience with:

- Setting up a small SIEM environment.
- Collecting Windows security logs.
- Understanding Sysmon process events.
- Searching and reviewing security alerts.
- Creating and testing custom Wazuh detection rules.
- Troubleshooting log collection and visibility issues.

One important thing I learned is that detecting a command does not automatically mean it is malicious. The context of the activity matters when investigating an alert.

## Limitations

- All testing was performed in a controlled lab.
- The `whoami.exe` rule detects process execution but does not determine malicious intent.
- Failed interactive logons do not prove remote attacks.
- I have not yet documented false-positive testing or more advanced detection correlation.
- Linux-specific detection validation is still planned.

## Future Improvements

I plan to improve this lab by:

- Adding more specific detection rules.
- Testing suspicious process activity with additional context.
- Investigating Linux authentication events.
- Documenting false positives and improving detection accuracy.

## Project Evidence

Screenshots from the lab are available in the [screenshots folder](screenshots/).

These include Wazuh event monitoring, custom rule details, and detection validation.

## Skills Practiced

Wazuh SIEM, Windows Event Logs, Sysmon, Endpoint Monitoring, Detection Validation, Security Event Analysis, Alert Triage, Virtualization, and Troubleshooting.
