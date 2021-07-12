# VariantSkillReplacement

The Variant Skill Replacement scriptable object is used to replace one of the Variant's skills. This only replaces already existing and accesible skills.

If the original Body doesnt have an AISkillDriver that activates the secondary skill, replacing the original body's secondary skill will do nothing, since it doesnt add a skillDriver to use the skill.

| Variable Name | Description |
|--|--|
| Skill Slot |What Skillslot youre targeting, setting this to "none" is pointless.|
|SkillDef|The SkillDef to replace the original with.|