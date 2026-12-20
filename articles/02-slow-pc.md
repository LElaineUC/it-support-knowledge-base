# Slow PC

**Tested on my Windows 11 laptop:** Partly, 2026-12-20.

- **Tested by me:** I took readings on my own laptop: Task Manager (Processes and Performance, Memory), the Startup apps list, Settings > System > Storage, and Settings > Windows Update (I ran Check for updates; a Defender definition update completed). I also checked how long the laptop had been running: 0 days, 23 hours.
- **Not tested:** disabling startup apps, running Storage cleanup or deleting temporary files, installing the pending Windows update, restarting as a fix, a Windows Security scan, Resource Monitor or RAMMap, and adding RAM. These steps are marked "(not tested)" below.
- **Limit:** I took readings during a normal working session and applied no fixes, so I cannot show a before-and-after. Where I describe what a reading means, that comes from standard Windows behavior and Microsoft documentation.

## Symptoms
- Windows takes a long time to start, or to reach a usable desktop
- Apps open slowly, freeze, or "Not responding" appears
- Typing or mouse movement lags
- Fans run loudly, or the laptop gets hot

## Likely causes
- Too little free memory (RAM) for the apps and browser tabs that are open
- Too many apps starting with Windows
- A single process using a lot of CPU or disk
- Very low free disk space
- Windows or driver updates waiting to be installed, or running in the background
- Malware or unwanted software
- Aging hardware, such as a hard disk drive instead of an SSD, or overheating

## Steps
1. **Find out when it is slow.** All the time, only after startup, or only in one app? Did anything change recently, such as a new program or an update? This decides which step below matters most.
2. **Restart the PC (not tested as a fix).** Use **Restart**, not Shut down. With Fast Startup turned on, Shut down can keep part of the previous session. My laptop had been running for 0 days 23 hours, so uptime was not my problem. (Check uptime with: `(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime`)
3. **Look at Task Manager.** Press Ctrl+Shift+Esc. On the **Processes** tab, click the CPU, Memory and Disk headers in turn, so the biggest users come to the top. On **Performance**, click **Memory** and read "In use" and "Available." Close apps you do not need. Do not end security software or processes you do not recognize.
4. **Review startup apps (not tested).** In Task Manager, open **Startup apps**. Disable only things you recognize and do not need at sign-in. Do not disable security software, audio or touchpad helpers, or graphics helpers. If "Startup impact" says "Not measured," use the app name and your own judgment.
5. **Check free disk space.** Settings > System > Storage. As a rule of thumb, a drive with very little free space (under about 10%) can slow Windows down. To free space (not tested), open **Temporary files**. Do not tick Downloads or Recycle Bin unless you have checked what is in them.
6. **Check Windows Update.** Settings > Windows Update > Check for updates. Install what is waiting and restart when convenient (not tested).
7. **Scan for malware (not tested).** Windows Security > Virus & threat protection > Quick scan.
8. **If memory is still the limit.** Use fewer browser tabs and apps at once. If the laptop supports adding RAM, that may help (check the manufacturer's specifications first; not tested).

### What I saw on my laptop (example readings)

| Check | My reading | What it suggested |
|-------|-----------|-------------------|
| CPU | About 4-5% | Not the bottleneck |
| Disk activity | 1-5%, on an NVMe SSD | Not the bottleneck |
| Memory | 6.3 of 7.2 GB in use (88%), 958 MB available | Close to the limit |
| Free disk space | 350 GB free of 454 GB | Plenty |
| Startup apps | 15 enabled, 4 disabled; most "Not measured" | Worth reviewing |
| Windows Update | "You're up to date," but a 2026-12 update was offered | Not installed during testing |

The biggest memory users I could see were Chrome, a background Splunk service, and Microsoft Defender. Together they accounted for well under the 6.3 GB in use, and Task Manager did not show where the rest was going. I did not investigate further, so I cannot say what is using the remaining memory.

## Screenshots
![Task Manager processes](../screenshots/02-slow-pc/task-manager-processes.png)
![Task Manager memory](../screenshots/02-slow-pc/task-manager-memory.png)
![Startup apps](../screenshots/02-slow-pc/startup-apps.png)
![Storage](../screenshots/02-slow-pc/storage.png)
![Windows Update](../screenshots/02-slow-pc/windows-update.png)

## How to confirm it's fixed
- The same task that was slow before now runs at normal speed
- In Task Manager, memory, CPU and disk are lower while doing that task
- Windows reaches a usable desktop faster after a restart
- Settings shows comfortable free space and Windows Update says you're up to date

## When to escalate
- It is still slow after steps 1-7: open a ticket with the readings from the table above.
- Disk stays at 100% on a hard disk drive, or there are clicking noises or disk-health warnings: possible hardware failure.
- Memory stays high and nothing in Task Manager explains it: needs deeper investigation (Resource Monitor, RAMMap) or a RAM upgrade request.
- Suspected malware, or security software was disabled: escalate to the security team.
- The laptop is hot and loud: possible cooling or hardware fault.

**Put in the ticket:** when it started, what changed, uptime, Task Manager readings (CPU, memory, disk), free disk space, and Windows Update status.