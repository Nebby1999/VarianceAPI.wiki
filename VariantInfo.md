# VariantInfo
The VariantInfo ScriptableObject is the backbone of any variant you create, It's main function is to store data related to the stat changes and any other ScriptableObjects you create, such as Mesh replacements, skill replacements, etc.

The mod itself registers the Variants using all the information found within VariantInfo.
Due to the length of the scriptable object itself, it is separated in 5 distinct areas.

## Important Settings


| Variable Name | Description |
|--|--|
| IdentifierName | UNIQUE ID Given to every Variant<br>Used for debugging and special<br>interactions with VariantComponents|
| BodyName | The name of the desired BodyPrefab to modify.<br>Exclude the "Body" part of the name to properly<br>obtain it.<br>For example, LemurianBody turns into just Lemurian.<br>List of available vanilla prefabs can be found [here](https://github.com/risk-of-thunder/R2Wiki/wiki/Resources-Paths)|
|OverrideName Array|Accepts only VariantOverrideName Scriptable objects<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/Variant-Override-Name)|
|IsModded|Wether the BodyPrefab youre trying to modify is from a mod.<br>Trying to access a body prefab from a mod and not having this<br>set to true will return null when attempting to fetch the prefab|
|VariantConfig|Accepts VariantConfig scriptable object.<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantConfig)|
|AIModifier|Basic modifications to the Variant's AI<br>Default: No changes are made<br>Unstable: The variant attempts to use Desesperation Attacks whenever possible<br>ForceSprint: The variant always sprints|
|VariantTier|The Variant's Tier, Has no correlation with rewards nor<br>with spawn chances<br>Common: Nothing special<br>Uncommon: Has a purple healthbar<br>Rare: Has a purple healthbar and announces arrival<br>Legendary: Has a purple healthbar, announces arrival and<br>makes a unique sound effect when spawning|

## Reward Settings


| Variable Name | Description |
|--|--|
| Gives Rewards | Wether or not the variant gives rewards or<br>if its used in rewards calculations. |
|Custom Variant Reward|Accepts only a CustomVariantReward Scriptable Object<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/CustomVariantReward)|


## Custom Inventory & Skills


| Variable Name | Description |
|--|--|
| Variant Inventory | Accepts only a VariantInventory scriptable object<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantInventory) |
|Custom Equipment|Accepts only an EquipmentInfo scriptable object<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/EquipmentInfo)|
|Buff Array| Accepts only VariantBuff scriptable objects<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantBuff)|
|Skill Replacement Array|Accepts only VariantSkillReplacement Scriptable Objects<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantSkillReplacement)|

## Stat Modifiers

| Variable Name | Description |
|--|--|
| Health Multiplier | Multiplies the Variant's Base Health. |
|Movement Speed Multiplier|Multiplies the Variant's Base Speed.|
|Attack Speed Multiplier|Multiplies the Variant's Attack Speed|
|Damage Multiplier|Multiplies the Variant's Damage|
|Armor Multiplier|Multiplies the Variant's Armor|
|Armor Bonus|Adds or subtracts armor from the Variant<br>depending wether a negative or positive number<br>is in the input.|

## Other Settings

| Variable Name | Description |
|--|--|
| Arrival Message | Used for Rare and Legendary Variants<br>If left empty it'll announce a generic message. |
|Mesh Replacement Array|Accepts only VariantMeshReplacement scriptable objects<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantMeshReplacement)|
|Material Replacement Array|Accepts only VariantMaterialReplacement scriptable objects<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantMaterialReplacement)|
|Light Replacement Array|Accepts only VariantLightReplacement scriptable objects, information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantLightReplacement)|
|Size Modifier|Accepts only a VariantSizeModifier scriptable object<br> information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantSizeReplacement)|
|Extra Component|Accepts only a VariantExtraComponent scriptable object<br>Information on them can be found [here](https://github.com/Nebby1999/VarianceAPI/wiki/VariantExtraComponent)|
|Custom Death State|Replaces a variant's DeathState.<br>Accepts only a Fully Qualified Class name.|