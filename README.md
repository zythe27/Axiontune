# Axiontune

Change and save your mouse, keyboard and controller settings on Windows, with one app that adapts to what you plug in.

## Download

**[Download Axiontune.zip](https://github.com/zythe27/Axiontune/releases/latest/download/Axiontune.zip)**

1. Right-click **Axiontune.zip**, choose **Properties**, tick **Unblock** at the bottom, and click **OK**.
2. Right-click the zip again and choose **Extract All**.
3. Open the folder and double-click **Start Axiontune.cmd**. Axiontune asks if you want to install it: click **Yes**. It then opens from your Start menu and desktop, and you can delete the downloaded files.

**Why step 1?** Windows marks downloaded files, and Smart App Control blocks downloaded files that aren't signed, like **Start Axiontune.cmd**. Axiontune is free and isn't signed. Unblocking the zip tells Windows you trust this download. If you skipped it, delete the extracted folder and start again from step 1.

Axiontune updates itself: it checks for a new version when it starts and about every hour, and shows a bar with a **Restart to update** button when one is ready.

## What it does

- **Mouse:** pointer speed, clicking, scrolling; DPI and polling rate on Logitech, Razer, SteelSeries and Corsair mice; **Find the best settings** for any mouse.
- **Keyboard:** repeat speed; polling rate on Logitech, Razer, Corsair and GravaStar keyboards; key response, travel test and lights on GravaStar keyboards.
- **Controllers:** live test, polling test and vibration for any controller.
  - GameSir (Tarantula CE, G7 Pro 8K, K2 8K): polling rate up to 8K, vibration strength, stick and trigger calibration.
  - PlayStation (DualSense, DualSense Edge, DualShock 4, Battle Beaver versions): light bar, player and mic lights, trigger resistance, stick calibration, and 1K to 8K polling with the hidusbf driver.
- Profiles, auto switch by app, light and dark mode, any app color.

## Faster PlayStation polling (optional)

2K to 8K on a DualSense needs the hidusbf driver by SweetLow (signed by Battle Beaver Customs).
The driver doesn't come with Axiontune: download it from Battle Beaver at https://battlebeavercustoms.com/pages/overclocking.
Then pick the rate on Axiontune's **Controller > Polling test** tab. If the driver isn't set up yet, Axiontune can install the one you downloaded. It asks you first, and so does Windows.

## Privacy

Axiontune has no server of its own, and your settings stay on your PC. You sign in with Discord: only your ID, name and picture are requested, never your password or messages, and no login token is kept.

It contacts the internet to:

- check GitHub for updates
- run internet, ping and DNS speed tests, when you use them
- sign you in with Discord
- send the anonymous count, only while "Count me" is on (it starts on; turn it off on the App page). It sends +1 counts, your gear's model names, your mouse DPI and polling rate (rounded), a short form of your Discord name, and a scrambled code that counts your PC only once. They go to a public counter service (abacus.jasoncameron.dev).

Your Discord name and gear models are shown to other people in the Community tab only if you turn on "Show my setup". Signing out on the App page removes your Discord info from this PC and your name from the list.

Full text: [Privacy Policy](PRIVACY.md) and [Terms of Service](TERMS.md).

## Disclaimer

Axiontune is free, unofficial software provided "as is", without warranty of any kind. Changing system, driver, network, game or device settings can cause problems: use it at your own risk, and use the restore point and Undo options it offers. Axiontune is not affiliated with or endorsed by Microsoft, Logitech, Razer, SteelSeries, Corsair, GameSir, Sony, NVIDIA, AMD, Intel, Battle Beaver Customs, Roblox, Riot Games, Valve or any other company. All product names and trademarks belong to their owners and are used only to say which devices and games work with Axiontune. Axiontune only edits normal settings files and does not touch game memory or files protected by anti-cheat, but a game's rules can change: check a game's terms before changing its files.

## Credits

- PlayStation calibration commands follow the open-source dualshock-tools project (MIT licence).
- hidusbf by SweetLow (public domain), signed by Battle Beaver Customs.