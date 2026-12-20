# Brutus SSH Log Investigation

**Status:** Completed

**Platform:** Hack The Box – Sherlocks

**Difficulty:** Beginner

## Overview

A defensive cybersecurity investigation focused on identifying suspicious SSH activity, brute-force attacks, unauthorized access, persistence mechanisms and privileged command execution through Linux authentication logs.

## Investigation Objectives

- Identify the source of the brute-force attack.
- Investigate unauthorized SSH access.
- Reconstruct the attack timeline.
- Identify persistence mechanisms.
- Investigate privileged command execution.
- Map attacker activities to the MITRE ATT&CK framework.

## Investigation Methodology

- Reviewed failed and successful SSH authentication events.
- Correlated source IP addresses and timestamps.
- Investigated suspicious account creation.
- Analysed privileged commands.
- Correlated session and process IDs.
- Documented investigation findings.

## Task 1 – Brute-Force Attack Identification

**Evidence:** `auth.log`

**Method:** Analysed failed SSH authentication attempts and identified the source IP address associated with repeated login failures.

**Finding:** The attacker performed the brute-force attack from IP address `65.2.168.68`.

## Task 2 – Successful Unauthorized Access

**Evidence:** `auth.log`

**Method:** Examined successful SSH authentication events and correlated the source IP address with the previously identified brute-force attempts.

**Finding:** The attacker successfully gained access to the `root` account.

**Security Impact:** The root account has administrative privileges, giving the attacker extensive control over the Linux system.

## Task 3 – UTC Login Time

**Evidence:** `wtmp`

**Method:** Parsed the file using the utmp Python script, forcing UTC, and identified the suspicious root login.

**Finding:** March 6, 2024, at 06:32:45 UTC.

## Task 4 – SSH Session Number

**Evidence:** `auth.log`

**Method:** Searched for new session records and correlated the root session with the login timestamp.

**Finding:** Session 37.

## Task 5 – Persistence Account

**Evidence:** `auth.log`

**Method:** Used grep to search for useradd events and examined the account creation records.

**Finding:** The attacker created a local account named `cyberjunky`.

## Task 6 – MITRE ATT&CK Mapping

**Evidence:** Creation of an unauthorized local account.

**Method:** Examined the MITRE ATT&CK Enterprise framework to identify the corresponding persistence technique.

**Finding:** T1136.001 – Create Account: Local Account.

## Task 7 – SSH Session Termination

**Evidence:** `auth.log`

**Method:** Investigated session closure records, excluded unrelated CRON activity and correlated SSH process ID 2491 with the attacker's connection.

**Finding:** The SSH session closed at 06:37:24.

## Task 8 – Privileged Command Execution

**Evidence:** `auth.log`

**Method:** Searched for privileged commands using:

```bash
grep sudo auth.log
```

Examined commands executed by the backdoor account and inspected the COMMAND field.

**Finding:** The attacker used curl with root privileges in an attempt to retrieve a shell script from GitHub.

The available evidence does not establish whether the script was saved or executed.

## Investigation Summary

The investigation identified an SSH brute-force attack that resulted in unauthorized access to the root account.

The attacker subsequently established persistence by creating a local account and used elevated privileges to access sensitive system information and attempt to retrieve a shell script.

Authentication logs were used to correlate these activities and reconstruct the attacker's behaviour.

## Tools Used

- Linux Terminal
- Grep
- Python
- MITRE ATT&CK Framework
- Hack The Box Sherlocks
- GitHub

## Skills Demonstrated

- Linux authentication log analysis
- SSH brute-force investigation
- Incident investigation
- Digital forensic analysis
- Timestamp correlation
- Process ID correlation
- Attack timeline reconstruction
- Persistence detection
- Privileged command analysis
- MITRE ATT&CK mapping
- Technical documentation

## Key Lessons Learned

- Authentication logs provide valuable evidence during security investigations.
- Failed and successful login events can help identify brute-force attacks.
- Process IDs help correlate related security events.
- Unauthorized account creation can indicate persistence.
- Sudo allows authorized users to execute commands with elevated privileges.
- Cat reads and displays local file contents.
- Curl transfers data over a network.
- Attempting to retrieve a script does not necessarily prove its execution.

## Conclusion

This investigation strengthened my practical understanding of security monitoring, Linux authentication logs, incident investigation and attacker behaviour.

I successfully correlated security events, identified unauthorized access, investigated persistence mechanisms and analysed privileged command activity.

This project demonstrates foundational practical cybersecurity skills relevant to a Junior SOC Analyst role.

**Project Status:** Completed – 8/8 Tasks
