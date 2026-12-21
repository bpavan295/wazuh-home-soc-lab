
# Home SOC Lab Using Wazuh

## About This Project

I built this home SOC lab to get hands-on experience with
security monitoring and understanding how a SIEM collects
and analyzes events from different systems.

I used VMware Fusion on my MacBook to set up Windows 11,
Ubuntu, and a Wazuh server. My main focus was collecting
Windows security events, monitoring process activity
using Sysmon, and checking how those events appeared
in the Wazuh dashboard.

I also wanted to understand what happens when an alert
doesn't appear as expected and how to troubleshoot it.

## Tools and Environment

- VMware Fusion
- Wazuh SIEM
- Windows 11 Pro
- Ubuntu Linux
- Sysmon
- macOS

## Lab Setup

I started by creating the virtual machines in VMware Fusion.

After installing the operating systems, I configured the
virtual network and checked connectivity between the
machines.

I then installed Wazuh and configured the Windows endpoint
to send security events to the server.

On Windows, I enabled security auditing and installed
Sysmon to collect additional process activity.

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

One of my first tests was generating failed login attempts
on the Windows VM.

I checked the Windows Security logs and searched for the
same events in Wazuh.

The event details included:

- Event ID: 4625
- Logon Type: 2
- Status: 0xC000006D
- Substatus: 0xC000006A

These were failed interactive logins generated during
testing, not a remote brute-force attack.

This test helped me understand how Windows authentication
events are recorded and how they can be investigated
through Wazuh.

## Custom Wazuh Detection Rule

I also tested a custom Wazuh rule to detect execution
of `whoami.exe` on the Windows endpoint.

The rule ID was `100010`.

I ran the command on Windows and checked the Wazuh
dashboard to confirm that the activity was detected.

I used this as a basic test to understand how custom
detection rules work and how to validate them.

Running `whoami.exe` is not necessarily suspicious.
It is a common Windows command, so this rule alone
cannot determine whether an activity is malicious.

## Issues I Faced

Not everything worked correctly the first time.

Some of the issues I ran into were:

- The Wazuh agent was not showing as active initially.
- I had to troubleshoot network connectivity between VMs.
- The Wazuh dashboard was temporarily unavailable after
  restarting the environment.
- Some events did not appear immediately in the dashboard.
- I had to check the time range and indexing before I
  could find the expected events.

Working through these problems helped me understand
how different parts of the logging pipeline work together.

## What I Learned

This project helped me get practical experience with:

- Setting up a small SIEM environment.
- Collecting Windows security logs.
- Understanding Sysmon process events.
- Searching and reviewing security alerts.
- Testing a custom Wazuh detection rule.
- Troubleshooting log collection and visibility issues.

One important thing I learned is that detecting a command
does not automatically mean it is malicious. The context
of the activity matters when investigating an alert.

## What I Want to Improve

I plan to expand this lab by:

- Adding more specific detection rules.
- Testing suspicious process activity with additional context.
- Investigating Linux authentication events.
- Documenting false positives and improving detection accuracy.

## Project Evidence

I will add screenshots of the lab setup, Wazuh agents,
Windows security events, and custom detection results
to show the work completed during the project.
