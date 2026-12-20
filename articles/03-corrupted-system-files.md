# Corrupted system files

**Tested on my Windows 11 laptop:** Yes for the main sequence, 2026-12-20. Failure paths not tested.

- **Tested by me:** In an Administrator PowerShell window I ran `DISM /Online /Cleanup-Image /CheckHealth`, `/ScanHealth`, `/RestoreHealth`, then `CheckHealth` again, and finally `sfc /scannow`. Before the repair, both DISM scans reported "The component store is repairable." After `RestoreHealth` completed successfully, `CheckHealth` reported "No component store corruption detected." `sfc /scannow` then reported no integrity violations.
- **Order matters for how to read my results:** I ran `sfc` after the DISM repair, so its clean result reflects the laptop after the repair, not before.
- **Also seen:** In a normal (non-Administrator) window, DISM stops with "Error: 740, Elevated permissions are required."
- **Not tested:** `sfc` finding or repairing corrupt files, DISM failing with an error code, repairing from a separate source (offline), reading the log files, and an in-place repair of Windows. These are described from Microsoft documentation and marked "(not tested)".
- **Source:** Microsoft Support, "Use the System File Checker tool to repair missing or corrupted system files."

## Symptoms
- Windows features not working properly, or system error messages
- Windows freezing or becoming unresponsive
- Error messages that mention a missing or corrupted file
- Windows updates that keep failing

## Likely causes
- An update or installation that was interrupted
- Sudden power loss or a forced shutdown
- Disk problems
- Malware, or unwanted software changing system files

## Steps
1. **Save your work and plug in the laptop.** Both tools can take a while, and the laptop should not sleep or run out of battery partway through.
2. **Open an Administrator terminal.** Right-click Start, choose Terminal (Admin), and click Yes. The tab should say "Administrator: Windows PowerShell." Without admin rights, DISM fails with Error 740.
3. **Quick DISM check.** `DISM /Online /Cleanup-Image /CheckHealth`
   - "No component store corruption detected" means nothing was found.
   - "The component store is repairable" means damage was found and DISM can fix it (my result).
4. **Deeper DISM scan.** `DISM /Online /Cleanup-Image /ScanHealth` (takes longer; do not close the window).
5. **Repair the component store if step 3 or 4 found damage.** `DISM /Online /Cleanup-Image /RestoreHealth`. It needs an internet connection, because it gets clean files from Windows Update, and it can take a long time. Wait for "The restore operation completed successfully."
6. **Re-check.** `DISM /Online /Cleanup-Image /CheckHealth` should now report no corruption.
7. **Run System File Checker.** `sfc /scannow`. Wait until verification reaches 100%. Microsoft's guidance is to run DISM first, then SFC.
8. **Read the sfc result.**
9. **Restart the PC and re-test (not tested).** Check whether the original symptom is gone.

### What the sfc results mean

| Message | What to do |
|---------|-----------|
| Did not find any integrity violations | No missing or corrupted protected files (my result) |
| Found corrupt files and successfully repaired them (not tested) | Restart and re-test |
| Found corrupt files but was unable to fix some of them (not tested) | Run DISM RestoreHealth if you have not, then sfc again; if it persists, escalate |
| Could not perform the requested operation | Usually the window is not elevated; reopen as Administrator |

## What I saw on my laptop

| Check | Result |
|-------|--------|
| DISM CheckHealth (before) | The component store is repairable |
| DISM ScanHealth (before) | The component store is repairable |
| DISM RestoreHealth | Completed successfully |
| DISM CheckHealth (after) | No component store corruption detected |
| sfc /scannow (after the DISM repair) | No integrity violations |

## Screenshots
![DISM before repair](../screenshots/03-corrupted-system-files/dism-before-repair.png)
![DISM RestoreHealth and re-check](../screenshots/03-corrupted-system-files/dism-restorehealth-and-recheck.png)
![sfc scannow result](../screenshots/03-corrupted-system-files/sfc-scannow.png)

## How to confirm it's fixed
- `DISM /Online /Cleanup-Image /CheckHealth` reports no component store corruption
- `sfc /scannow` reports no integrity violations
- After a restart, the original symptom (error message, freeze, failed update) no longer happens

## When to escalate
- `sfc` reports corrupt files it cannot fix, even after DISM RestoreHealth and a second `sfc` run.
- DISM RestoreHealth stops with an error code, or the laptop has no internet access to run it.
- The corruption keeps coming back: possible disk problem or malware.
- Security software is disabled or malware is suspected: escalate to the security team.
- Microsoft's guidance for persistent corruption is to contact support. A repair install of Windows that keeps apps and files is a commonly suggested next step (not tested); do not attempt it without a backup.

**Put in the ticket:** the symptom and when it started, which commands you ran and in what order, the exact messages shown, and a screenshot of the results.