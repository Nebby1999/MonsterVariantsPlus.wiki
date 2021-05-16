# Artifact of Variance
The Artifact of Variance is a new Artifact added by MVP
When enabled, it iterates thru every single VariantHandler component, and multiplies the VariantHandler's SpawnRate value by a certain value determined in the Config File. Effectively Increasing Variant SpawnRate


## Variant Spawn Rate Multiplier
In the Config File, the Variant Spawn Rate Multiplier dictates how more common variants become when the artifact is enabled, with it's default Value (2) it causes the spawnarates of Variants to multiply by 2. All of this is made using a custom hook that hooks onto the VariantHandler's Awake method.

To avoid certain bad spawnrate values, like -40 or 125, the code makes sure no variant's spawnrate exceeds 100, or is a negative number.

When the Artifact is disabled, the game automatically sets each Variant's spawn rate back to the original Value

   

        public static void MonsterVariantAwakeHook(Action<VariantHandler> orig, VariantHandler self)
        {
            var origRate = self.spawnRate;
            if (RunArtifactManager.instance.IsArtifactEnabled(Variance))
            {
                self.spawnRate *= ConfigLoader.SpawnRateMultiplier;
                //Avoid potentially bad spawn rates
                if(self.spawnRate < 0)
                {
                    self.spawnRate = 0;
                }
                else if(self.spawnRate > 100)
                {
                    self.spawnRate = 100;
                }
            }
            orig(self);
            self.spawnRate = origRate;
        }

## Increased Rewards
While the Artifact of Variance by itself doesnt increase rewards, there is a config option which multiplies all rewards by the Variant Spawn Rate Multiplier. this is Disabled by Default.

## Showcase Video
(Note, in this case, the spawn rate multiplier was set to 1000, effectively causing all VariantHandler's SpawnRates to be set to 100.)
![](https://www.youtube.com/watch?v=sHErNuBD69E)