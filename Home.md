## Welcome to the Touhou Origins wiki!
This wiki will list the power types and other useful stuff added by this mod.
***
**Power types**

`touhouorigins:modify_behavior` Allows changing most hostile or neutral mobs to be peaceful/neutral, and a select few mobs to be hostile towards the player. Can be inverted.

- `behavior`: Enum, accepts either `hostile`, `neutral`, or `passive`.
- `entities`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array/) of [Entity Type](https://origins.readthedocs.io/en/latest/types/entity_condition_types/entity_type/) [Identifiers](https://origins.readthedocs.io/en/latest/types/data_types/identifier/). Can be empty.
- `inverted`: A [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/). Optional.

[Example 1](https://github.com/Maxmani/touhou-origins/blob/1.19/src/main/resources/data/touhouorigins/powers/presence_of_no_merit.json), [Example 2](https://github.com/Maxmani/touhou-origins/blob/1.19/src/main/resources/data/touhouorigins/powers/one_of_us.json)