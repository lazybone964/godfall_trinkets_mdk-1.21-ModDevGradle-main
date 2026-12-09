# Godfall Trinkets 1.21.1-1.0.1

## Curse Scaling Rework

Curses are no longer a fixed penalty that lasts forever. They now fade as your Broken Core climbs in tiers.

- Curse strength starts at **100% at Tier 1** and decreases linearly to **0% at Tier 8** (configurable via `curse_zero_tier`).
- Past the reversal tier the curses flip into blessings, as before.
- Attack damage penalty is now `-30% x curse strength` instead of a flat -30%.
- **Feeble Body** changed from a flat -4 max HP to **-20% max health x curse strength** (`curse_health_percent`). The per-tier bonus (+0.5 HP per tier) sits on a separate modifier, so a reversed core still grants a clean +4.
- Deep Wound (+20% damage taken), Scarred (+30% max health per hit), Hunger drain (0.2 exhaustion per second) and the debuff duration extension all scale with the same factor.
- You can sleep again once curse strength reaches zero, instead of only after the reversal tier.

## Growth Grace Period

- New config `curse_grace_seconds` (default **3600**): Life Withering stays dormant for the first hour after the core is equipped, giving new players room to grow.
- The timer is stored on the core itself, so taking it off and putting it back on does not restart or reset it.
- The tooltip now shows the current curse strength and the remaining grace time.

## Fixes

- Curse damage from Life Withering is no longer absorbed by the shield, dodge or the damage cap. It used to drain your shield every second.
- Ascension now requires **13 distinct shard types**. Stacked copies or duplicates no longer count.
- Thunder Shard: the storm bonus now applies to damage **you deal** (+40% while thundering) instead of damage you take. Lightning immunity is unchanged.
- The Regeneration buff from the core can no longer be refreshed by unequipping and re-equipping it.

## Also In This Build

- The God Shard slot and the Charm slot are now unlocked by the Broken Core: 0 and 2 slots bare, 13 and 5 while wearing it. Removing the core returns the trinkets to your inventory and shrinks the slots back.
- All 57 smithing and crafting recipes are in place, including the 34 that previously sat in the `minecraft` namespace, so the Godfall Smithing Template works in the smithing table again.
- 58 advancement titles and descriptions are localized in both English and Chinese.

## Upgrading

- Existing cores keep their tier and EXP.
- Feeble Body is percentage-based now, so your max health will read differently at low tiers compared to older builds.
- New config keys are added automatically on first launch; your other settings are left untouched.

## Requirements

- Minecraft 1.21.1
- NeoForge 21.1.209 or newer
- Curios API 9.5.1 or newer