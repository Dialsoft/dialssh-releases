# DIALSSH release notes

> Encrypted connections for The Major BBS v10: SSH terminals and SFTP file transfers
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALSSH\DIALSSH.RLN.

## v0.9.1 (2026-12-26) First test version

> Telnet with a lock on it, and WinSCP for the File Libraries

- **SSH terminals.** Callers connect with PuTTY, DialComm, other SSH terminals or the ssh
  command of Windows, Mac and Linux, and land in the BBS as with Telnet. Modules
  see the caller's real address. Box drawing looks right in UTF-8 terminals too.
- **Ready at the first start.** No certificate and nothing to renew: the BBS makes
  its own keys. No menu page is needed for calls to come in.
- **Passwords, public keys and DIAL2FA codes.** Callers paste their public key on
  the DIALSSH page. With DIAL2FA 1.0.1 or later, the SSH program asks for the code
  and the BBS doesn't ask again. File transfers ask for it as well.
- **New callers** sign in as "new", and "bbs" shows the ordinary logon screen.
- **SFTP** with WinSCP, FileZilla, PuTTY, OpenSSH and others, to and from the File
  Libraries. Each Library's keys, limits, credits and approval rules apply.
- **Zmodem** works over SSH, in both directions.
- **Three settings pages** on the BBS: port, sessions, sign-in, lockout, keep-alive,
  file transfer rights, speed, charges, encryption strength, log and colors.
- **Sysop functions:** who is connected and with which program, a user's keys,
  locked out addresses, the last events.
- **Protection:** an address is locked out after 6 wrong tries, unfinished sign-ins
  are limited, dead connections are ended. The disks of the PC are out of reach
  even for Sysops unless you allow it.
- **Type /SSH** anywhere on the BBS to see whether your connection is encrypted.

Tested on a real MBBS v10 (R34) under Wine: 77 file transfer checks, 580 kinds of
damaged input, 30 callers at once, lockout, time limits, lines dropped on the settings pages, and
a BBS shutdown in the middle of it. **Not yet run on a real Windows PC.**

Limits: file names are 8.3 as in the Libraries, and a broken transfer starts over.
