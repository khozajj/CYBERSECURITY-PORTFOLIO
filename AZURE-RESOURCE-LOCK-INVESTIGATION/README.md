# Azure Resource Lock and Activity Log Investigation

## Overview

This project demonstrates Azure resource management,
cloud governance, security control testing and
Activity Log analysis in a simulated Azure environment.

The investigation focuses on configuring a resource
lock, testing its effectiveness against deletion
attempts and analysing the recorded activity logs.

## Objective

- Create and configure an Azure resource group
- Apply resource tags for resource classification
- Configure a CanNotDelete management lock
- Test the effectiveness of the resource lock
- Investigate failed deletion attempts
- Identify the user responsible for the operations
- Develop evidence-based security conclusions

## Lab Environment

- Platform: Azure Portal Simulator
- Cloud provider: Microsoft Azure (simulated)
- Directory: Default Directory
- Subscription: Learning subscription (simulated)
- Region: West Europe
- Resource group: rg-learn-azure
- Tools: Azure Portal, Resource Locks and Activity Log

All activities were performed in an educational
simulation without accessing a live Azure
production environment.

## Resource Configuration

| Parameter | Configuration |
| --- | --- |
| Resource group | rg-learn-azure |
| Subscription | Learning subscription |
| Region | West Europe |
| Tag name | env |
| Tag value | learning |
| Deployment status | Succeeded |

## Security Control Implementation

A CanNotDelete management lock was applied to the
resource group to prevent accidental or unauthorised
deletion through the Azure management plane.

### Lock Configuration

| Parameter | Configuration |
| --- | --- |
| Lock name | protect-rg |
| Lock type | CanNotDelete |
| Scope | Resource group |
| Target | rg-learn-azure |

### Implementation Steps

1. Opened the resource group.
2. Navigated to Settings.
3. Selected Locks.
4. Entered the lock name protect-rg.
5. Selected the Delete lock type.
6. Added the lock.
7. Verified that the lock was successfully applied.

### Reason for Selecting CanNotDelete

The CanNotDelete lock was selected because it
prevents resource deletion while allowing
authorised users to read, create and modify
resources.

Resources deployed within the resource group
inherit the management lock.

## Security Control Testing

The effectiveness of the CanNotDelete management
lock was tested by attempting to delete the
protected resource group.

### Testing Procedure

1. Navigated to the resource group overview.
2. Selected Delete resource group.
3. Observed that the deletion was blocked.
4. Repeated the deletion attempt.
5. Verified that the resource group remained intact.
6. Opened the Activity Log to investigate the events.

### Test Results

| Parameter | Result |
| --- | --- |
| Target resource group | rg-learn-azure |
| Security control | CanNotDelete lock |
| Expected result | Deletion blocked |
| Actual result | Deletion blocked |
| Total deletion attempts | 7 |
| Successful deletions | 0 |
| Blocked deletions | 7 |
| Test outcome | Passed |

The management lock successfully prevented all
seven deletion attempts in the simulated
Azure environment.

## Activity Log Investigation

The Azure Activity Log was examined to identify
and analyse management operations associated
with the protected resource group.

### Investigation Procedure

1. Opened the Activity Log.
2. Identified successful resource group creation.
3. Identified successful lock creation.
4. Identified failed deletion operations.
5. Identified the account initiating the operations.
6. Recorded the timestamps of the deletion attempts.
7. Analysed the results and established findings.

### Event Summary

| Operation | Status | Count |
| --- | --- | --- |
| Resource group creation | Succeeded | 1 |
| Lock creation | Succeeded | 1 |
| Deletion blocked | Failed | 7 |
| Total events | | 9 |

### Deletion Attempt Timeline

| Attempt | Time | Operation | Status |
| --- | --- | --- | --- |
| 1 | 21:39:53 | Delete | Blocked |
| 2 | 21:40:19 | Delete | Blocked |
| 3 | 21:41:52 | Delete | Blocked |
| 4 | 21:42:37 | Delete | Blocked |
| 5 | 21:43:03 | Delete | Blocked |
| 6 | 21:43:22 | Delete | Blocked |
| 7 | 21:44:01 | Delete | Blocked |

### Account Identification

- Account: learner@msdevbuild.com
- Target: rg-learn-azure
- First deletion attempt: 21:39:53
- Last deletion attempt: 21:44:01
- Duration: 4 minutes and 8 seconds
- Successful deletions: 0

### Evidence Limitations

The simulator displayed an apparent inconsistency
between the resource group creation time and the
lock creation time.

Full dates and time zones were not available in
the Activity Log view. Therefore, the complete
chronological sequence could not be independently
verified.

## Investigation Findings

The following findings were established during
the Activity Log investigation:

- The resource group was successfully created.
- The CanNotDelete management lock was successfully applied.
- Seven deletion attempts were recorded.
- All deletion attempts were initiated by the same account.
- All seven deletion attempts were blocked.
- No successful resource group deletion was recorded.
- The resource group remained intact.
- The management lock performed as expected.

### Security Assessment

Repeated failed deletion attempts may indicate
suspicious activity, unauthorised operations,
accidental actions or legitimate security testing.

However, the Activity Log alone does not establish
malicious intent.

In this investigation, the deletion attempts were
part of authorised security control testing.

### Security Recommendations

- Apply CanNotDelete locks to critical Azure resources.
- Implement the principle of least privilege using RBAC.
- Monitor Azure Activity Logs regularly.
- Configure alerts for failed resource deletion operations.
- Monitor the removal of management locks.
- Export Activity Logs for long-term retention and analysis.
- Investigate unexpected or repeated deletion attempts.


## Conclusion

This project successfully demonstrated the
implementation and testing of an Azure
CanNotDelete management lock in a simulated
cloud environment.

The management lock prevented all seven deletion
attempts, achieving a 100% prevention rate
during the controlled test.

The Activity Log investigation successfully
identified the initiating account, targeted
resource, operation status and event timestamps.

The investigation also demonstrated the importance
of distinguishing suspicious activity from
confirmed malicious behaviour.

Management locks provide an additional layer of
protection against resource deletion but should
be used alongside RBAC, monitoring and other
cloud security controls.

## Skills Demonstrated

- Azure resource management
- Cloud governance
- Resource tagging
- Management lock configuration
- Security control validation
- Azure Activity Log analysis
- Security event investigation
- Event timeline reconstruction
- Evidence-based security assessment
- Technical documentation


## Screenshot Evidence

### 1. Successful Resource Group Deployment

Evidence of successful resource group creation.

![Resource Group Deployment](screenshots/01-deployment.png)

### 2. Resource Group Configuration

Evidence of the resource group configuration,
region and assigned tag.

![Resource Group Configuration](screenshots/02-resource-group.png)

### 3. Management Lock Configuration

Evidence of the CanNotDelete management lock
applied at the resource group scope.

![Management Lock](screenshots/03-management-lock.png)

### 4. Activity Log Investigation

Evidence of seven blocked deletion attempts
recorded in the Azure Activity Log.

![Activity Log](screenshots/04-activity-log.png)
