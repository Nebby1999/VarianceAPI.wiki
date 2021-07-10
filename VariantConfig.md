# VariantConfig

The VariantConfig is a scriptable object which's main purpose is to store values related to the ConfigFile of your mod.

Its divided into 2 separate categories.

## Variant Config

* **Spawn Rate**: Dictates how frequent the variant spawns. ranging from 0 to 100. This value has no effect on the Variant's Tier.

* **Is Unique**: Wether or not the variant can have overlaps. currently it's not 100% accurate and its buggy, not reccomended to use.

* **Identifier**: This must match the Identifier of the VariantInfo the VariantConfig is attached to.

## Mod Atributes
(Mod Attributes are used mainly for modded variants, do not touch these settings unless the VariantConfig youre creating is for a modded variant!)

* **Is Modded**: Wether or not the variant requires another mod to function correctly, this does not affect the process of Variant registration and its only used for the Config file

* **Mod Name**: The Required mod's name for the variant to function correctly, used mainly in the config file.

* **Mod Author**: The Author of the mod required for the variant to function correctly, used mainly in the config file.

* **Mod GUID**: The GUID of the mod required for the variant to function correctly, this MUST match the required mod's internal GUID.