# Download links for Fedora-SoC

Download only the latest ISO (at the top).

> Note for Macs -- Known problems below, these problems are normal, report the problems using the survey listed below.
> 1. Wifi Problems -- Use a usbc to ethernet/Wifi 
> 1. Display TTY problems, some lines are not displayed -- use the command `clear`

Fill in this survey after the first successful boot into Fedora-SoC (also for mac problems): [Fedora-SoC Survey](https://forms.gle/xXRbJQQwsjbz5Dxz6)

## Version - e6925b8

Changelog:
- Fixed booting hanging due to insufficient RAM

Links:
* [PC Machines](https://drive.google.com/file/d/1OKMqi8TphJdNTEctVdD58fFNF17Wyi78/view?usp=sharing)
* [Mac Machines](https://drive.google.com/file/d/1ghRmabXAYPvmnOoz3bol4SDVxAG3G-db/view?usp=sharing)

## Version - c0d4530

Changelog:
- Fixed booting issue with Microsoft Surface Laptops
- Fixed issue with end-pe asking for password
- Added F5 hotkey for the browser to refresh page
- Mac resolution workaround, to fix issues with screen resolution going off-screen

## Version - d3ed0f7

Changelog:
- Patched mac problems with Broadcom Wifi
- Updated Switching to Javadocs mechanism - changed key bindings
- Fixed browser problems
- Removed `screen` command, use `tmux` instead. `screen` will be removed
- Fixed issue with `switch-to-javadocs` where it cannot be executed in a `tmux` terminal
- Use Fedora Media Writer for Windows instead of rufus

## Version - 8fe7705

Changelog:
- Added Broadcom drivers (fixed for some Windows and Mac laptop's wifi problems)

## Version - 6e74d1e

Changelog:
- Included `see-javadocs` with full-screen browser
- Implemented Alt+a to switch between javadocs and terminal

## Version - 0898861

Changelog:
- Included `help-pe` command
- Included experimental `see-javadocs` command to see javadocs another terminal (For Windows only)
- Bugfixes with pe sync and core code.

## Version - 8909d65

- Initial Release