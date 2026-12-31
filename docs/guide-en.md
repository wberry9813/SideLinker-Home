# Use iPad or iPhone as a Mac display

[中文指南](https://github.com/wberry9813/SideLinker-Home/blob/main/docs/guide.md) · [Download SideLinker for Mac](https://github.com/wberry9813/SideLinker-Home/releases/latest) · [Privacy](https://wberry9813.github.io/SideLinker-Home/privacy.html)

You need an Apple silicon Mac running macOS 15.2 or later and an iPhone or iPad running iOS or iPadOS 18.2 or later. The app drawer and Sidecar app bar require SideLinker 1.3.1 on both devices. If the two downloads show different versions, update the Mac first and keep your existing pairing.

## Choose how to connect

| Mode | Devices | What you need |
| --- | --- | --- |
| Direct | iPhone and iPad | Pro or an active trial. Connect via USB or Wi-Fi. SideLinker streams the Mac desktop to your device. |
| Sidecar | iPad | Pro or an active trial. SideLinker creates a virtual display for Apple Sidecar. |
| Better Sidecar | iPad | Basic features are free. Install BetterDisplay on the Mac and create a virtual display there first. |

Both Sidecar modes require [Apple Sidecar compatibility](https://support.apple.com/en-us/102597). On iPhone, choose Direct.

## Install and pair

1. Download the Mac disk image. If updating, disconnect and quit SideLinker first. Drag the app into Applications, replace the previous copy if prompted, eject the disk image and open the app from Applications.
2. Install [SideLinker from the App Store](https://apps.apple.com/app/id6760007015) on your iPhone or iPad. Open both apps on the same local network. Allow local network access when prompted.
3. Click SideLinker in the Mac menu bar and open the QR code in the top right. Scan it using the Camera app on your device. Open SideLinker and confirm the pairing. Keep this code private and pair only with devices you trust.
4. On the mobile device, check the selected Mac in Settings → Connection. For Direct, enable LAN Control on the Mac and grant screen recording access when prompted. For Sidecar, select the iPad you are holding if asked to link a device.
5. Choose a mode on the home screen and tap the large circle to connect. Pairing alone does not start a session. Tap the circle again to disconnect.

## Use a Mac mini without a dedicated monitor

Keep a monitor connected for initial macOS setup, sign-in, pairing and permission prompts. While you can still see both screens, connect your iPad or iPhone and check that you can see the Mac desktop. Disconnect and reconnect once to make sure you can start the session from the mobile device.

Once that works, unplug the monitor and leave the Mac awake, signed in and running SideLinker. With Direct, open SideLinker on your device, select the paired Mac and tap the circle. If you see an empty desktop, open the app drawer and choose a window. An extended display can be empty even while apps are open elsewhere.

Keep a way to sign in locally after a restart or to approve new permissions. If macOS is waiting for a startup password, you may need to reconnect a monitor and keyboard.

## Put two windows on two devices

In the Mac menu, choose Direct, select the paired devices and connect them together. You can connect up to six devices, depending on the Mac and network. You can disconnect one without interrupting the others. Switching to a Sidecar mode ends all active Direct sessions after confirmation.

Open two documents on your Mac. On iPad, swipe in from the left edge to see favorites. Expand the drawer to search for the app. Tap its icon, then pick a document by title and display number. Repeat on iPhone with the other document. Selecting the same window on both devices can move it away from the first screen.

To create a new window, press and hold a supported app icon and release when prompted. Some apps restrict window creation, resizing or placement. For window movement, allow SideLinker in System Settings → Privacy & Security → Accessibility on the Mac. Hiding an app only hides its entry. To revoke authorization for an app you added manually, remove its authorization on the Mac.

## Switch apps in Sidecar

Enable the Sidecar app bar in SideLinker’s connection settings on your Mac. Choose a keyboard shortcut or sidebar key combination. In macOS Displays settings, show the Sidecar Touch Bar and, if needed, the sidebar. With Sidecar visible on iPad, use the shortcut and tap an icon in the Touch Bar. You can also use Up and Down, Return to confirm, or Escape to close.

## Troubleshooting

**The device is missing.** Open SideLinker on the device, check the network and rescan on the Mac. Removing a device clears remembered Direct settings and diagnostic trust. Try rescanning first.

**An app opens on the Mac instead.** Check Accessibility access for the copy of SideLinker you launched from Applications. Reopen the drawer and select the specific window. Some apps control their own placement.

**The Sidecar bar is missing.** Check that Sidecar is visible on iPad and the Touch Bar is enabled. If Finder is active, wait a moment, press Escape and try the shortcut again.

**The screen is black or a previous session is unconfirmed.** Verify screen recording permission on the Mac for Direct. Check the device in the Mac menu, select the same Mac on your mobile device and tap the circle to resume. If one device fails, retry just that device.

**Does the trial renew?** Eligible users can start a 72-hour trial in Settings → Pro after pairing and setting up cloud sync. There is no automatic charge. Restoring purchases does not restart the trial. Existing lifetime owners can restore their purchase.

**What should I include in a support request?** Include both app and OS versions, connection mode, the time and what appeared on screen. For a trusted, paired device, feedback can include diagnostics from both devices. Review attachments before sending. Remove any you do not want to share and cover QR codes, account details and personal information in screenshots.
