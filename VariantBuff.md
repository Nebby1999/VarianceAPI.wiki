# VariantBuff

The VariantBuff scriptable object applies a buff to the variant once it spawns. Allowing the buff to be either permanent or expiring on a timer.
does NOT work for DoT effects.

It's divided in 2 Sections.

## VariantBuff

| Variable Name | Description |
|--|--|
| BuffDef | The Buff's BuffDef, this must match the internal name of the BuffDef |

## Timed Settings

| Variable Name | Description |
|--|--|
| Is Timed |Wether or not the buff expires on a timer<br>If left false, the remaining 2 variables do not get involved <br> in applying the Buff|
|Time|How Long the buff lasts|
|Stacks|How Many Buff Stacks to give.|