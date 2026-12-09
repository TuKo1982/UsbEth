# Changelog

## 1.3.3 - 2026-12-09

- The app window could stay on screen after the TV was switched on. At boot the system USB
  dialog (confirmed by the auto-OK service) opens the app before the boot broadcast has started
  the bridge service, and the app only went back to the background when that service was already
  running. It now always goes back to the background when the system opens it for an adapter,
  unless the VPN consent still has to be given.

## 1.3.2 - 2026-11-28

- Adapter selection after a standby: the USB adapter re-enumerates while the TV sleeps, and the
  permission dialog opened then is answered at wake-up. The selection age counted the sleep, so
  the wake-up logged "adapter selection stuck for 1381 s, starting over" and threw away a selection
  that was about to complete (its permission answer was then ignored). The age and the 60 s
  watchdog now count awake time only (the clock of the watchdog's own delay), and the log shows the
  sleep time apart: "(TV asleep 1381 s meanwhile)".

## 1.3.1 - 2026-11-28

- BaseNet kept a CPU core busy all the time (about 97 % of one of the TV's four cores): the
  virtual card's descriptor is non-blocking and libcore's `read()` returns 0 on EAGAIN, so the
  receive loop spun on an idle card. It now waits in `poll()`.
- BaseNet exits once its APK is gone after an update too (not only after an uninstall), so the
  updated app starts the new helper instead of the old one running until the next reboot.

## 1.3.0 - 2026-11-19

- Play Store updates stayed "Pending" when the adapter was the only connection: Android treats a
  VPN with no network under it as metered and congested, whatever the VPN declares
  (`setMetered(false)` is ignored then), so downloads and other background jobs waiting for an
  unmetered network never ran.
- New `BaseNet` helper: a virtual Ethernet card (TAP test interface adopted by the Ethernet
  service) that Android flags unmetered and not congested; the VPN declares it as its underlying
  network. It carries no traffic, it only answers its own DHCP and ARP.
- The helper needs the adb shell user's permissions: UsbEth starts it through the TV's own adb
  daemon (network debugging) with its own key, 5 s after the bridge is up and again if it stops
  (3 attempts per bridge start). The first time, allow `UsbEth@tv` ("Always allow").
- The log is also written to `Android/data/ch.tuko.usbeth/files/usbeth.log`, readable over adb.

## 1.2.3 - 2026-11-03

- Auto-OK: the "open USB Ethernet?" dialog could stay on screen after a wake-up until someone
  pressed a button, although the bridge was already up. It sits under the "allow" dialog and comes
  back within 2 s of the OK press, while the service was ignoring events, and no further event
  arrived. Each SystemUI event now starts a 15 s watch that re-checks the active window, which also
  retries a click that had no effect.
- OK in the "open" dialog grants access too, so the "allow" dialog never shows: bridge up 8 s after
  the wake-up, with the dialog on screen for about 1 s.

## 1.2.2 - 2026-10-30

- Receive queue between the USB thread and the TUN writer: 1024 frames instead of 256 (like
  Linux's netdev backlog). Bursts from a gigabit LAN overflowed it: measured on 1 GB downloads,
  about 200-400 frames dropped per GB with 256 (0.03-0.06%), 13-430 with 1024; same throughput
  (about 260-300 Mbit/s, CPU-bound).
- Drops are reported per episode, once 10 s pass without any: count, frames received meanwhile,
  duration and rate (the old "N frames dropped" line every 1000 drops said nothing of the rate).

## 1.2.1 - 2026-10-30

- As soon as an update is downloaded and verified, a dialog offers to install it now (with the
  release notes) or later (then installed when the screen is off), plus a notification in case
  the dialog cannot open from the background. The dialog shows alone over the current app.

## 1.2.0 - 2026-10-30

- Updates from the GitHub releases: checked 2 min after the bridge is up, then every 12 h; the
  APK is kept only if its SHA-256 matches SHA256SUMS and it is signed with the installed app's
  certificate; installed when the screen turns off (no dialog on Android 12+), the bridge is
  restarted after the update. `Check for updates` / `Install update` button on the app screen.
- The service could stay stuck on "adapter selection already in progress": if the USB
  permission answer never came (dialog closed or lost, adapter re-enumerated meanwhile) or the
  adapter vanished during the selection, nothing ended it and every start request was refused.
  A selection step without an answer for 60 s is now abandoned and the service goes back to
  waiting for an adapter (rescan every 3 s); an adapter unplugged during the selection does the
  same at once; a start request takes over a selection idle for 30 s.
- Permission answers and link probes from an older selection are ignored.

## 1.1.1 - 2026-10-28

- Reconnection after standby no longer depends on the USB "attached" broadcast alone: while
  waiting, the service also looks for the adapter every 3 s (the broadcast could be missed when
  the adapter came back during the shutdown, and the bridge then stayed down).
- An adapter handed over by a late system USB dialog is ignored if it has been re-enumerated
  since (it was counted as a second adapter, then selected and failed to open).
- Once the bridge has been up, a failure (USB open, DHCP, gateway, IP change, USB errors) leads
  to a new attempt every 10 s instead of a final stop. A stop requested by the user is final.
- Link test when several adapters are plugged in: 8 s instead of 4 s (an RTL8153 needs ~4 s).
- The shutdown after an unplug no longer blocks the main thread (broadcasts, auto-OK service).
- Fixed a race at wake-up: an adapter coming back while the previous session was still shutting
  down started a new session that the old shutdown then closed (ConcurrentModificationException
  in usbeth-rx, one lost 10 s retry). A new session now waits for the shutdown to finish.
- The "frames dropped" count restarts with each session.

## 1.1.0 - 2026-10-25

- Reconnects by itself after standby: the TV re-enumerates the adapter on wake-up, the service
  now waits for it in the foreground instead of stopping, asks for the USB permission again
  and brings the bridge back (about 15 s).
- Optional `UsbAutoOkService` accessibility service (enabled with adb): confirms the system USB
  dialog for our adapter and dismisses the redundant "open USB Ethernet?" dialog, so no remote
  is needed at boot or wake-up.
- The app no longer comes to the front when the system dialog launches it while the bridge is
  already up or reconnecting.

## 1.0.0 - 2026-10-24

First public release, by Renaud Schweingruber.

- User-space CDC-ECM driver with asynchronous USB transfers (16 requests per direction).
- DHCP client with renewal and NAK handling, ARP client and responder.
- VpnService bridge, IPv4 only, IPv6 captured and dropped.
- Waits for a stable Ethernet link before DHCP.
- Picks the adapter with an Ethernet link when several are plugged in (experimental, untested).
- USB 2.0 fallback detection with toast, notification and on-screen advice.
- Start at boot with a guided USB permission request, retry and fallback notification.
- Tested with Realtek RTL8152 / RTL8153 / RTL8156 and ASIX AX88179B adapters.
