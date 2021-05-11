# Gold Reward System

MV+ Adds a Gold reward system to help the player to achieve better items and more loot by giving players more gold when they slain a Variant. This works via Hooking on DeathRewards.OnKilledServer and directly modifying the goldReward Variable by multiplying the current value.

The Multipliers are Dependant on the Variant's Tier.
    - 1.3 for Common Variants
    - 1.6 for Uncommon Variants
    - 2.0 for Rare Variants