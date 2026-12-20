# CYBERSECURITY-PORTFOLIO
HANDS ON CYBER SECURITY INVESTIGATIONS AND SOC ANALYST PROJECTS

## BRUTUS SSH LOG INVESTIGATION
Status; Inprogress
Overview;
Beginer defensive security lab focused on spotting suspicious ssh activity in system log in records.

Method;
Reviewed failed and successful SSH log in events
correlated source addresses and time stamps
Identified the first successful access after repeated attempts. 

Task three, UTC login time. 
Evidence: the wtmp file. 
Method: parsed the file with the utmp Python script, forcing UTC, and matched the root login from 65.2.168.68.
Finding: March 06, 2024, at 06:32:45 UTC. The Mac’s local display was 2 hours ahead.

Task four, SSH session number.
Evidence: auth.log.
Method: searched for “New session” and matched the root entry at 06:32:44, 1 second from the wtmp timestamp.
Finding: session 37.

Task five, persistence account. 
Evidence: auth.log.
Method: searched the authentication log with grep for useradd, the Linux account-creation command, then inspected the matching record’s name-equals field. 
Finding: the created account was cyberjunkie.
