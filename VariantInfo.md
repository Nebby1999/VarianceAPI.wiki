# VariantInfo
The VariantInfo ScriptableObject is the backbone of any variant you create, It's main function is to store data related to the stat changes and any other ScriptableObjects you create, such as Mesh replacements, skill replacements, etc.

The mod itself registers the Variants using all the information found within VariantInfo.
Due to the length of the scriptable object itself, it is separated in 5 distinct areas.

## Important Settings

| Variable Name      |                                                                                                                                        Description                                                                                                                                        |
|--------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| IdentifierName     | UNIQUE ID given to every variant. Used for Debugging and special interactions with VariantComponents                                                                                                                                                                                      |
| BodyName           | The name of the desired BodyPrefab to modify. Exclude the "Body" part of the name to properly obtian it. List of available Vanilla prefabs can be found [here](https://github.com/risk-of-thunder/R2Wiki/wiki/Resources-Paths)                                                            |
| OverrideName Array | Accepts only VariantOverrideName scriptable objects, information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/Variant-Override-Name)                                                                                                                         |
| IsModded           | Wether the bodyprefab youre trying to modify is from a mod. Trying to access a body prefab from a mod and not having this activated will return null when attempting to fetch the prefab.                                                                                                 |
| VariantConfig      | Accepts VariantConfig scriptable object, information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantConfig)                                                                                                                                             |
| AI Modifier        | Basic modifications to the variant's AI.  Default: No changes are made Unstable: The Variant attempts to use desesperation attacks whenever possible ForceSprint: The Variant always sprints                                                                                              |
| VariantTier        | The Variant's Tier Has no correlation with rewards nor with spawn chances Common: Nothing special Uncommon: Has a Purple Healthbar Rare: Has a purple healthbar and announces arrival Legendary: Has a Purple Healthbar, Announces arrival and makes a unique sound effect when spawning. |

## Reward Settings

* **Gives rewards**: Wether or not the variant gives rewards. if it's VariantHandler component is the only one active, then it wont drop rewards, however, if its a variant overlap, and the other variantHandler does give rewards, the variant will drop rewards, but ignoring the one that doesnt give rewards. A better explanation is layed on the [VariantRewardHandler] component page

* **Custom Variant Reward**: Accepts only a CustomVariantReward scriptable object, information on them can be found [here]

## Custom Inventory & Skills

* **Variant Inventory**: Accepts only a VariantInventory scriptable object, information on them can be found [here]

* **Custom Equipment**: Accepts only a EquipmentInfo scriptable object, information on them can be found [here]

* **Buff Array**: Accepts only VariantBuff scriptable objects, currently not implemented

* **Skill replacement Array**: Accepts only VariantSkillReplacement scriptable objects, information on them can be found [here]

## Stat Modifiers

* **Health Multiplier**: Multiplies the Variant's base health.

* **Move Speed Multiplier**: Multiplies the Variant's base speed. setting this too high can cause variants to slide around uncontrollably, to avoid this, use GoatHoofs instead.

* **Attack Speed Multiplier**: Multiplies the Variant's attack speed.

* **Damage Multiplier**: Multiplies the Variant's Damage.

* **Armor Multiplier**: Multiplies the Variant's Armor

* **Armor Bonus**: Adds or substracts armor from the variant. depending wether a negative or a positive number is in the input.

## Other Settings

* **Arrival Message**: Used mainly for Rare & Legendary variants, if left empty, it'll announce a generic message of their arrival

* **Mesh Replacement Array**: Accepts only VariantMeshReplacement scriptable objects, information on them can be found [here]

* **Material Replacement Array**: Accepts only VariantMaterialReplacement scriptable objects, information on them can be found [here]

* **Light Replacement Array**: Accepts only VariantLightReplacement scriptable objects, information on them can be found [here]

* **Size Modifier**: Accepts only a VariantSizeModifier scriptable object, information on them can be found [here]

* **Extra Component**: Accepts only a VariantExtraComponent scriptable object, information on them can be found [here]

* **Custom Death State**: Used to replace or modify a variant's DeathState. Accepts only a fully qualified class name.