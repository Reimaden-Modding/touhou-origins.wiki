`touhouorigins:enchantability`

An item condition type which gets the item's enchantability. Vanilla enchantability values can be found on the minecraft wiki. Items without an enchantability value are considered to have 0 enchantability.

Fields:<br>
`comparison`<br>
`compare_to`

Example:
```
"item_condition": {
    "type": "touhouorigins:enchantability",
    "comparison": ">=",
    "compare_to": 15
}
```

This example will check if the item has an enchantability tier of 15 or higher. (Which in the context of tools, would allow wood, netherite, and gold to return true).