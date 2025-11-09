# GriefPrevention Integration

This page explains how RareSpawns respects GriefPrevention claims when players use PowerItems. No code changes are required — this describes runtime behavior and what server operators and players should expect.

## Summary
- RareSpawns detects GriefPrevention automatically (it is listed as a soft-dependency).
- When GriefPrevention is present, RareSpawns will check claim ownership/trust before allowing PowerItem actions.
- This check only applies to PowerItems.

## What the plugin checks
- Before performing any PowerItem action, RareSpawns calls into its GriefPrevention helper code.
- If the player is inside a GriefPrevention claim, RareSpawns requires the player to have the "Build" trust for that claim.
  - If the player does not have Build trust, the PowerItem action is blocked and nothing happens.
- If GriefPrevention is not installed, RareSpawns skips these checks and PowerItems behave normally.<br>But still runs [[WorldGuard|worldguard]] checks if present.

## Practical effects (for server operators and players)
- Players cannot use a Breaker power-item to break blocks inside a claim unless they have Build trust in that claim.
- Players cannot use a Redstone power-item to toggle redstone/lights inside a claim without Build trust.
- Players cannot use a Trowel power-item to place blocks inside a claim without Build trust.
- Normal claim protections from GriefPrevention remain enforced — RareSpawns does not override GriefPrevention.

## How to allow PowerItems inside a claim
- Grant Build trust to the player for the claim (use your GriefPrevention commands, e.g. the claim trust commands) so the player can use RareSpawns power-items within that claim.
- Alternatively, adjust your claim boundaries or remove the claim to allow the actions (not recommended for shared areas).
- If you want to test behavior, temporarily create a claim and grant Build trust to a test account, then try the PowerItem action.

## Troubleshooting
- Symptom: PowerItem appears to do nothing inside a claimed area.
  - Check that GriefPrevention is installed and loaded (/plugins or server console).
  - Confirm the player either owns the claim or has Build trust in that claim.
  - Check server console for RareSpawns/GriefPrevention startup messages (RareSpawns will detect GriefPrevention automatically).
- Symptom: PowerItems work in some areas but not others.
  - Likely claim boundaries — verify which claim covers the location and the player's trust level there.

## Notes & best practices
- RareSpawns is non-invasive — it defers to GriefPrevention for claim protections rather than attempting to bypass them.
- Test power-item behavior on a staging server before enabling complicated interactions on live servers.
