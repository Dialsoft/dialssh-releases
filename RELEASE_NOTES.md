# DIALSSH release notes

> Encrypted connections for The Major BBS v10: SSH terminals and SFTP file transfers
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALSSH\DIALSSH.RLN.

## v0.9.3 (2026-12-28) Nobody is logged off for being idle

> Logging idle callers off is now the sysop's choice, and starts off

- **Idle callers over SSH stay on.** The new setting "Log off when idle" (IDLOFF, page 1
  of the settings) is NO as delivered: whoever signed in over SSH stays, whatever the
  BBS's own idle logoff says. YES makes the BBS's idle logoff count for them too, as
  in 0.9.2.
- **File transfers have no idle limit** as delivered. "Idle minutes" (SFIDLE, page 2)
  was 15 and is now 0 = never.
- **Upgrades get this too.** An SFIDLE of 15, the old default, becomes 0 at the first
  start. Any other number you chose stays. If you do want 15 minutes, set it again.

Callers over Telnet follow the BBS's own setting: IDLZAP in WGSMAJOR.MSG, in seconds,
1200 as delivered. 0 turns it off for everybody.

A line that is really dead (no answer to three keep-alives) is still freed, and signing
in still has a time limit (90 seconds).

Shut the BBS down and run the new Setup over the old version.

**Not yet run on a real Windows PC**, only on a real MBBS v10 (R34) under Wine.

## v0.9.2 (2026-12-28) Idle callers are logged off again

> The BBS's inactivity logoff now works for callers over SSH

- **Idle logoff works over SSH.** The BBS logs callers off who type nothing for a time
  (IDLZAP in WGSMAJOR.MSG, 20 minutes as delivered). In 0.9.1 this never happened
  over SSH: the caller's program answers the keep-alive by itself, and the BBS took
  that answer for typing. Now only typing counts.
- **Keep-alives go out as often as KEEPALV says.** In 0.9.1 only every second one was
  sent, so a dead line was noticed later than set.

No settings have changed. Shut the BBS down and run the new Setup over the old version.

**Not yet run on a real Windows PC**, only on a real MBBS v10 (R34) under Wine.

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
