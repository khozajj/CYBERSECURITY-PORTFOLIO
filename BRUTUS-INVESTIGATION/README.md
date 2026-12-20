BRUTUS SSH LOG INVESTIGATION

Status; Inprogress Overview; Beginer defensive security lab focused on spotting suspicious ssh activity in system log in records.

Method; Reviewed failed and successful SSH log in events correlated source addresses and time stamps Identified the first successful access after repeated attempts.

Task three, UTC login time. Evidence: the wtmp file. Method: parsed the file with the utmp Python script, forcing UTC, and matched the root login from 65.2.168.68. Finding: March 06, 2024, at 06:32:45 UTC. The Mac’s local display was 2 hours ahead.

Task four, SSH session number. Evidence: auth.log. Method: searched for “New session” and matched the root entry at 06:32:44, 1 second from the wtmp timestamp. Finding: session 37.

Task five, persistence account. Evidence: auth.log. Method: searched the authentication log with grep for useradd, the Linux account-creation command, then inspected the matching record’s name-equals field. Finding: the created account was cyberjunkie.

Task six, ATT&CK mapping. Evidence: the attacker created the local account cyberjunky. Method: on the MITRE ATT&CK site, choose Enterprise Techniques, then Create Account, T1136, and its Local Account sub-technique. Finding: T1136 dot 001.

Task seven, SSH session end. Evidence: auth.log. Method: searched session-closure records, ruled out the CRON entry, then traced sshd PID 2491 to attacker IP 65.2.168.68. Finding: the session closed at 06:37:24.
Task 8 – Privileged Command Execution

Objective: Identify the command executed by the attacker using elevated privileges to retrieve a script.

Evidence: auth.log

Method: Searched the authentication log using:

grep sudo auth.log

Examined the commands executed by the backdoor account, cyberjunky, and inspected the COMMAND= field.

Finding: The attacker used curl with root privileges to retrieve a shell script from GitHub.

Key lessons learned:

    sudo allows authorized users to execute commands with elevated privileges.
    cat reads and displays local file contents.
    curl transfers data over a network.
    Authentication logs help reconstruct attacker activities.
    Retrieving a script does not necessarily prove that it was executed.

About

HANDS ON CYBER SECURITY INVESTIGATIONS AND SOC ANALYST PROJECTS
Resources
Readme
Activity
Stars
0 stars
Watchers
0 watching
Forks
0 forks
Releases
No releases published
Create a new release
Packages
No packages published
Publish your first package
Contributors
1 (1)

    @khozajj
    khozajj
