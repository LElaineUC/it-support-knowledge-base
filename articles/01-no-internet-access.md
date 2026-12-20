# No internet access

**Tested on my Windows 11 laptop:** Partly, 2026-12-20.

- **Tested by me:** `ipconfig`, `ping` to the loopback address, my router, 8.8.8.8 and google.com, `nslookup`, and `ipconfig /flushdns` (it needs an Administrator window; in a normal window I got "The requested operation requires elevation").
- **Not tested:** `ipconfig /release` and `/renew`, and the Windows network troubleshooter. These are marked "(not tested)" below.
- **Limit:** I ran everything on a working connection to capture normal output. I did not reproduce a real outage, so the "what a failure means" table comes from standard networking behavior and Microsoft documentation, not from my own failure.

## Symptoms
- Browser shows "No internet" or "This site can't be reached"
- Wi-Fi icon shows a globe or "No Internet"
- Apps cannot connect; sometimes websites fail but apps work, or the reverse

## Likely causes
- Wi-Fi off, airplane mode on, or network adapter disabled
- Router, modem, or ISP outage
- The laptop did not get an IP address from the router (DHCP problem)
- DNS failure: the connection works but names cannot be resolved
- Stale DNS cache
- VPN or security software interfering

## Steps
1. **Check the basics.** Wi-Fi on, airplane mode off. Does another device on the same network have internet? If not, the problem is the router or ISP, not this laptop.
2. **Read your IP configuration.** Open PowerShell and run `ipconfig`. Find the adapter that has an IPv4 Address and a Default Gateway. Adapters that say "Media disconnected" are normal and can be ignored. An IPv4 address starting with 169.254 means the laptop did not get an address from the router.
3. **Test the laptop itself.** `ping 127.0.0.1`
4. **Test the router.** `ping <your default gateway>`
5. **Test the internet by IP.** `ping 8.8.8.8`
6. **Test name resolution.** `ping google.com`, then `nslookup google.com`
7. **Flush the DNS cache.** Open PowerShell as Administrator (right-click Start, Terminal (Admin)) and run `ipconfig /flushdns`. You should see "Successfully flushed the DNS Resolver Cache."
8. **Renew the address (not tested).** If you got a 169.254 address, run `ipconfig /release` then `ipconfig /renew` in an Admin window. This briefly drops the connection.
9. **Run the Windows network troubleshooter (not tested).** Settings > System > Troubleshoot > Other troubleshooters > Network and Internet.

### How to read the ping results

| Result | What it means |
|--------|---------------|
| 127.0.0.1 fails | Problem with the network stack on this laptop |
| Gateway fails | Problem between the laptop and the router (Wi-Fi signal, cable, router) |
| Gateway works, 8.8.8.8 fails | Router or ISP problem |
| 8.8.8.8 works, google.com fails | DNS problem; try step 7 |
| All work | Connection is fine; the problem is the specific site or app |

On my laptop `nslookup` showed `Server: UnKnown` even though the lookup worked. That only means the DNS server has no reverse-lookup name. It does not mean DNS is broken.

## Screenshots (addresses redacted)
![ipconfig output](../screenshots/01-no-internet/ipconfig.png)
![ping tests](../screenshots/01-no-internet/ping-tests.png)
![nslookup](../screenshots/01-no-internet/nslookup.png)
![flush DNS and gateway ping](../screenshots/01-no-internet/flushdns-and-gateway-ping.png)

## How to confirm it's fixed
- `ping 8.8.8.8` and `ping google.com` both show 0% loss
- `nslookup google.com` returns an answer
- A web page loads in the browser

## When to escalate
- Other devices also have no internet, or the gateway ping fails on every device: router or ISP issue. Contact the ISP or network team.
- Only this laptop fails and `ping 127.0.0.1` fails, or the Wi-Fi adapter is missing from `ipconfig`: driver or hardware ticket.
- Still a 169.254 address after release and renew: DHCP problem, send to the network administrator.
- 8.8.8.8 works but names fail on all devices: DNS problem on the network side.

**Put in the ticket:** when it started, which devices are affected, which ping steps passed or failed, and the `ipconfig` output with addresses redacted.