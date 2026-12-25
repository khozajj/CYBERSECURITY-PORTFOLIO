
# Investigation Evidence

This directory contains sanitised and pseudonymised Azure Activity Log evidence.

## Evidence Files

- `azure-activity-log-public.csv` - Public investigation dataset
- `azure-activity-log-public.sha256` - SHA-256 integrity checksum

## Integrity Verification

Run the following command from this directory:

```bash
shasum -a 256 -c azure-activity-log-public.sha256
```

Original evidence and sensitive investigation records are retained privately.
