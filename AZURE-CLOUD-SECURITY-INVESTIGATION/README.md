
# Azure Cloud Security and Digital Forensics Investigation

## Executive Summary

This project documents a controlled cloud security investigation conducted in a real Microsoft Azure environment.

The investigation evaluated the effectiveness of Azure management locks in preventing resource group deletion, including deletion attempts initiated by an authorised account.

Azure Activity Logs were collected and analysed using command-line tools to identify failed deletion attempts, correlate related events, reconstruct an activity timeline and determine the root cause of the failures.

Digital forensic techniques, including SHA-256 hashing, evidence integrity verification, controlled tampering, sanitisation and pseudonymisation, were applied to preserve evidence integrity and protect sensitive information.

The investigation confirmed that the Azure management lock successfully prevented both controlled resource group deletion attempts.

## Investigation Objectives

- Configure and evaluate Azure management locks
- Test the effectiveness of management-plane security controls
- Investigate failed resource group deletion attempts
- Analyse Azure Activity Logs in JSON and CSV formats
- Correlate events using correlation IDs
- Reconstruct a chronological activity timeline
- Identify the root cause of failed operations
- Verify digital evidence integrity using SHA-256
- Demonstrate evidence tampering detection
- Sanitise and pseudonymise evidence for public distribution
- Develop practical cloud security, SOC analysis and digital forensics skills



## Lab Environment

The investigation was conducted in a real Microsoft Azure cloud environment using an Azure for Students subscription.

| Component | Configuration |
|---|---|
| Cloud Provider | Microsoft Azure |
| Subscription | Azure for Students |
| Resource Group | rg-az104-training |
| Region | South Africa North |
| Access Role | Owner |
| Management Lock | protect-az104-training |
| Lock Type | Delete (CanNotDelete) |
| Operating System | macOS |
| Investigation Interface | Azure Portal and Terminal |
| Log Source | Azure Activity Log |
| Evidence Formats | JSON and CSV |
| Hashing Algorithm | SHA-256 |
| Investigation Date | 25 December 2026 |
| Investigation Type | Controlled Security Investigation |

### Resource Tags

| Tag Name | Tag Value |
|---|---|
| CostCenter | Learning |
| Environment | Lab |
| Owner | Redacted |
| Project | AZ104 |
| Purpose | Training |

Resource tags were configured to support resource organisation, ownership identification, cost management and governance.

### Cost Management

A monthly Azure budget of $50 was configured with actual spending alerts at 50%, 80% and 100% of the budget.

The budget was implemented to monitor expenditure during the training activities. Azure budgets provide spending notifications but do not automatically prevent resource consumption.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Azure Portal | Resource configuration and security control testing |
| Azure Resource Manager | Resource management and management lock enforcement |
| Azure Activity Log | Collection of management-plane events |
| macOS Terminal | Command-line investigation |
| JSON | Detailed event and error analysis |
| CSV | Structured log analysis |
| grep | Filtering relevant log events |
| cut | Extracting selected log fields |
| sort | Sorting log records |
| uniq | Identifying and counting distinct correlation groups |
| wc | Counting log records |
| tail | Excluding CSV headers during analysis |
| shasum | SHA-256 hashing and integrity verification |
| cp | Creating a separate evidence copy |
| echo | Performing controlled evidence modification |
| sed | Pseudonymising identifiers and editing checksum references |
| cat | Inspecting evidence file contents |
| GitHub | Investigation documentation and portfolio management |



## Security Control Configuration

### Azure Management Lock

An Azure management lock was configured at the resource group level to protect the training environment against accidental or unauthorised deletion.

| Property | Configuration |
|---|---|
| Lock Name | protect-az104-training |
| Lock Type | Delete (CanNotDelete) |
| Lock Scope | Resource Group |
| Protected Resource | rg-az104-training |
| Lock Notes | Prevent accidental deletion of training resources |
| Configuration Status | Successful |

The CanNotDelete lock allows authorised users to read and modify resources but prevents affected management-plane deletion operations while the lock remains active.

Resources within the resource group inherit the management lock.

### Role-Based Access Control and Management Locks

The account used during the investigation had the Owner role at the subscription level.

Despite having sufficient RBAC permissions to delete the resource group, the deletion attempts were blocked by the management lock.

This demonstrates that Azure management locks override permissions for affected management-plane operations.

However, an Owner with the necessary permissions can remove the management lock and subsequently delete the resource group.

### Management Plane vs Data Plane

Azure management locks protect management-plane operations and do not necessarily protect data-plane operations.

For example, a management lock can prevent the deletion of a storage account through Azure Resource Manager without necessarily preventing the deletion of individual blobs inside that storage account.

### Controlled Security Testing

Two controlled resource group deletion attempts were performed after the management lock was successfully configured.

The purpose was to determine whether the management lock would prevent deletion attempts initiated by an account with sufficient RBAC permissions.

| Test | Expected Result | Actual Result |
|---|---|---|
| Configure management lock | Succeeded | Succeeded |
| First resource group deletion attempt | Blocked | Blocked |
| Second resource group deletion attempt | Blocked | Blocked |

Both deletion attempts failed with the following error information:

- Error Code: ScopeLocked
- HTTP Status Code: 409 Conflict
- Operation: Delete resource group
- Operation Status: Failed
- Event Category: Administrative
- Event Level: Error

### Security Control Effectiveness

The management lock successfully prevented both controlled deletion attempts.

- Total deletion attempts: 2
- Blocked deletion attempts: 2
- Successful deletion attempts: 0
- Observed blocking rate: 100%

The results confirm that the management lock operated as expected under the tested conditions.

The investigation did not establish evidence of malicious activity or account compromise.




## Investigation Methodology

The investigation followed a structured security analysis and digital forensic workflow to collect, examine, analyse, preserve and document evidence.

### 1. Evidence Collection

Azure Activity Logs were accessed through the Azure Portal following the controlled resource group deletion attempts.

The following evidence was collected:

- Resource group configuration
- Management lock configuration
- Failed deletion notifications
- Azure Activity Log events
- Detailed JSON event records
- Exported CSV activity logs

The original CSV evidence was downloaded as QueryResult.csv and retained separately from the derived evidence files.

### 2. JSON Log Analysis

Detailed JSON event records were examined to identify the operation performed, initiating identity, event status, timestamps and failure reason.

The following JSON fields were investigated:

| JSON Field | Investigation Purpose |
|---|---|
| authorization.action | Identify the requested management operation |
| authorization.scope | Identify the affected resource scope |
| caller | Identify the initiating identity |
| claims | Examine identity and authentication-related information |
| correlationId | Associate related events |
| operationId | Identify events belonging to the same operation |
| eventDataId | Identify individual log events |
| eventTimestamp | Determine when the event occurred |
| submissionTimestamp | Determine when the event became available for querying |
| eventName | Identify the event stage |
| category | Classify the event |
| level | Determine the event severity level |
| status | Identify the operation outcome |
| subStatus | Identify the detailed operation status |
| properties.statusMessage | Examine the error code and failure reason |

The authentication claims were examined for contextual information. However, the presence of MFA-related claims alone was not treated as proof that a new MFA challenge occurred during the deletion attempt.

### 3. CSV Log Analysis

The exported CSV file was analysed using macOS Terminal and standard Unix command-line utilities.

The analysis included:

- Inspecting the CSV column headers
- Counting the total number of log events
- Identifying failed operations
- Extracting relevant investigation fields
- Counting distinct correlation IDs
- Grouping related events
- Sorting events chronologically
- Comparing operation start and completion timestamps
- Examining the identities associated with failed operations

### 4. Event Correlation

Related log events were grouped using their correlation IDs.

Started events were associated with their corresponding Succeeded or Failed events to distinguish individual log records from complete operations.

The operationId and eventDataId fields were also examined in the detailed JSON records to understand the relationship between operation identifiers and individual event identifiers.

### 5. Timeline Reconstruction

Log events were arranged chronologically using their UTC timestamps.

The reconstructed timeline established the sequence of resource group configuration, management lock creation and subsequent deletion attempts.

### 6. Root Cause Analysis

Failed deletion events were examined to determine whether the failures resulted from insufficient permissions, management lock enforcement or another operational issue.

The ScopeLocked error code and HTTP 409 Conflict response confirmed that the management lock was responsible for blocking the tested deletion operations.

### 7. Digital Forensic Integrity Verification

SHA-256 hashes were generated for the original evidence and subsequently derived evidence files.

A controlled modification was performed on a separate copy of the original evidence to demonstrate how cryptographic hashing detects changes.

The original evidence remained unchanged during the controlled modification experiment.

The initial hash was recorded after the CSV log analysis. Therefore, integrity verification established consistency from the recorded baseline rather than proving that the evidence had never been modified before hashing.

### 8. Evidence Sanitisation and Pseudonymisation

Sensitive information was removed from a separate evidence file before preparing it for public distribution.

Original correlation IDs were replaced with consistent pseudonymous identifiers while preserving event relationships.

The final public evidence file was independently hashed and successfully verified.

### 9. Investigation Documentation

The investigation methodology, findings, security control effectiveness, forensic procedures and public evidence were prepared for documentation in a GitHub cybersecurity portfolio.




## Event Correlation and Investigation Findings

### Log Analysis Summary

The exported Azure Activity Log contained eight event records associated with four distinct correlation IDs.

| Metric | Result |
|---|---:|
| Total log events | 8 |
| Distinct correlation IDs | 4 |
| Started events | 4 |
| Succeeded events | 2 |
| Failed events | 2 |
| Correlated operations | 4 |
| Successful operations | 2 |
| Failed operations | 2 |
| Resource group deletion attempts | 2 |
| Blocked deletion attempts | 2 |
| Successful deletion attempts | 0 |

### Event Status Distribution

| Event Status | Count | Percentage |
|---|---:|---:|
| Started | 4 | 50% |
| Succeeded | 2 | 25% |
| Failed | 2 | 25% |
| Total | 8 | 100% |

### Correlation ID Analysis

The correlation ID field was extracted from the CSV evidence using command-line utilities.

The following command was used to identify and count distinct correlation IDs:

```bash
tail -n +2 QueryResult.csv | cut -d ',' -f 1 | sort | uniq | wc -l
```

Result:

```text
4
```

Each correlation group contained two related event records.

The following results use pseudonymised correlation IDs to protect the original identifiers.

| Correlation ID | Operation | Event Count | Initial Status | Final Status |
|---|---|---:|---|---|
| CORR-001 | Update resource group | 2 | Started | Succeeded |
| CORR-002 | Add management locks | 2 | Started | Succeeded |
| CORR-003 | Delete resource group | 2 | Started | Failed |
| CORR-004 | Delete resource group | 2 | Started | Failed |

### Correlation ID, Operation ID and Event Data ID

Detailed JSON records were examined to understand how Azure identifies related activities and individual log events.

| Identifier | Purpose |
|---|---|
| correlationId | Associates events belonging to a related activity or broader request |
| operationId | Associates events belonging to a specific operation |
| eventDataId | Identifies an individual event record |

Comparison of the Started and Failed JSON records for the first deletion attempt confirmed that:

- Both records shared the same correlationId
- Both records shared the same operationId
- Each record had a different eventDataId

This confirmed that the two records represented different stages of the same operation rather than two independent deletion attempts.

### Operation Outcome Analysis

Of the four correlated operations, two succeeded and two failed.

- Successful operation rate: 50%
- Failed operation rate: 50%
- Observed deletion blocking rate: 100%

The failed event rate was 25%, while the failed operation rate was 50%.

These percentages differ because a single operation can generate multiple log events.

### Key Investigation Findings

- The resource group update completed successfully
- The management lock was successfully configured
- Both deletion attempts occurred after the management lock was created
- Both deletion attempts were blocked
- No successful resource group deletion was observed in the collected logs
- The failed operations were consistent with the controlled security testing
- No evidence establishing malicious activity or account compromise was identified within the scope of the investigation




## Timeline Reconstruction

The Azure Activity Log events were sorted chronologically to establish the sequence of activities and determine the relationship between management lock configuration and the failed deletion attempts.

All timestamps are recorded in Coordinated Universal Time (UTC).

### Chronological Event Timeline

| Date | Time (UTC) | Correlation ID | Operation | Status |
|---|---|---|---|---|
| 2026-12-25 | 08:21:29.948 | CORR-001 | Update resource group | Started |
| 2026-12-25 | 08:21:32.277 | CORR-001 | Update resource group | Succeeded |
| 2026-12-25 | 08:34:46.134 | CORR-002 | Add management locks | Started |
| 2026-12-25 | 08:34:46.384 | CORR-002 | Add management locks | Succeeded |
| 2026-12-25 | 08:47:17.777 | CORR-003 | Delete resource group | Started |
| 2026-12-25 | 08:47:17.809 | CORR-003 | Delete resource group | Failed |
| 2026-12-25 | 08:47:38.255 | CORR-004 | Delete resource group | Started |
| 2026-12-25 | 08:47:38.333 | CORR-004 | Delete resource group | Failed |

### Operation Duration Analysis

The elapsed time between the Started event and its corresponding final event was calculated for each correlated operation.

| Correlation ID | Operation | Observed Duration | Final Status |
|---|---|---:|---|
| CORR-001 | Update resource group | 2,329 ms | Succeeded |
| CORR-002 | Add management locks | 250 ms | Succeeded |
| CORR-003 | First deletion attempt | 32 ms | Failed |
| CORR-004 | Second deletion attempt | 78 ms | Failed |

The observed durations represent the differences between recorded event timestamps and do not necessarily represent the complete end-to-end processing time.

### Timeline Analysis

The reconstructed timeline established the following sequence:

1. The resource group update completed successfully.
2. The management lock was successfully configured.
3. The first deletion attempt occurred approximately 12 minutes and 31 seconds after the management lock was configured.
4. The first deletion attempt failed.
5. The second deletion attempt started approximately 20.48 seconds after the first deletion attempt started.
6. The second deletion attempt also failed.

Both deletion attempts occurred after the management lock was successfully configured.

The short intervals between the Started and Failed events were consistent with the operations being rejected during management-plane processing.

However, operation duration alone does not establish the reason for failure. The detailed JSON error records were required to confirm management lock enforcement.

### Time Zone Considerations

Azure Activity Log timestamps were recorded in UTC.

South African Standard Time (SAST) is UTC+2.

For example, the first deletion attempt at 08:47:17.777 UTC corresponds to 10:47:17.777 SAST.

UTC was retained throughout the investigation to ensure consistent event correlation and timeline reconstruction.




## Root Cause Analysis

### Investigation Question

Why did both resource group deletion attempts fail despite being initiated by an account with Owner permissions?

### Detailed JSON Event Analysis

The detailed JSON records associated with the failed deletion operations were examined to determine the cause of the failures.

The following fields were extracted from the first failed deletion event.

| JSON Field | Observed Value |
|---|---|
| authorization.action | Microsoft.Resources/subscriptions/resourceGroups/delete |
| authorization.scope | Target resource group scope (redacted) |
| caller | Authorised student account (redacted) |
| eventName | EndRequest |
| category | Administrative |
| level | Error |
| status.value | Failed |
| subStatus.value | Conflict |
| HTTP Status Code | 409 |
| properties.statusMessage error code | ScopeLocked |
| eventTimestamp | 2026-12-25T08:47:17.8091128Z |

### Error Code Analysis

The ScopeLocked error code indicated that the requested operation affected a resource scope protected by an Azure management lock.

The HTTP 409 Conflict response indicated that the requested deletion conflicted with the existing state of the protected resource.

The second failed deletion event was also examined and confirmed to contain the ScopeLocked error.

### Evaluation of Possible Causes

| Potential Cause | Investigation Finding |
|---|---|
| Insufficient RBAC permissions | Not supported as the reported failure cause; the initiating account had Owner permissions |
| Authentication failure | Not indicated by the examined error records |
| Network connectivity failure | Not indicated by the examined error records |
| Resource group not found | Not indicated by the examined error records |
| Management lock enforcement | Confirmed by the ScopeLocked error code |

### Root Cause Identification

The root cause of both failed deletion attempts was the CanNotDelete management lock configured on the resource group.

Although the initiating account possessed Owner permissions, the management lock prevented the affected management-plane deletion operations.

The failures represented successful security control enforcement rather than evidence of a compromised account or malfunctioning Azure service.

### Security Impact Assessment

| Security Property | Observed Impact |
|---|---|
| Availability | Resource group preserved during both deletion attempts |
| Integrity | Resource group deletion prevented under the tested conditions |
| Confidentiality | Not directly evaluated by the management lock test |
| Access Control | RBAC permissions remained subject to management lock restrictions |
| Auditability | Failed operations were recorded in Azure Activity Logs |

### Investigation Classification

| Property | Classification |
|---|---|
| Investigation Type | Controlled Cloud Security Investigation |
| Activity Type | Management-plane deletion attempts |
| Security Control | Azure CanNotDelete Management Lock |
| Control Outcome | Effective under tested conditions |
| Malicious Activity | Not established |
| Account Compromise | Not established |
| Successful Resource Deletion | None observed |
| Observed Security Impact | No successful resource group deletion |

### Security Control Limitations

Azure management locks provide protection against affected management-plane operations but are not a complete security solution.

An identity with sufficient permissions to remove management locks could remove the lock before attempting resource deletion.

Management locks also do not necessarily protect data-plane operations.

Additional controls, including least-privilege RBAC, privileged access management, monitoring, alerting and appropriate backup mechanisms, should be implemented to strengthen resource protection.

### Root Cause Conclusion

Both deletion attempts were rejected because the requested operations conflicted with an active Azure CanNotDelete management lock.

This conclusion was supported by the management lock configuration, chronological event correlation and detailed JSON error records.




## Digital Forensic Analysis and Evidence Integrity

### Evidence Preservation

The original Azure Activity Log CSV file was retained separately from the modified, sanitised and pseudonymised evidence files.

Separate evidence copies were created to ensure that subsequent forensic experiments and evidence preparation activities did not modify the original file.

### Evidence Register

| Evidence ID | Filename | Purpose | Classification |
|---|---|---|---|
| E-001 | QueryResult.csv | Original exported Azure Activity Log | Private |
| E-002 | QueryResult.sha256 | Original evidence checksum | Private |
| E-003 | QueryResult-test.csv | Controlled tampering experiment | Private |
| E-004 | QueryResult-test.sha256 | Tampering verification checksum | Private |
| E-005 | azure-activity-log-sanitised.csv | Evidence with sensitive columns removed | Private |
| E-006 | azure-activity-log-sanitised.sha256 | Sanitised evidence checksum | Private |
| E-007 | azure-activity-log-public.csv | Pseudonymised public evidence | Public |
| E-008 | azure-activity-log-public.sha256 | Public evidence checksum | Public |

### SHA-256 Cryptographic Hashing

The SHA-256 hashing algorithm was used to generate a digital fingerprint of the original evidence.

SHA-256 produces a fixed-length 256-bit hash value, represented by 64 hexadecimal characters.

The following command was executed using macOS Terminal:

```bash
shasum -a 256 QueryResult.csv
```

The generated hash was recorded as the baseline for subsequent evidence integrity verification.

The original hash and checksum file were retained privately.

### Baseline Checksum Creation

The original evidence hash was saved to a separate checksum file using the following command:

```bash
shasum -a 256 QueryResult.csv > QueryResult.sha256
```

The output redirection operator created a separate checksum file without modifying the original CSV evidence.

### Evidence Integrity Verification

The original evidence was verified against its recorded SHA-256 checksum.

```bash
shasum -a 256 -c QueryResult.sha256
```

Observed output:

```text
QueryResult.csv: OK
```

The successful verification confirmed that the current contents of the original evidence matched the previously recorded SHA-256 baseline.

### Sanitised Evidence Integrity

An independent SHA-256 checksum was generated for the sanitised evidence.

```bash
shasum -a 256 azure-activity-log-sanitised.csv > azure-activity-log-sanitised.sha256
```

The sanitised evidence was verified using:

```bash
shasum -a 256 -c azure-activity-log-sanitised.sha256
```

Observed output:

```text
azure-activity-log-sanitised.csv: OK
```

### Public Evidence Integrity

Following pseudonymisation, a separate SHA-256 checksum was generated for the final public evidence file.

```bash
shasum -a 256 azure-activity-log-public.csv > azure-activity-log-public.sha256
```

The public evidence was verified using:

```bash
shasum -a 256 -c azure-activity-log-public.sha256
```

Observed output:

```text
azure-activity-log-public.csv: OK
```

### Evidence Integrity Verification Results

| Evidence | Verification Result |
|---|---|
| Original evidence | Passed |
| Sanitised evidence | Passed |
| Pseudonymised public evidence | Passed |

Each evidence version was independently verified against its corresponding checksum.

The original evidence was also reverified after the evidence sanitisation process to confirm that it remained consistent with its recorded baseline.

### Digital Forensic Principles Demonstrated

- Evidence preservation
- Separation of original and derived evidence
- Cryptographic hashing
- Baseline checksum creation
- Evidence integrity verification
- Evidence classification
- Reproducible forensic procedures

### Forensic Limitations

The original evidence hash was generated after the initial log analysis rather than immediately after acquisition.

Consequently, the recorded checksum establishes evidence integrity from the point at which the baseline was generated.

Hash verification does not independently establish the authenticity, origin or completeness of evidence.

Cryptographic hashing detects changes when compared against a trusted baseline but does not prevent files from being modified.

A formal chain-of-custody process was not implemented during this controlled training investigation.

For future investigations, evidence should be hashed immediately after acquisition, securely stored and accompanied by a documented chain of custody.




## Controlled Evidence Tampering Experiment

### Experiment Objective

The objective of this experiment was to demonstrate how cryptographic hashing can detect unauthorised or accidental modifications to digital evidence.

The experiment was conducted using a separate copy of the original Azure Activity Log CSV file to preserve the original evidence.

### 1. Create an Evidence Copy

A duplicate of the original evidence was created using the following command:

```bash
cp QueryResult.csv QueryResult-test.csv
```

The original evidence was not modified.

### 2. Compare Hashes Before Modification

SHA-256 hashes were generated for both files:

```bash
shasum -a 256 QueryResult.csv QueryResult-test.csv
```

Both files produced identical SHA-256 hashes, confirming that their contents matched at the time of verification.

The actual private evidence hashes are withheld from this public report.

### 3. Perform Controlled Evidence Modification

The test copy was deliberately modified by appending a line of text:

```bash
echo "Tampering test" >> QueryResult-test.csv
```

The append operator added new content to the test file without overwriting its existing contents.

This simulated an unauthorised or accidental modification of digital evidence within a controlled environment.

### 4. Recalculate Evidence Hashes

The SHA-256 hashes of both files were recalculated:

```bash
shasum -a 256 QueryResult.csv QueryResult-test.csv
```

The original evidence retained its recorded SHA-256 hash, while the modified test file produced a different hash.

| Evidence | Before Modification | After Modification |
|---|---|---|
| Original evidence | Hash A | Hash A |
| Test evidence | Hash A | Hash B |

Hash A and Hash B represent different SHA-256 values. The actual values are retained privately.

### 5. Automated Tampering Detection

A separate checksum file was created using the original evidence hash and the modified test filename.

```bash
sed 's/QueryResult.csv/QueryResult-test.csv/' QueryResult.sha256 > QueryResult-test.sha256
```

The modified evidence was then verified against the original baseline hash.

```bash
shasum -a 256 -c QueryResult-test.sha256
```

Observed output:

```text
QueryResult-test.csv: FAILED
shasum: WARNING: 1 computed checksum did NOT match
```

The checksum verification successfully detected that the modified file no longer matched the original evidence baseline.

### 6. Avalanche Effect

The experiment demonstrated the avalanche effect associated with cryptographic hashing.

A small modification to the input data produced a substantially different SHA-256 hash.

This property makes cryptographic hashing useful for detecting changes to digital evidence, including small alterations that may not be immediately apparent during manual inspection.

### Experimental Results

| Test | Expected Result | Actual Result |
|---|---|---|
| Compare original and copied evidence | Identical hashes | Identical hashes |
| Modify test evidence | Hash changes | Hash changed |
| Recalculate original evidence hash | Hash remains unchanged | Hash unchanged |
| Verify modified evidence against original baseline | Verification fails | Verification failed |
| Verify original evidence against its baseline | Verification succeeds | Verification succeeded |

### Security Relevance

Cryptographic integrity verification can support several cybersecurity activities:

- Digital forensic evidence verification
- File integrity monitoring
- Malware sample identification
- Incident response investigations
- Software download verification
- Detection of unauthorised file modifications

### Experiment Limitations

A checksum mismatch indicates that the current file does not match the recorded baseline.

It does not independently identify who modified the file, when the modification occurred or whether the modification was malicious.

Hashing does not prevent evidence modification or automatically restore modified files.

The reliability of checksum verification depends on the trustworthiness and protection of the recorded baseline.

### Experiment Conclusion

The controlled evidence tampering experiment successfully demonstrated that SHA-256 hashing could detect modifications to the test evidence while the original evidence remained consistent with its recorded baseline.

The experiment provided practical experience in evidence preservation, cryptographic hashing and automated integrity verification.




## Evidence Sanitisation and Pseudonymisation

### Objective

The objective of evidence sanitisation was to protect sensitive information while preserving the analytical value of the Azure Activity Log evidence for public distribution.

The original evidence was retained privately, and all sanitisation and pseudonymisation activities were performed on separate derived files.

### 1. Sensitive Information Identification

The original CSV evidence contained eleven columns, some of which included information that was unnecessary for public distribution.

Sensitive information identified during the investigation included:

- Account email addresses
- Subscription information
- Resource identifiers
- Original correlation identifiers
- Tenant and identity information contained in detailed JSON records
- Authentication-related claims
- IP address information contained in detailed JSON records

The original JSON records were excluded from public distribution.

### 2. Evidence Sanitisation

The first six columns of the original CSV file were extracted using the following command:

```bash
cut -d ',' -f 1,2,3,4,5,6 QueryResult.csv > azure-activity-log-sanitised.csv
```

The resulting file retained the fields necessary for event correlation, operation analysis and timeline reconstruction.

| Original Field | Treatment |
|---|---|
| Correlation id | Retained for subsequent pseudonymisation |
| Operation name | Retained |
| Status | Retained |
| Event category | Retained |
| Level | Retained |
| Time | Retained |
| Subscription | Removed |
| Event initiated by | Removed |
| Resource type | Removed |
| Resource group | Removed |
| Resource | Removed |

The sanitised evidence was inspected using:

```bash
cat azure-activity-log-sanitised.csv
```

Inspection confirmed that all eight event records and four distinct correlation groups were preserved.

### 3. Evidence Pseudonymisation

The original correlation IDs were replaced with consistent pseudonymous identifiers using the sed command.

The actual identifier mapping is retained privately.

The following pseudonymous identifiers were assigned:

| Public Identifier | Associated Operation |
|---|---|
| CORR-001 | Update resource group |
| CORR-002 | Add management locks |
| CORR-003 | First resource group deletion attempt |
| CORR-004 | Second resource group deletion attempt |

The resulting evidence was saved as:

`azure-activity-log-public.csv`

Pseudonymisation preserved the relationship between Started events and their corresponding final events without exposing the original correlation identifiers.

### 4. Post-Pseudonymisation Validation

The public evidence was inspected to confirm that the original correlation identifiers had been replaced.

```bash
cat azure-activity-log-public.csv
```

The correlation groups were independently counted using:

```bash
tail -n +2 azure-activity-log-public.csv | cut -d ',' -f 1 | sort | uniq -c
```

Observed output:

```text
2 "CORR-001"
2 "CORR-002"
2 "CORR-003"
2 "CORR-004"
```

The results confirmed that all four correlation groups retained their original event counts.

### 5. Public Evidence Integrity Verification

An independent SHA-256 checksum was generated for the pseudonymised evidence.

```bash
shasum -a 256 azure-activity-log-public.csv > azure-activity-log-public.sha256
```

The checksum was verified using:

```bash
shasum -a 256 -c azure-activity-log-public.sha256
```

Observed output:

```text
azure-activity-log-public.csv: OK
```


### Post-Publication Verification

The published evidence and checksum were downloaded from GitHub and successfully verified using SHA-256.

The downloaded CSV matched the trusted local public evidence baseline.

**SHA-256:**

`e269cedded1d4b76eb5e562a29af4bec731a7cc91714c77d06aaa1b590e66e9c`

**Result:** Passed. No evidence modification detected.


### Evidence Transformation Results

| Metric | Original Evidence | Sanitised Evidence | Public Evidence |
|---|---:|---:|---:|
| CSV columns | 11 | 6 | 6 |
| Log events | 8 | 8 | 8 |
| Distinct correlation groups | 4 | 4 | 4 |
| Failed events | 2 | 2 | 2 |
| Succeeded events | 2 | 2 | 2 |
| Started events | 4 | 4 | 4 |
| Original correlation IDs retained | Yes | Yes | No |
| Account email retained | Yes | No | No |
| Subscription information retained | Yes | No | No |
| Independent checksum verified | Yes | Yes | Yes |

### Data Protection Principles Demonstrated

- Data minimisation
- Evidence confidentiality
- Sensitive information removal
- Identifier pseudonymisation
- Separation of private and public evidence
- Preservation of analytical relationships
- Independent integrity verification

### Limitations

Pseudonymisation does not guarantee complete anonymisation.

The original identifiers may still be recoverable through access to the private mapping or correlation with other available information.

The cut command was sufficient for the inspected CSV dataset but is not a complete CSV parser. More complex CSV files containing embedded commas or multiline fields should be processed using a dedicated CSV parsing library.

The public evidence contains only selected fields and is therefore not a complete substitute for the original forensic evidence.

Detailed root cause findings were established using the original JSON records, which are not included in the public evidence.

### Conclusion

The evidence sanitisation and pseudonymisation process successfully removed selected sensitive information while preserving the event counts, operation outcomes, timestamps and correlation relationships required for the documented investigation.

The final public evidence was independently verified using SHA-256 and prepared for publication in the cybersecurity portfolio.




## Security Recommendations

Based on the investigation findings, the following security controls and operational improvements are recommended to strengthen Azure resource protection, monitoring and forensic readiness.

### 1. Implement Least-Privilege Access

Assign users only the permissions necessary to perform their assigned responsibilities.

- Avoid unnecessary assignment of the Owner role
- Assign appropriate built-in or custom Azure RBAC roles
- Restrict permissions to create, modify and remove management locks
- Conduct periodic access reviews
- Remove unnecessary role assignments
- Apply role assignments at the narrowest appropriate scope

### 2. Implement Privileged Identity Management

Where licensing and organisational requirements permit, implement Microsoft Entra Privileged Identity Management (PIM) to reduce permanent privileged access.

- Configure just-in-time privileged access
- Require approval for sensitive role activation
- Enforce time-limited privileged access
- Require multifactor authentication where appropriate
- Monitor privileged role activation
- Review privileged access assignments regularly

### 3. Strengthen Resource Protection

Implement management locks on critical Azure resources to reduce the risk of accidental or unauthorised deletion.

- Apply CanNotDelete locks to critical resources
- Consider ReadOnly locks where management-plane modification must also be restricted
- Review management lock configurations regularly
- Require approval before removing critical management locks
- Document authorised management lock changes
- Evaluate inherited lock restrictions before resource deployment

Management locks should complement other security controls rather than serve as the sole protection mechanism.

### 4. Implement Azure Activity Log Monitoring

Configure monitoring and alerting for security-sensitive management-plane activities.

Recommended monitoring activities include:

- Resource group deletion attempts
- Successful resource deletions
- Management lock creation
- Management lock removal
- Azure RBAC role assignment changes
- Repeated failed administrative operations
- Unexpected resource configuration changes

Azure Monitor Activity Log alerts and Action Groups can be used to notify responsible personnel when relevant administrative events occur.

### 5. Implement Centralised Security Monitoring

Forward relevant Azure Activity Logs to a centralised monitoring platform.

Recommended technologies include:

- Azure Monitor
- Log Analytics Workspace
- Microsoft Sentinel

Centralised monitoring can support:

- Event correlation
- Security alert generation
- Threat detection
- Incident investigation
- Historical log analysis
- Automated incident response workflows

Log retention requirements and associated ingestion and storage costs should be evaluated before implementation.

### 6. Implement Azure Policy

Use Azure Policy to establish and enforce appropriate resource governance requirements.

Recommended governance controls include:

- Required resource tags
- Approved deployment regions
- Approved resource types
- Resource configuration compliance
- Security configuration auditing

Azure Policy should complement Azure RBAC and management locks as part of a layered governance strategy.

### 7. Strengthen Digital Forensic Readiness

Establish standard operating procedures for collecting, preserving and analysing digital evidence.

- Hash original evidence immediately after acquisition
- Maintain a documented chain of custody
- Record evidence acquisition timestamps
- Record the identity of evidence handlers
- Store original evidence in restricted locations
- Protect recorded checksums against unauthorised modification
- Perform analysis on separate working copies
- Verify evidence integrity before and after relevant handling activities
- Use consistent UTC timestamps during investigations

### 8. Implement Data Protection Controls

Apply appropriate information protection controls to investigation records and exported security logs.

- Restrict access to original forensic evidence
- Encrypt sensitive evidence at rest and in transit
- Remove unnecessary sensitive information before public distribution
- Pseudonymise identifiers where appropriate
- Protect private identifier mappings
- Review screenshots and exported files before publication
- Establish appropriate evidence retention and disposal procedures

### 9. Implement Backup and Recovery Controls

Management locks should not replace backup and disaster recovery mechanisms.

- Configure appropriate backups for critical workloads
- Test restoration procedures periodically
- Implement suitable soft-delete capabilities where supported
- Evaluate recovery time and recovery point objectives
- Maintain documented disaster recovery procedures

### 10. Maintain Cloud Cost Governance

Configure appropriate cost monitoring controls to reduce unexpected cloud expenditure.

- Establish monthly spending budgets
- Configure budget threshold alerts
- Review resource consumption regularly
- Identify unused resources
- Remove unnecessary training resources after completing investigations

Azure budgets provide cost monitoring and notifications but do not automatically enforce a hard spending limit.

### Recommendation Prioritisation

| Recommendation | Suggested Priority |
|---|---|
| Least-privilege RBAC | High |
| Privileged access management | High |
| Critical resource protection | High |
| Activity Log monitoring and alerting | High |
| Digital forensic evidence protection | High |
| Backup and recovery | High |
| Centralised security monitoring | Medium |
| Azure Policy governance | Medium |
| Cloud cost governance | Medium |

The suggested priorities are illustrative and should be adjusted according to organisational risk, resource criticality, licensing requirements and available budget.

### Implementation Status

These recommendations represent proposed security improvements derived from the investigation.

Management locks, resource tagging, budget alerts, manual Activity Log analysis and evidence integrity verification were implemented during the training investigation.

Privileged Identity Management, Microsoft Sentinel, automated security alerting, Azure Policy enforcement and backup solutions were recommended but were not implemented or tested as part of this investigation.




## Conclusion and Lessons Learned

### Investigation Conclusion

This investigation successfully demonstrated the effectiveness of Azure management locks in preventing resource group deletion within a controlled Microsoft Azure environment.

A CanNotDelete management lock was configured on a training resource group, followed by two controlled deletion attempts initiated using an account with Owner permissions.

Both deletion attempts were blocked, demonstrating that Azure management locks can prevent affected management-plane operations despite the initiating identity having sufficient RBAC permissions.

Azure Activity Logs were collected and analysed using JSON records, CSV evidence and command-line utilities.

Event correlation and timeline reconstruction established the sequence of administrative activities, while detailed JSON error analysis confirmed that management lock enforcement was the root cause of both failed deletion attempts.

Digital forensic techniques were applied to verify evidence integrity, detect controlled evidence modification and prepare sanitised and pseudonymised evidence for public distribution.

### Final Investigation Results

| Investigation Metric | Final Result |
|---|---:|
| Total log events analysed | 8 |
| Distinct correlation groups | 4 |
| Successful operations | 2 |
| Failed operations | 2 |
| Resource group deletion attempts | 2 |
| Blocked deletion attempts | 2 |
| Successful deletion attempts | 0 |
| Observed deletion blocking rate | 100% |
| Original evidence integrity verification | Passed |
| Sanitised evidence integrity verification | Passed |
| Public evidence integrity verification | Passed |
| Controlled evidence tampering detection | Successful |
| Confirmed account compromise | None established |

### Key Lessons Learned

#### Cloud Security

- Azure RBAC and management locks serve different security purposes.
- An identity with sufficient RBAC permissions can still be prevented from performing an operation by a management lock.
- Management locks primarily protect affected management-plane operations.
- Management locks are not a substitute for least-privilege access, monitoring or backup controls.
- Cloud security requires multiple complementary layers of protection.

#### Security Operations and Log Analysis

- A single administrative operation can generate multiple log events.
- Correlation IDs help associate related events.
- Operation IDs and event data IDs provide additional investigation context.
- Failed event rates and failed operation rates are different metrics.
- Chronological event analysis helps reconstruct the sequence of activities.
- Detailed error messages are essential for establishing the root cause of operational failures.
- Failed administrative operations do not automatically indicate malicious activity.

#### Digital Forensics

- Original evidence should be preserved separately from working copies.
- SHA-256 hashing supports evidence integrity verification.
- Evidence should be hashed immediately after acquisition.
- A small modification can produce a substantially different cryptographic hash.
- Hash verification detects changes relative to a trusted baseline but does not prevent modifications.
- Evidence integrity and evidence authenticity are different concepts.
- Formal chain-of-custody documentation strengthens forensic accountability.

#### Data Protection

- Original investigation records may contain sensitive information.
- Public evidence should contain only the information necessary for its intended purpose.
- Pseudonymisation can preserve analytical relationships while protecting original identifiers.
- Pseudonymisation does not guarantee complete anonymisation.
- Derived evidence should be independently verified and documented.

### Skills Demonstrated

| Skill Area | Practical Experience |
|---|---|
| Cloud Administration | Azure resource groups, resource tags and budget configuration |
| Cloud Security | Management lock configuration and security control testing |
| Identity and Access Management | Analysis of Owner permissions and management lock restrictions |
| SOC Analysis | Administrative event investigation and failed operation analysis |
| Log Analysis | JSON and CSV evidence examination |
| Event Correlation | Grouping related events using correlation identifiers |
| Timeline Analysis | Chronological event reconstruction and duration calculations |
| Root Cause Analysis | Identification of ScopeLocked and HTTP 409 Conflict |
| Digital Forensics | Evidence preservation, SHA-256 hashing and integrity verification |
| File Integrity Analysis | Controlled evidence modification and checksum mismatch detection |
| Data Protection | Evidence sanitisation and pseudonymisation |
| Command-Line Analysis | Practical use of Unix command-line utilities |
| Technical Documentation | Structured cybersecurity investigation reporting |

### Investigation Limitations

This investigation was conducted within a controlled training environment using a limited dataset of eight Azure Activity Log events.

The observed 100% deletion blocking rate applies only to the two controlled deletion attempts.

The investigation did not establish evidence of a real cyberattack, malicious insider activity or account compromise.

The initial evidence hash was recorded after the initial log analysis, and a formal chain-of-custody procedure was not implemented.

Automated security monitoring, Microsoft Sentinel, privileged access management and backup solutions were not implemented or tested during this investigation.

### Future Development

Future practical investigations will focus on:

- Azure Role-Based Access Control
- Azure Policy and resource governance
- Microsoft Entra ID security
- Azure Monitor security alerting
- Log Analytics and Kusto Query Language
- Microsoft Sentinel and SIEM investigations
- Cloud network security
- Incident detection and response
- Digital forensic evidence acquisition and chain of custody

### Final Statement

This project demonstrates practical experience in cloud security administration, security control validation, SOC log analysis, root cause investigation and digital forensic evidence handling.

The investigation provides a foundation for further development in cloud security, security operations, incident response and digital forensics.




## Supporting Evidence and Project Documentation

### Public Investigation Evidence

The following evidence files have been prepared for public distribution after sanitisation, pseudonymisation and integrity verification.

| Evidence File | Description |
|---|---|
| [Azure Activity Log](evidence/azure-activity-log-public.csv) | Sanitised and pseudonymised Azure Activity Log containing eight events |
| [SHA-256 Checksum](evidence/azure-activity-log-public.sha256) | Integrity verification checksum for the public evidence |

### Public Evidence Verification

To independently verify the integrity of the public evidence, download both evidence files into the same directory and execute:

```bash
shasum -a 256 -c azure-activity-log-public.sha256
```

Expected output:

```text
azure-activity-log-public.csv: OK
```

A successful verification confirms that the downloaded evidence matches the published checksum.

### Investigation Screenshots

The following screenshots are intended to provide visual documentation of the investigation procedures and observed results.

#### Figure 1: Azure Resource Group Configuration

![Azure Resource Group Configuration](screenshots/01-resource-group.png)

Resource group configuration and resource tagging within the Azure training environment.

#### Figure 2: Management Lock Configuration

![Management Lock Configuration](screenshots/02-resource-lock-configuration.png)

Configuration of the CanNotDelete management lock protecting the training resource group.

#### Figure 3: Blocked Resource Group Deletion

![Blocked Resource Group Deletion](screenshots/03-blocked-resource-group-deletion.png)

Azure management lock enforcement preventing resource group deletion.

#### Figure 4: Azure Activity Log Timeline

![Azure Activity Log Timeline](screenshots/04-activity-log-timeline.png)

Administrative events associated with resource group configuration, management lock creation and failed deletion attempts.

#### Figure 5: Failed Deletion Event Details

![Failed Deletion Event Details](screenshots/05-failed-deletion-event-details.png)

Detailed Azure Activity Log information supporting the identification of the ScopeLocked error and HTTP 409 Conflict response.

#### Figure 6: Evidence Integrity Verification

![Evidence Integrity Verification](screenshots/06-evidence-integrity-verification.png)

Command-line evidence hashing, integrity verification and controlled tampering detection.

### Investigation Commands

The command-line procedures used during the investigation are documented separately to support reproducibility.

[View Investigation Commands](commands/investigation-commands.md)

The command reference covers:

- File inspection
- Log event counting
- Failed event identification
- Event correlation
- Timeline reconstruction
- SHA-256 hash generation
- Checksum verification
- Controlled evidence modification
- Evidence sanitisation
- Identifier pseudonymisation

### Project Directory Structure

```text
AZURE-CLOUD-SECURITY-INVESTIGATION/
├── README.md
├── evidence/
│   ├── azure-activity-log-public.csv
│   └── azure-activity-log-public.sha256
├── screenshots/
│   ├── 01-resource-group.png
│   ├── 02-resource-lock-configuration.png
│   ├── 03-blocked-resource-group-deletion.png
│   ├── 04-activity-log-timeline.png
│   ├── 05-failed-deletion-event-details.png
│   └── 06-evidence-integrity-verification.png
└── commands/
    └── investigation-commands.md
```

### Technical References

- [Microsoft Learn - Azure Resource Locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- [Microsoft Learn - Azure Activity Log](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log)
- [Microsoft Learn - Azure Activity Log Event Schema](https://learn.microsoft.com/en-us/azure/azure-monitor/platform/activity-log-schema)
- [Microsoft Learn - Azure RBAC Overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Microsoft Learn - Azure Policy Overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)
- [NIST - Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)

## Author

**Jerry Justice Khoza**

Cybersecurity and Cloud Security Portfolio

Areas of professional development:

- Security Operations Centre (SOC) Analysis
- Cloud Security
- Digital Forensics
- Incident Response
- Identity and Access Management
- Security Monitoring and Log Analysis

GitHub: [khozajj](https://github.com/khozajj)

## Disclaimer

This investigation was conducted in an authorised Microsoft Azure training environment for educational and professional development purposes.

All deletion attempts and evidence modification experiments were controlled and authorised.

Sensitive information has been excluded from the public evidence dataset. Original investigation records are retained privately.

The findings represent observations from a limited training environment and should not be interpreted as evidence of an actual cybersecurity incident.

---

**End of Investigation Report**



