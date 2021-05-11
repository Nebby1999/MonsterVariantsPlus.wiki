# Item Reward System
> Note, the Item Reward system can be disabled completely by setting it's corresponding setting in the config to False.

MV+ Adds an Item reward system to help the player to keep up with the increasing difficulty of the game, since the higher the difficulty the greater threat a variant can pose. This works via [Hooking](https://github.com/Nebby1999/MonsterVariantsPlus/blob/b49269b830ca9bf9be8b29db3ac799e264742685/MonsterVariants%2B/Main%20Plugin.cs#L55) on DeathRewards.OnKilledServer and then [Rolls](https://github.com/Nebby1999/MonsterVariantsPlus/blob/b49269b830ca9bf9be8b29db3ac799e264742685/MonsterVariants%2B/SubClasses/ExtraRewards.cs#L12) the chance for an item drop based off the Variant's Tier.
The Item Reward System is affected by multiple config options and scenarios, below you can see more information regarding how it behaves while the player is in a hidden realm and other tidbits.

The Multipliers are Dependant on the Variant's Tier. Below are the default values for the multipliers.

    - 1.3 for Common Variants
    - 1.6 for Uncommon Variants
    - 2.0 for Rare Variants

## Item Reward System on Hidden Realms
To Avoid letting players farm for items in hidden realms, there's a special config option that determines how frequent the Item roll chance is done when a variant is killed.
The System depends entirely on the "HiddenRealmItemDropBehavior" config entry.
* When the config entry is set to "Unchanged", the Item Reward system continues as normal.
* When the config entry is set to "Halved", the mod first rolls a D20, if the dice lands on a number that's lower than 10 it'll attempt to spawn a reward, effectively cutting item rewards by half [(source)](https://github.com/Nebby1999/MonsterVariantsPlus/blob/b49269b830ca9bf9be8b29db3ac799e264742685/MonsterVariants%2B/Main%20Plugin.cs#L59)
* When the config entry is set to "Never", the mod will cause variants to never drop items inside Hidden Realms.

## Item Drop Chance - Explained
The item drop chance is not affected by luck, the way how the mod determines wether or not to spawn an item is hard coded, the only things that can be changed is the chances for an item tier to spawn.

The chance is determined via first rolling a D100, the result of this roll is always a float.
Then it begins to compare the result of the D100 against the Item drop chances, if the result is LOWER than the reward, then a monster will drop an item.
The mod always prioritizes the tiers in the following manner: Red > Green > White

Below is an image to help explain how the system works, detailing the default values for a rare variant to spawn an item.
>
             if (enemyVariant.tier == MonsterVariantTier.Rare)
            {
                float rng = Random.Range(0f, 100f);
                if (rng < ConfigLoader.RareRedChance) //Default Value is 1
                {
                    CreateDroplet(redItems, nextRedItems, victimBody, playerBody);
                }
                else if (rng < ConfigLoader.RareGreenChance + ConfigLoader.RareRedChance) //Default Green Value is 5
                {
                    CreateDroplet(greenItems, nextGreenItems, victimBody, playerBody);
                }
                else if (rng < ConfigLoader.RareWhiteChance + ConfigLoader.RareGreenChance + ConfigLoader.RareRedChance) //Default White Value is 10
                {
                    CreateDroplet(whiteItems, nextWhiteItems, victimBody, playerBody);
                }
            }
![](https://cdn.discordapp.com/attachments/570060692414267397/824472489152741386/thingy.png)
## Droplet spawning behavior
In case the variant was slain by the world or while being above a bottomless pit, there is an option to change where the droplet spawns, either from the point of origin of the variant, or from the point of origin of the player.
>
         private static void CreateDroplet(List<PickupIndex> itemList, int nextItem, CharacterBody victimBody, CharacterBody playerBody)
        {
            if(ConfigLoader.ItemSpawnsOnPlayer)
            {
                PickupDropletController.CreatePickupDroplet(itemList[nextItem], playerBody.transform.position, (Vector3.up * 20f) + (5 * Vector3.right * Mathf.Cos(Offset)) + (5 * Vector3.forward * Mathf.Sin(Offset)));
            }
            else //Item spawns from variant.
            {
                PickupDropletController.CreatePickupDroplet(itemList[nextItem], victimBody.transform.position, (Vector3.up * 20f) + (5 * Vector3.right * Mathf.Cos(Offset)) + (5 * Vector3.forward * Mathf.Sin(Offset)));
            }
        }