# Velociraptor DFIR artifacts

Custom [Velociraptor](https://docs.velociraptor.app/) artifacts for Windows triage and hunting.

| Artifact | What it finds | Data source |
|---|---|---|
| `Custom.Windows.DetectRansomNoteFiles` | Files named like common ransom notes in user profiles and ProgramData | File system |
| `Custom.Windows.Sysmon.LsassAccess` | Processes opening lsass.exe, with the access mask and call trace | Sysmon event 10 |
| `Custom.Windows.EncodedPowerShell` | PowerShell started with an encoded command, with the payload decoded | Process list, Sysmon event 1 |
| `Custom.Windows.SuspiciousCertutilUsage` | certutil used to download or decode files | Process list, Sysmon event 1 |
| `Custom.Windows.SuspiciousScheduledTasks` | Scheduled tasks that run from writable folders or use commonly abused binaries | Task XML files |

## Using them

1. Download the `.yaml` file from `artifacts/`.
2. In the Velociraptor GUI, open **View Artifacts**, choose **Add an Artifact**, paste the YAML and save. From the command line: `velociraptor --definitions artifacts/ artifacts list`.
3. Run it as a collection on one endpoint first, then as a hunt.

The Sysmon artifacts read the local `Microsoft-Windows-Sysmon/Operational` log, so they only see what the Sysmon config records and what the log still holds.

## Testing

Check that an artifact parses before importing it:

```
velociraptor --definitions artifacts/ artifacts verify artifacts/*.yaml
```

Then collect it locally against a lab VM:

```
velociraptor --definitions artifacts/ artifacts collect Custom.Windows.SuspiciousScheduledTasks --format json
```

## Tuning

Every artifact exposes its globs, regexes and allowlists as parameters. Hits are leads for review, not verdicts: admin tools, installers and security products trigger several of these.
