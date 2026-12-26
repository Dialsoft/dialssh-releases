# DIALSSH downloads

Encrypted connections for your BBS: SSH terminals and SFTP file transfers

**Version 0.9.1 is a test version.** It passed on a real v10 board under Wine and has not been used on a real Windows PC yet. Keep Telnet open while you try it.

A module for The Major BBS / Worldgroup **v10**, by Marc (Dialsoft) and Claude (Anthropic AI).
Every file it installs is prefixed `DIAL`; the installer works only inside your BBS folder (default `C:\BBSV10`) and comes with an uninstaller.

## Download

**[Get the newest version](https://github.com/Dialsoft/dialssh-releases/releases/latest)**. Each release offers:

- **DIALSSH-vX.Y-Setup.exe**: double-click installer
- **DIALSSH-vX.Y.zip**: the same files to copy by hand
- release notes on the release page

Older versions: [all releases](https://github.com/Dialsoft/dialssh-releases/releases).

## Documentation

- [Manual](https://github.com/Dialsoft/dialssh-releases/raw/main/docs/DIALSSH-Manual.pdf) (PDF): installing, connecting with PuTTY, WinSCP and others, every setting, standards
- [Release notes, every version](RELEASE_NOTES.md)
- [Install guide](INSTALL.TXT)
- More: [dialsoft.com](https://dialsoft.com/)


---

This repo holds downloads only (no source). DIALSSH includes libssh (LGPL 2.1) and OpenSSL (Apache 2.0); the licenses and how to build the library are in the package. `dist/<TAG>/` folders become GitHub releases automatically, and `latest.json` (newest version and links) is refreshed after each release for dialsoft.com.
