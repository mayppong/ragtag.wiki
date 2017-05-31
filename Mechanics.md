## Damage Calculation

The calculation of the damage should be close to exponential but disallow small incremental changes from a single source to make a large impact to the overall changes.

To accomplish that, we multiply the effective attribute value of the character to its equipments.

```
(ATTACKER_ATK * ATTACKER_EQUIPMENT_ATK)
 -------------------------------------   * (SUM_OF_MODIFIERS)
(DEFENDER_DEF * DEFENDER_EQUIPMENT_DEF)
```

Instead of taking the square value of the sum of attack, this ensures that the character's damage doesn't also grow exponentially from just a small change either from the equipment or the character's own attributes.

```
EX: character's attack: 100, equipment's attack: 50

# taking the sum
(100 + 50)^2 = 22,500
(100 + 51)^2 = 22,801 (301 higher, or 1.3%)
(105 + 50)^2 = 24,025 (1,525 higher, or 6.7%)
(120 + 50)^2 = 28,900 (6,400 higher, or 28.4%)

# multiplying each other
(100 * 50) = 5,000
(100 * 51) = 5,100 (100 higher, or 2%)
(105 * 50) = 5,250 (250 higher, or 5%)
(120 * 50) = 6,000 (1,000 higher, or 20%)
```

The example should look the same for the defence value as well.
