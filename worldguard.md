# WorldGuard Integration

This short page explains how RareSpawns interacts with WorldGuard for PowerItems.

## Summary
- RareSpawns detects WorldGuard automatically (it is listed as a soft-dependency).
- When WorldGuard is present, RareSpawns asks WorldGuard whether the player is allowed to build at the action location before performing PowerItem actions.
- This check only applies to PowerItems.
- If you only use WorldGuard to protect admin builds like spawn, you will **not** need to change anything.

## What RareSpawns checks
- Before executing any PowerItem action, RareSpawns calls WorldGuard and checks if the player can build in the region, or has administrative bypass permissions.
  - If that check returns false, the PowerItem action is blocked and nothing happens.
  - If WorldGuard is not installed, RareSpawns skips this check and PowerItems work normally.<br>But still runs [[GriefPrevention|griefprevention]] & [[Towny|towny]] checks if present.

## Practical effects (for operators and players)
- In WorldGuard-protected regions where the player does not have build permission, PowerItems will not be allowed to:
  - Break whitelisted blocks (Breaker)
  - Power or toggle redstone/lights (Redstone)
  - Place blocks with the Trowel (Trowel)
- Regions where the player is an owner, a trusted member, or where the build flag allows them will permit PowerItem use as usual.
- RareSpawns does not alter WorldGuard behavior — it respects WorldGuard region flags and permissions.

## How to enable PowerItems inside a protected region
- Give the player build permission in the region:
  - Make them an owner/member of the region, or
  - Configure the region's flags so the player (or their group) has build permission.
- If you manage multiple regions, ensure the target location is inside a region that allows building for the player.

## How to verify integration (quick checks)
1. Ensure WorldGuard is installed:
   - Use /plugins or check the server console to confirm WorldGuard is loaded.
2. Confirm RareSpawns detected WorldGuard:
   - Check the RareSpawns startup log for WorldGuard detection messages.
3. Test in-game:
   - Try using a PowerItem inside and outside a WorldGuard region where the player lacks/has build permission and observe whether the action is allowed or blocked.

## Troubleshooting
- Symptom: PowerItem does nothing in a region where it should work
  - Confirm the player actually has build permission in that region (owner/member/flags).
  - Check overlapping regions: a parent or overlapping region might be denying build.
  - Check server console for RareSpawns / WorldGuard startup messages.
- Symptom: PowerItems work in some areas but not others
  - Likely due to WorldGuard regions and their flags — inspect the region definitions covering the location.
- Symptom: RareSpawns logs do not mention WorldGuard
  - Verify WorldGuard is present and loaded before RareSpawns, then restart the server.

## Best practices
- Document which areas on your server allow PowerItem use (for staff or players).
- Use region membership (owners/members) for per-player access rather than globally opening build in a region.
- Test PowerItem behaviour on a staging server with representative WorldGuard regions before rolling out to live.

## Notes
- RareSpawns is intentionally non-invasive: it defers to WorldGuard and does not attempt to override claim/region protections.
- If you rely on PowerItems in community areas, set up a clear process for granting build access (region membership or flags) to trusted players.
