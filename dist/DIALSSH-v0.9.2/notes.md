
> The BBS's inactivity logoff now works for callers over SSH

- **Idle logoff works over SSH.** The BBS logs callers off who type nothing for a time
  (IDLZAP in WGSMAJOR.MSG, 20 minutes as delivered). In 0.9.1 this never happened
  over SSH: the caller's program answers the keep-alive by itself, and the BBS took
  that answer for typing. Now only typing counts.
- **Keep-alives go out as often as KEEPALV says.** In 0.9.1 only every second one was
  sent, so a dead line was noticed later than set.

No settings have changed. Shut the BBS down and run the new Setup over the old version.

**Not yet run on a real Windows PC**, only on a real MBBS v10 (R34) under Wine.

