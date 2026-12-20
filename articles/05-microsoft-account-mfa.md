# Setting up MFA on a Microsoft account

**Tested on my Windows 11 laptop:** No. Written from Microsoft documentation, 2026-12-20. I did not change the security settings on my own account for this article, and I did not take screenshots, because account pages show personal details.

- **Scope:** personal Microsoft accounts (Outlook.com, Hotmail, Xbox, OneDrive, Windows sign-in). Work or school accounts are managed by an organization's IT admin and use a different process.
- **Menu names vary.** Microsoft's own pages describe the security settings under different names, such as "Manage how I sign in," "Advanced security options," and "Additional security." If your screen differs, look for the two-step verification option under the account's security settings.
- **Sources:** Microsoft Support, "How to use two-step verification with your Microsoft account"; "How to help keep your Microsoft account secure"; "Microsoft account security info & verification codes"; Microsoft Learn Q&A answers about adding Microsoft Authenticator and backing it up.

## Symptoms (when you need this)
- The account is protected by a password only
- A sign-in alert for a device or place you do not recognize
- You want to protect email, files, or purchases tied to the account
- A workplace, school, or service asks for a stronger sign-in

## Likely causes (why accounts get taken over)
- A reused or weak password
- Phishing: a fake page or message that collects your password
- A password exposed in another service's data breach

## Steps
1. **Prepare your recovery options first.** Have a recovery email address you can access and a phone with the Microsoft Authenticator app installed. Microsoft recommends three pieces of security info on the account. With two-step verification on, losing both your second factors can mean waiting up to 30 days to regain access, or losing the account.
2. **Sign in at account.microsoft.com/security** with your Microsoft account.
3. **Open the sign-in options.** Select "Manage how I sign in" (some pages call this "Advanced security options").
4. **Add the Authenticator app.** Select "Add a new way to sign in or verify," then "Use an app." On your phone, open Microsoft Authenticator, tap +, choose Personal account, and scan the QR code shown on the screen. Approve the test sign-in or enter the code.
5. **Add a backup method.** Add a recovery email address. You can have up to 10 methods. A phone number may not be offered for every account.
6. **Turn on two-step verification.** Under "Additional security," find "Two-step verification" and select Turn on. Follow the prompts.
7. **Turn on Authenticator backup.** In the Authenticator app, open Settings and turn on cloud backup (on iPhone this uses iCloud). It needs a personal Microsoft account as the recovery account. This makes moving to a new phone much easier.
8. **Test it.** Open a private or incognito browser window and sign in. You should be asked for the second step.
9. **If an old app says "incorrect password" after you turn this on,** it may need an app password. Microsoft says app passwords appear only when two-step verification is on.

**Never share a verification code, a recovery code, or your password with anyone, including someone claiming to be support.**

## How to confirm it's fixed
- Signing in on a new browser or device asks for a second step
- The security info page lists at least three methods
- The Authenticator app shows your account with a code that changes
- Cloud backup shows as on in the Authenticator settings

## When to escalate
- **The user is locked out** (lost phone, no other method): send them to Microsoft's account recovery process. Microsoft's own support agents cannot send reset links or change account details, and recovery can take time. A help desk cannot reset a personal Microsoft account.
- **Authenticator codes are missing after a phone change:** use Begin recovery in the app with the recovery account. If that is not possible, it needs the account recovery process.
- **A work or school account:** send to the organization's IT admin.
- **Sign-in alerts for activity the user did not do:** treat it as a possible compromise. Change the password and raise a security ticket.

**Put in the ticket:** the account type (personal or work), which sign-in method was lost, the exact error message, and what the user already tried. Do not put passwords, codes, or recovery codes in a ticket.