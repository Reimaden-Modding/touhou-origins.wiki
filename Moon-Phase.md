`touhouorigins:moon_phase`

An entity condition type which gets the moon phase of the player's current dimension. Will always be false if the player is in a dimension without a moon. Note that moon phases are still able to return true during day time.

Fields:<br>
`comparison`<br>
`compare_to`

Valid compare to values:<br>
`0`: Full Moon<br>
`1`: Waning Gibbous<br>
`2`: Last Quarter<br>
`3`: Waning Crescent<br>
`4`: New Moon<br>
`5`: Waxing Crescent<br>
`6`: First Quarter<br>
`7`: Waxing Gibbous<br>

Example:
```
"condition": {
    "type": "touhouorigins:moon_phase",
    "comparison": "!=",
    "compare_to": 0
}
```

This example will check if the player's current dimension has a moon and is not a full moon.