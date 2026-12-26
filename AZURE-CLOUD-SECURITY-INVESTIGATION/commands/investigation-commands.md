
# Investigation Commands

## 1. Activity Log Analysis

Count lines, including the CSV header:

```bash
wc -l QueryResult.csv
```

Count failed events:

```bash
grep -ic '"Failed"' QueryResult.csv
```

Group events by correlation ID:

```bash
tail -n +2 QueryResult.csv | cut -d ',' -f 1 | sort | uniq -c
```

Reconstruct the event timeline:

```bash
tail -n +2 QueryResult.csv | cut -d ',' -f 1,2,3,6 | sort -t ',' -k 4,4
```

## 2. Evidence Integrity

Generate a SHA-256 checksum:

```bash
shasum -a 256 QueryResult.csv > QueryResult.sha256
```

Verify evidence integrity:

```bash
shasum -a 256 -c QueryResult.sha256
```

## 3. Controlled Tampering Test

```bash
cp QueryResult.csv QueryResult-test.csv
echo "Tampering test" >> QueryResult-test.csv
shasum -a 256 QueryResult.csv QueryResult-test.csv
```

The modified file produced a different checksum.

## 4. Evidence Sanitisation

```bash
cut -d ',' -f 1,2,3,4,5,6 QueryResult.csv > azure-activity-log-sanitised.csv
```

Original correlation IDs were replaced with pseudonyms before publication.

## 5. Public Evidence Verification

```bash
shasum -a 256 -c azure-activity-log-public.sha256
```

Result: Passed.

## Limitations

- The initial checksum was generated after preliminary analysis.
- The cut command is not a complete CSV parser.
- Original evidence and sensitive identifiers remain private.
- Checksum verification establishes integrity against a recorded baseline, not authenticity.
