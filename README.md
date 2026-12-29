# Lid sleep for Omarchy

Stop your laptop draining its battery with the lid closed, the way Windows 11 does it,
and have the keyboard backlight come back on by itself when you open it.

![The Lid sleep widget open on the Omarchy bar](preview.png)

Many newer laptops (Framework 13 AMD, recent Intel/AMD ultrabooks) only support
**s2idle** "modern standby", a light sleep that keeps using about 1% of battery per hour.
Windows gets around this by hibernating after a while. Linux can too, but it
isn't turned on by default. This plugin turns it on and adds a bar widget to control it.

| Lid closed for... | What happens | Battery use (Framework 13 AMD) |
|---|---|---|
| Less than the delay | Light sleep, instant wake | ~1%/hour |
| Longer, on battery | Hibernates to disk | ~0%/hour |
| Any time, on AC | Stays in light sleep | — |
| External monitor connected | Nothing (clamshell mode) | — |

## Keyboard backlight

Linux often forgets the keyboard backlight. Omarchy turns it off before
hibernating so the laptop can power down cleanly, but nothing turns it back on,
so after a hibernate or a restart you come back to dark keys and have to press
the backlight key every time.

Pick a level under **Keyboard backlight after restart or wake** and the plugin looks after it:

| When | Keyboard backlight |
|---|---|
| Power on, restart, wake from sleep or hibernate | On, at the level you picked |
| Disk password screen | On, so you can see the keys to type it |
| Asleep or hibernating | Off |
| Lid closed, even while docked to a monitor | Off |
| Lid opened again | Back on |

Leave it on **Manual** (the default) and the plugin doesn't touch the backlight.
The backlight keys still work; your picked level returns at the next wake,
lid open, or boot. On a laptop without a keyboard backlight the option is greyed out.

It controls the laptop's built-in keyboard. External keyboards normally run
their own lighting and aren't touched; the rare exception is one that Linux
itself exposes as a keyboard backlight (a few Logitech and ASUS models), which
follows the same level while it is plugged in.

## Install

Set up hibernation first, if you haven't already (needs a reboot):

```sh
omarchy hibernation setup
```

Then add the plugin and put it on the bar:

```sh
omarchy plugin add https://github.com/Daferia/omarchy-lid-sleep.git
omarchy plugin enable daferia.lid-sleep --before omarchy.power
```

Click the moon icon and pick **Smart**. You'll be asked for your password, because
the plugin changes system settings.

Optional: to also get the `lid-sleep` terminal command:

```sh
~/.config/omarchy/plugins/daferia.lid-sleep/bin/lid-sleep install
```

## The widget

- **When the lid closes:** Smart (sleep, then hibernate), Sleep, Hibernate, Lock, or Nothing
- **Hibernate after:** 15m / 30m / 1h / 2h / 3h (Smart mode only)
- **Keyboard backlight after restart or wake:** Manual, or 25 / 50 / 75 / 100% (see [Keyboard backlight](#keyboard-backlight))
- **Check for updates:** on by default; see [Updates](#updates)
- **Battery used while asleep:** average drain per sleep type, plus your recent sleeps

## Updates

Omarchy doesn't tell you when a plugin has a new version, so the widget checks
for you: once a day it reads the version number from this repository on GitHub,
and shows a line at the top of the panel when a newer one is out. Nothing is
downloaded or installed. To update, run:

```sh
omarchy plugin update daferia.lid-sleep
omarchy restart shell
```

Don't want the check? Turn off **Check for updates** at the bottom of the panel,
or run `lid-sleep updates off`. With it off the plugin never uses the network.

## Command line

```
lid-sleep status               current settings and recent sleeps
lid-sleep set windows [DELAY]  sleep, then hibernate after DELAY (default 60min)
lid-sleep set suspend|hibernate|lock|ignore
lid-sleep delay 30min          change the hibernate delay
lid-sleep backlight 50         keyboard backlight at 50% while awake, off while asleep or lid closed
lid-sleep backlight manual     stop managing the keyboard backlight
lid-sleep updates on|off       turn the daily update check on or off
lid-sleep history              battery used during each recent sleep
lid-sleep restore              re-apply saved settings after an Omarchy update
lid-sleep test-hibernate       hibernate now to check that it works
lid-sleep remove               undo everything
```

## What it changes

All changes are systemd drop-in files, so `lid-sleep remove` undoes them completely:

- `/etc/systemd/logind.conf.d/60-lid-sleep.conf`: what the lid switch does (the `60-` sort order beats Omarchy's own `10/20/30-lid-*.conf` drop-ins)
- `/etc/systemd/sleep.conf.d/60-lid-sleep.conf`: hibernate delay, and no hibernating on AC
- `/usr/lib/systemd/system-sleep/lid-sleep-log`: logs battery % before and after each sleep to `/var/lib/lid-sleep/history`
- `/usr/lib/systemd/system-sleep/lid-sleep-kbd-backlight` and `/etc/systemd/system/lid-sleep-kbd-backlight.service`: only if you pick a keyboard backlight level
- `/etc/initcpio/{install,hooks}/lid-sleep-kbd-backlight` and `/etc/mkinitcpio.conf.d/zz-lid-sleep-kbd-backlight.conf`: also only with a backlight level. They light the keys on the disk password screen, so the boot image is rebuilt each time you change the level (about 20 seconds)

Requires systemd 254 or newer.

## After Omarchy updates

Omarchy updates can rewrite `/etc/systemd/logind.conf.d/` and add their own lid
drop-ins. To keep your choices intact, the plugin:

- writes its drop-ins at `60-lid-sleep.conf`, ahead of Omarchy's `30-*` drop-ins
- snapshots the managed settings into `/var/lib/lid-sleep/settings/` whenever
  they change
- installs `~/.config/omarchy/hooks/post-update.d/lid-sleep-restore.hook`,
  which runs `lid-sleep restore` at the end of `omarchy update`

`restore` compares your saved mode, hibernate delay and keyboard backlight level
against the effective configuration and only re-applies what drifted — your
actual settings are preserved, never reset to a default. You can also run
`lid-sleep restore` by hand at any time.

## Uninstall

```sh
lid-sleep remove        # or: ~/.config/omarchy/plugins/daferia.lid-sleep/bin/lid-sleep remove
omarchy plugin remove daferia.lid-sleep
```
