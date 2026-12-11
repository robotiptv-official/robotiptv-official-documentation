---
description: >-
  Xtream Codes explained: what the server URL, username and password do, how
  to enter them in TiviMate, IPTV Smarters and IBO Player, and how to fix login errors.
tagTitle: How to Use Xtream Codes Login on IPTV Apps (2027 Guide)
cover: ../.gitbook/assets/xtream-codes-cover.png
coverY: 0
---

# Xtream Codes Login Explained: Setup on TiviMate, Smarters and IBO Player

**Ownership and update disclosure:** Written by the RobotIPTV team; links point to robotiptv.com, which we operate. Steps checked on December 8, 2026.

Xtream Codes is the login format most IPTV apps use today: three short details (a server URL, a username and a password) that load your live channels, movies, series and TV guide in one step. It replaced long M3U links for most people because it is faster to type, loads the EPG on its own and keeps your playlist up to date.

This guide explains what each login field means, how to enter the details in TiviMate, IPTV Smarters Pro, IBO Player and other apps, and how to fix the login errors people meet most often. If you do not have a line yet, the [RobotIPTV free trial](https://robotiptv.com/iptv-free-trial/) sends you login details you can test for 24 hours free, or 72 hours for $5.

> **Need login details?** RobotIPTV plans start from $29.99 for 3 months and every plan includes XC and M3U access. [See RobotIPTV plans →](https://robotiptv.com/iptv-subscription/)

**In this guide**

* What Xtream Codes means today
* How to add Xtream Codes in popular IPTV apps
* How to fix Xtream Codes login errors
* Frequently asked questions

## What Xtream Codes means today

### A short history

The name started as a panel that IPTV providers used to manage their lines. The original company behind the panel was shut down in 2019, but its login format, called the Xtream Codes API (often shortened to XC API), stayed. Today almost every player app has a login screen labelled "Xtream Codes" or "XC API", and providers use compatible panels to serve it. When people use the name now, they mean this login method, not the old company.

### The three login details

Every XC login uses the same three fields:

| Field | What it looks like | What it does |
| --- | --- | --- |
| Server URL (host) | http://example-host.com:8080 | Tells the app which server holds your line |
| Username | A short code, letters and numbers | Identifies your subscription |
| Password | A short code, letters and numbers | Confirms it is your line |

Some apps also ask for a "playlist name". This is only a label for you, so type anything, for example "RobotIPTV".

### Xtream Codes vs M3U link

Both formats load the same channels from the same line. The difference is how the app gets them.

| Point | Xtream Codes | M3U link |
| --- | --- | --- |
| What you enter | URL + username + password | One long link |
| TV guide (EPG) | Loads automatically in most apps | Often needs a separate EPG link |
| Movies and series | Sorted into their own sections | Often mixed into one long list |
| Updates | App refreshes the list itself | Some apps need a manual reload |
| Typing on a TV remote | Short and easy | Long and error-prone |

For most people the XC login is the better choice. Use M3U only if your app has no XC option, such as some older Smart TV players or VLC. Our [M3U playlist guide](https://robotiptv.com/iptv-m3u-playlist/) covers that case.

### Where to find your details

Your provider sends these details by email, WhatsApp or in your customer area after you order or start a trial. RobotIPTV sends them with every plan and with the trial. If your provider only sent an M3U link, you can often read the three details from it: in a link like `http://host:port/get.php?username=ABC&password=XYZ&type=m3u_plus`, the server URL is `http://host:port`, the username is `ABC` and the password is `XYZ`.

## How to add Xtream Codes in popular IPTV apps

The steps are similar in every app. The main thing is to copy the server URL exactly, including `http://` and the port number after the colon.

### TiviMate (Firestick and Android TV)

1. Install TiviMate from the Google Play Store or the Amazon Appstore.
2. Open it and choose **Add playlist**.
3. Select **Xtream Codes**.
4. Enter the server URL, then press **Next**.
5. Enter the username and password, then press **Next**.
6. Check the channel and movie counts, name the playlist and press **Done**.

TiviMate loads the EPG from the same login. Advanced features such as multiple playlists and catch-up need TiviMate Premium, which is sold separately by its developer.

### IPTV Smarters Pro

1. Install IPTV Smarters Pro from your device's app store or the developer's site.
2. Choose **Login with Xtream Codes API**.
3. Type any name, then the username, password and server URL.
4. Press **Add user** and wait for channels, movies and series to load.

If you see "failed to authorize", the details are usually mistyped; our page on [IPTV Smarters failed to authorize](https://robotiptv.com/iptv-smarters-failed-to-authorize/) has the full fix list. Firestick users can follow the [IPTV Smarters Pro for Firestick guide](https://robotiptv.com/iptv-smarters-pro-for-firestick/).

### IBO Player and IBO Player Pro

IBO Player works a little differently: the app shows a **MAC address** and **device key** on screen, and the playlist is added on the IBO Player website.

1. Open IBO Player on your TV and write down the MAC address and device key.
2. On a phone or computer, open the IBO Player website and log in with those two values.
3. Choose **Add playlist**, select the XC option, and enter the server URL, username and password.
4. Restart the app on the TV.

### Other apps

* **XCIPTV:** choose the XC login and fill in the three fields.
* **Smart IPTV and similar Smart TV apps:** many only accept M3U; build the link from your XC details or ask your provider for it.
* **GSE Smart IPTV (Apple devices):** go to **Xtream Codes API** under remote playlists.
* **VLC:** has no XC login; use the M3U link instead, as shown in our [VLC guide](https://robotiptv.com/open-m3u-in-vlc/).

More app options for Amazon devices are in our list of [IPTV apps for Firestick](https://robotiptv.com/iptv-apps-for-firestick/).

### Typing tips on a TV remote

* Type the server URL in the browser on your phone first, then copy it into a notes app so you can read it clearly.
* Watch for letters that look alike: `0` and `O`, `1`, `l` and `I`.
* Usernames and passwords are case-sensitive.
* Do not add a space at the end; some keyboards add one automatically.
* Many apps accept the URL with or without the final `/`, but never remove the port.

## How to fix Xtream Codes login errors

Most login problems come from a typo, an expired line or too many screens. Work through this table from top to bottom.

| Message or symptom | Most likely cause | Fix |
| --- | --- | --- |
| "Invalid username or password" / "Failed to authorize" | Typo or wrong case | Retype all three fields slowly; copy them from the message |
| "Server not reachable" / timeout | Wrong URL or missing port | Check `http://` and the `:port` part |
| Login works but no channels | Wrong URL path or blocked server | Remove anything after the port; try another network |
| "Account expired" | Line ended | Renew, or check the end date in the app's account info |
| "Max connections reached" | Too many devices at once | Close the app on other devices or add a connection |
| Channels load but EPG is empty | Guide not refreshed yet | Update EPG in settings; see our EPG checklist |

### Check the expiry date and connections

Most apps show your line's status, expiry date and allowed connections under **Account info** or **Settings**. If the date has passed, the login stops working everywhere at once. If you share the line between rooms, make sure your plan has enough connections; RobotIPTV's 2-screen plan costs $39.99 for 3 months.

### Network and DNS issues

Some internet providers block or slow certain IPTV servers. If the same details work on your phone's mobile data but not on home Wi-Fi, the problem is the network, not the login. Restart the router, try a different DNS (for example your router's DNS settings or a public DNS), and check your speed. The FCC's [broadband speed guide](https://www.fcc.gov/consumers/guides/broadband-speed-guide) lists 25 Mbps for 4K streaming.

### When to contact support

If the details still fail after a careful retype on a second device, the line itself may need a reset. Send your provider your username (never post your password publicly), the app name and a photo of the error. RobotIPTV support works 24/7 through the [support channels on robotiptv.com](https://robotiptv.com/).

## Keep your login details safe

Your XC login is the key to your paid line. Anyone who has it can use your connections, which can lock you out with "max connections reached".

* Do not share the details in public groups or screenshots.
* Only enter them in apps from official stores or the developer's own site.
* Be careful with apps or "free playlists" that ask for your login; this is a common phishing trick.
* If you think someone is using your line, ask your provider to change the password.

The FTC gives general advice on [protecting your personal information online](https://consumer.ftc.gov/articles/how-protect-your-phone-and-data-it), and the same habits apply to IPTV logins. For RobotIPTV-specific advice, read our [account safety page](https://robotiptv.gitbook.io/robotiptv-official-documentation/guides/account-safety).

## Is Xtream Codes legal?

The XC login format is a technical method, much like an email login, and using a player app with it is legal. Whether a given IPTV service is legal depends on whether it holds the rights to the channels it streams and on the rules where you live. Our overview of [IPTV legality in the USA](https://robotiptv.com/is-iptv-legal-in-usa/) explains this in more detail.

## Frequently asked questions

### What are Xtream Codes on IPTV?

They are a set of three login details (server URL, username and password) that an IPTV app uses to load your channels, movies, series and EPG. The format comes from an old panel of the same name, but today it is simply the standard login used by apps like TiviMate, IPTV Smarters Pro and IBO Player. Your provider sends the details after you order or start a trial.

### Is Xtream Codes better than an M3U link?

For most users, yes. The XC login is shorter to type on a TV remote, loads the TV guide automatically in most apps, and sorts movies and series into their own sections. An M3U link loads the same channels but often needs a separate EPG link. Use M3U only when your app has no XC option, such as VLC.

### Why does my Xtream Codes login say invalid?

In most cases it is a typo: a missing `http://`, a missing port number, or a letter in the wrong case. Retype the details slowly on a second device to rule out the app. If it still fails, check whether the line has expired or whether all your connections are in use, then contact your provider with your username and a photo of the error.

### Can I use the same Xtream Codes on two devices?

You can add the same details to as many devices as you like, but you can only watch on as many screens at once as your plan allows. A 1-connection plan works on one screen at a time. RobotIPTV's 2-screen plan costs $39.99 for 3 months, which suits households with two TVs.

### How do I get Xtream Codes details for free?

The safest way is a provider's free trial. RobotIPTV sends XC login details with a 24-hour free trial, or a 72-hour trial for $5, so you can test channels and apps first. Avoid "free XC" lists posted online; they are often stolen lines that stop working quickly and can expose your device to unsafe apps.

### Do Xtream Codes work on Firestick?

Yes. TiviMate, IPTV Smarters Pro, XCIPTV and IBO Player all run on Firestick and accept this login. Install the app from the Amazon Appstore or with the Downloader app if needed, choose the XC login and enter your server URL, username and password. Our Firestick setup guide walks through every step.

## Conclusion

Xtream Codes is the simplest way to load an IPTV line: three short details, a TV guide that loads on its own, and separate sections for live TV, movies and series. Copy the server URL with its port, check the case of your username and password, and keep the details private.

Ready to test it? Start the [RobotIPTV trial](https://robotiptv.com/iptv-free-trial/), compare plans on the [pricing page](https://robotiptv.com/iptv-subscription/), and follow the [RobotIPTV setup guide](https://robotiptv.gitbook.io/robotiptv-official-documentation/guides/robotiptv-setup-guide-firestick-smart-tv-android-and-apple-tv) for your device. More player tips are in our [players guide](https://robotiptv.gitbook.io/robotiptv-official-documentation/guides/robotiptv-players-tivimate-iptv-smarters-m3u-and-xtream-codes) and the [RobotIPTV documentation hub](https://robotiptv.gitbook.io/robotiptv-official-documentation/guides/robotiptv-official-documentation-hub-setup-pricing-and-support).
