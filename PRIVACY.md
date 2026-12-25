# Axiontune Privacy Policy

Last updated: 2026-12-25

Axiontune has no server of its own. Your settings, profiles and undo information stay on your PC, in the folder %APPDATA%\Axiontune.

There are two versions: the one you download from GitHub, and one for the Microsoft Store (not out yet). Where they differ, it says so below.

## What Axiontune connects to
- **GitHub** (GitHub version only), to check for and download updates. The Microsoft Store updates the Store version.
- **Cloudflare**, when you run an internet, lag or network test: its public speed test and pings to 1.1.1.1. Your router is pinged too.
- **Public DNS services** (Cloudflare, Google, Quad9 and OpenDNS), when you test DNS speed, or regularly if you turn on the option that finds the fastest DNS for you. Axiontune looks up a few well-known website names, never the sites you visit.
- **A public counter service (abacus.jasoncameron.dev)**, for the anonymous count and the Community page. See below.
- **Discord**, only if you sign in. See below.

Like any website, these services can see your IP address when you connect to them. Buttons that open a web page (for example BIOS or driver downloads) open it in your browser. If there is no direct page, that can be a Google search with your motherboard's or PC's model name.

## Count me
In the Store version this is **off** until you turn it on. In the GitHub version it is on until you turn it off, on the App page. While it is on, Axiontune sends:
- +1 to the number of people using it (every 5 minutes while it is open, once a day, and once per PC)
- the model names of your mouse, keyboard, controller and monitor, for example "Logitech PRO X 2"
- your mouse DPI and polling rate, rounded to common steps
- a scrambled code for your PC, so it is counted only once. It is a one-way hash made from Windows' own ID for the PC. The ID itself is never sent.

## Discord sign-in
Optional in the Store version, needed in the GitHub version. Discord gives Axiontune your Discord ID, name and picture. They are kept on your PC. Axiontune can't see your password, messages, servers, friends or email, and it does not keep the sign-in key.

In the GitHub version, signing in while "Count me" is on also saves a short form of your Discord name to the counter service. In the Store version that happens only if you turn on "Show my setup". If your name is very short or already taken, digits from the end of your Discord ID are added to it.

## Show my setup in Community
Off until you turn it on. It is **public**: everyone using Axiontune can see your Discord name and the models of your mouse, keyboard, controller and monitor. Turning it on also turns on "Count me". Turning it off hides you again.

From version 2.0.79 there is a second tick box under it, **"Also share my DPI, polling rate, speed and monitor Hz"**. It is off until you turn it on, and it does nothing unless "Show my setup" is on too. When on, those four numbers (DPI and polling rate as you set them in Axiontune, Windows' mouse speed 1 to 20, and your first monitor's refresh rate) are public on your profile and are updated when they change. Turning either box off sets them back to 0. Turning on "Show my setup" alone shares only what is described above.

**Reporting someone:** the Report button on a profile hides that person on your PC and opens a report page on GitHub in your browser, with their Community name filled in. Nothing is sent until you send it there, and reports on GitHub are public.

## Your choices
- Turn off "Count me" and nothing more is sent to the counter, except to take your name off the list. Opening the Community page still reads from it.
- Signing out deletes your Discord ID, name and picture from your PC and clears your name from the list. Be online when you sign out: up to version 2.0.72, signing out offline can leave your name on the list (open an issue to have it removed). From version 2.0.73, Axiontune tries again until it works. Device names saved for your entry stay in the counter service without your name.
- You can also remove Axiontune in Discord under Settings > Authorized Apps.
- Settings backups are files you save yourself. Up to version 2.0.72 they include your Discord ID and name and the keys for your list entry, so don't share them. From version 2.0.73 they leave these out.
- Before you uninstall, press Undo in Axiontune if you want your earlier Windows settings back. You can delete the folder %APPDATA%\Axiontune afterwards.

## What we don't do
We don't sell your data, show ads, or track you across sites.

## Contact
To ask a question or have a name removed, open an issue at https://github.com/zythe27/Axiontune/issues

This is plain-language text, not legal advice.
