# Printer offline or not found

**Tested on my Windows 11 laptop:** No. Written from Microsoft documentation, 2026-12-20. I do not have a printer, so I could not test any step. The commands marked "(not tested)" are the standard equivalents of the steps Microsoft describes.

- **Scope:** Windows 11 with a USB or Wi-Fi printer. Printers shared from a work print server involve more moving parts and usually need IT.
- **Sources:** Microsoft Support, "Fix printer connection and printing problems in Windows"; "Troubleshooting offline printer problems in Windows"; Microsoft Learn printing troubleshooting guidance.

## Symptoms
- The printer shows as "Offline" in Windows even though it is on
- "Printer not found," or the printer is missing when you try to add it
- Print jobs stay stuck in the queue
- "Printer not responding" errors

## Likely causes
- The printer is off, asleep, in an error state, or has a paper jam
- A loose or faulty USB cable
- A wireless printer that dropped off the Wi-Fi network or joined a different one
- "Use Printer Offline" or "Pause Printing" is turned on in the queue
- A stuck print job, or the Print Spooler service is stopped
- A missing, outdated, or wrong printer driver

## Steps
1. **Check the printer itself.** Is it on, with no error light, paper jam, or empty tray? For USB, check the cable at both ends. For wireless, check the printer's wireless is on. If other devices can print, the problem is probably on this PC, not the printer.
2. **Run the Windows printer troubleshooter.** Open the Get Help app and run the printer troubleshooter. Microsoft says to start here on Windows 11.
3. **Restart the printer, the PC, and the router (not tested).** Restarting can refresh the services that talk to the printer.
4. **Check the offline settings (not tested).** Settings > Bluetooth & devices > Printers & scanners, select the printer, then Open print queue. In the Printer menu, make sure "Use Printer Offline" and "Pause Printing" are not selected.
5. **Wireless printers: check the network (not tested).** The printer and the PC must be on the same Wi-Fi network. Use the printer's own menu to see its Wi-Fi status, and rejoin the network if needed.
6. **Clear stuck jobs and reset the spooler (not tested).** Open PowerShell as Administrator and run:
   `Stop-Service Spooler`
   `Remove-Item C:\Windows\System32\spool\PRINTERS\* -Force`
   `Start-Service Spooler`
   Then check that the service is set to start automatically (Services app > Print Spooler).
7. **Remove and re-add the printer (not tested).** In Printers & scanners, select the printer and choose Remove. Then Add device. If it is not listed, choose Add manually, and let Windows get the driver through Windows Update or use the driver disc.
8. **Update the driver (not tested).** Use Windows Update or the printer maker's website.
9. **Print a test page** to confirm.

## How to confirm it's fixed
- The printer shows as ready, not offline
- The print queue is empty
- A test page prints

## When to escalate
- The printer works from other computers but not this one after removing and re-adding it: driver or Windows issue.
- A shared or network printer from a work print server: send to IT.
- The Print Spooler service keeps stopping or crashing.
- The printer shows an error light, jam, or supply problem it cannot clear: hardware or vendor support.
- The printer is not getting an address on the network: network team.

**Put in the ticket:** the printer make and model, how it connects (USB, Wi-Fi, shared), the exact status or error shown, who else is affected, and which steps were already tried.