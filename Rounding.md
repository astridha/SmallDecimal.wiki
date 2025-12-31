
#### Rounding Modes

There are similar eight rounding modes as in BigDecimal:

``` kotlin
public enum class RoundingMode {
UP,
DOWN,
CEILING,
FLOOR,
HALF_UP,
HALF_DOWN,
HALF_EVEN,
UNNECESSARY
}
``` 
#### Automatic Rounding

There is an automatic rounding mode, which is per default *RoundingMode.HALF_UP* (commercial rounding).  
This mode can be changed via **Decimal.setRoundingMode(roundingMode: RoundingMode)**.
``` kotlin
Decimal.setRoundingMode(roundingMode: RoundingMode)

Decimal.getRoundingMode(): RoundingMode
```
The automatic rounding mode is used when a Decimal must be rounded because it would otherwise too many decimal places. 
This might occur when a numeric String is parsed, or a calculation took place, and the resulting decimal places are more than desired (see [text](url) or more than 15

#### How to use

The rounding modes can be used in SetScale:
``` kotlin
setScale(desiredprecision: Int, rounding: RoundingMode = autoRoundingMode): Decimal
```

Furthermore, there are four standard rounding functions that round to whole values (no decimal places):
``` kotlin
trunc(): Decimal  // RoundingMode.DOWN

floor(): Decimal  // RoundingMode.FLOOR

ceil(): Decimal  // RoundingMode.CEILING

round(): Decimal  // RoundingMode.HALF_EVEN
``` 


