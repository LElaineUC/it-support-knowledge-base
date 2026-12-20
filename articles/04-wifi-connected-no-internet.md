# Wi-Fi connected but no internet

**Tested on my Windows 11 laptop:** Partly, 2026-12-20.

- **Tested by me:** On a working Wi-Fi connection I checked adapter status, signal strength and band, fetched Microsoft's connectivity test file, and asked Windows how it classified the connection. Results are in the table below.
- **Not tested:** restarting the router, forgetting and rejoining the network, toggling the adapter, signing in to a captive portal, updating the Wi-Fi driver, resetting the network stack, and Network reset. These steps are marked "(not tested)" below.
- **Limit:** My connection was working, so I did not reproduce a real fault. The table that explains failures comes from Microsoft documentation and standard behavior.
- **Related:** The general "no internet" ping checks are in [No internet access](01-no-internet-access.md). This article covers the Wi-Fi side.
- **Source:** Microsoft Learn, "Network Connectivity Status Indicator (NCSI)" documentation.

## Symptoms
- The Wi-Fi icon shows connected, but Windows says "No internet"
- Browser pages will not load, or apps cannot connect
- Other devices on the same Wi-Fi may work, or may not
- It works on one network but not another

## Likely causes
- The router lost its connection to the internet provider (ISP outage, modem problem)
- A captive portal: a public or shared network that needs a login page before it gives internet access
- Weak or noisy Wi-Fi signal (the 2.4 GHz band is more prone to interference)
- DNS or IP configuration problem on the laptop
- A VPN or proxy setting that blocks traffic
- An outdated or faulty Wi-Fi driver

## Steps
1. **Check another device on the same Wi-Fi.** If other devices also have no internet, the problem is the router or the ISP. Go to step 2. If only this laptop is affected, skip to step 4.
2. **Check the router and modem (not tested).** Look at the lights (many routers have a separate internet light). Unplug the power for about 30 seconds, plug it back in, and wait a few minutes. If it still fails, contact the ISP.
3. **Public or shared Wi-Fi: look for a sign-in page.** Open a browser and go to `http://www.msftconnecttest.com/connecttest.txt`. If you see "Microsoft Connect Test," there is no portal in the way. If you see a login or terms page, complete it (not tested).
4. **Check the signal.** Run `netsh wlan show interfaces | Select-String "State|Signal|Radio type|Band|Channel"`. A low or unstable signal points to distance, walls, or interference. Move closer to the router. If the router offers a 5 GHz network, try it (not tested).
5. **Run the connection check.** `curl.exe http://www.msftconnecttest.com/connecttest.txt` (use `curl.exe`, not `curl`). Then run `Get-NetConnectionProfile | Select-Object NetworkCategory, IPv4Connectivity, IPv6Connectivity`. Internet on either line means Windows reached the internet.
6. **Run the ping checks from the other article.** Follow steps 3 to 7 in [No internet access](01-no-internet-access.md): loopback, gateway, 8.8.8.8, domain name, and flush DNS.
7. **Check VPN and proxy (not tested).** Turn off any VPN. In Settings > Network & internet > Proxy, make sure no proxy is set that you do not recognize.
8. **Turn Wi-Fi off and on (not tested).** Use the Wi-Fi tile in Quick Settings, or toggle Airplane mode on and off.
9. **Forget the network and reconnect (not tested).** Settings > Network & internet > Wi-Fi > Manage known networks. Make sure you know the Wi-Fi password first.
10. **Update the Wi-Fi driver (not tested).** Check Device Manager > Network adapters, and use Windows Update or the laptop maker's website.
11. **Last resort: Network reset (not tested).** Settings > Network & internet > Advanced network settings > Network reset. It removes and reinstalls network adapters and resets networking settings, so you will need to reconnect and enter Wi-Fi passwords, and VPN software may need setting up again. Record your Wi-Fi password first.

### What the checks mean

| What you see | What it suggests |
|--------------|------------------|
| Other devices also have no internet | Router or ISP problem |
| The test file shows a login or terms page | Captive portal; sign in |
| The test file works, but the browser still fails | Browser, proxy or VPN settings |
| "Could not resolve host" | DNS problem (see the other article) |
| A timeout, or no response at all | No route out: router or ISP |
| Low or unstable signal | Distance, walls or interference |

These explanations come from Microsoft documentation and standard behavior. I did not see these failures on my laptop.

### What I saw on my laptop

| Check | Reading |
|-------|---------|
| Adapter | Wi-Fi, Status Up, link speed 144.4 Mbps |
| Connection | Connected, signal 79%, 2.4 GHz band, channel 1, 802.11n |
| Test file | Returned "Microsoft Connect Test" |
| Windows classification | Public network; IPv4 Internet, IPv6 Internet |

The link speed is the speed between my laptop and the router. It is not my internet speed.

## Screenshots
![Wi-Fi adapter and signal](../screenshots/04-wifi-connected-no-internet/wifi-adapter-and-signal.png)
![Windows connectivity check](../screenshots/04-wifi-connected-no-internet/windows-connectivity-check.png)

## How to confirm it's fixed
- The test file returns "Microsoft Connect Test"
- `Get-NetConnectionProfile` shows Internet for IPv4 or IPv6
- Web pages load, and the "No internet" label is gone from the Wi-Fi icon

## When to escalate
- Every device on the network has no internet, and restarting the router does not help: ISP outage or modem fault.
- A public or work network never shows a sign-in page, or keeps looping back to it: contact whoever runs that network.
- Only this laptop fails after steps 4 to 10: driver or hardware ticket.
- A VPN, proxy or company policy is involved on a managed laptop: send to IT.
- The signal is weak everywhere you use the laptop: a router placement or access point problem.

**Put in the ticket:** the type of network (home, public, work), which devices are affected, the signal percentage and band, what the test file returned, the `Get-NetConnectionProfile` result, and which ping checks passed or failed. Remove network names and addresses before sharing publicly.