# Triage report: Windows TDrive executable appears to do nothing when launched

## Summary

A Windows user reported that the downloaded TDrive executable produced no visible result when launched after extracting the release ZIP. No diagnostics were provided, so this remains an unconfirmed startup report.

## Community report

On September 12, 2026, Taham said they downloaded the TDrive v1.8.1 release, extracted the ZIP, and double-clicked `tdrive.exe`, but “nothing” happened. The user confirmed they were on Windows. The maintainer suggested using Windows' “More info” → “Run anyway” flow if a blue SmartScreen popup appeared, but the user said that was not the observed situation.

Source: Telegram export, lines 19–55 (September 12, 01:32–01:40).

## Information missing

- Exact Windows version and architecture.
- Whether this was the portable ZIP or another release artifact.
- Whether the process appeared briefly in Task Manager.
- Windows Event Viewer / Application Error details.
- Console output when launched from PowerShell or Command Prompt.
- Whether required runtime dependencies were available.
- Whether antivirus, SmartScreen, or other endpoint protection blocked execution.

## Expected behaviour

A valid release executable should either start normally or present a useful error message. Silent termination without diagnostic information should be investigated if reproducible.

## Acceptance criteria

1. The report is reproduced on a supported Windows configuration or closed as unreproducible with evidence.
2. Startup failures produce a discoverable diagnostic/log entry.
3. Release packaging and runtime dependencies are checked.
4. Documentation distinguishes SmartScreen warnings from silent process exit.

## Filing status

**Unconfirmed support incident — not ready for a definitive bug issue until reproduction details or logs are available.**