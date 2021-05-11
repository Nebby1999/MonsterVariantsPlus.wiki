# XP Reward System
> Note, the XP Reward system can be disabled completely by setting it's corresponding setting in the config to False.

MV+ Adds a XP reward system to help the player level up when they slain a Variant. This works via [Hooking](https://github.com/Nebby1999/MonsterVariantsPlus/blob/b49269b830ca9bf9be8b29db3ac799e264742685/MonsterVariants%2B/Main%20Plugin.cs#L81) on DeathRewards.OnKilledServer and directly [modifying](https://github.com/Nebby1999/MonsterVariantsPlus/blob/b49269b830ca9bf9be8b29db3ac799e264742685/MonsterVariants%2B/SubClasses/MultiplyXP.cs#L8) the expReward Variable by multiplying the current value.

The Multipliers are Dependant on the Variant's Tier. Below are the default values for the multipliers.

    - 1.3 for Common Variants
    - 1.6 for Uncommon Variants
    - 2.0 for Rare Variants

Normally, the [AssetLoaderAndChecker](https://github.com/Nebby1999/MonsterVariantsPlus/blob/b49269b830ca9bf9be8b29db3ac799e264742685/MonsterVariants%2B/SubClasses/AssetLoaderAndChecker.cs) fixes the values in case the user decided to put values under 1.0f, disabling the AssetLoaderAndChecker allows for the xp reward for killing a variant to be multiplied by a number lower than 1.