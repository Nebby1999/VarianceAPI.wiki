# Variant Override Name

The VariantOverrideName is a scriptable object which mainly holds information regarding the override name feature of VarianceAPI. it is used specifically to give the variant a unique name or identifying Variant Overlaps.

* **Override Type**: Override type describes how the override name will be applied, its an enum and has 3 possible values:

    - _Preffix_: The string supplied is appended at the beggining of the body's name.

    - _Suffix_: The string supplied is appended at the end of the body's name.

    - _Total Override_: The string supplied replaces the entire name.

* **Text to Add**: The text used, How is it used depends on what value Override Type has.

