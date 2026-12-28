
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

