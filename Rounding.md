
#### Rounding to decimal places

The **Decimal** type supports up to 15 decimal places.  
But probably a lower number of them are useful for the application. The less decimal places are used, the bigger can the Decimal value grow.
One of several roundig modes will be used to round the value to the desired maximum decimal places.

When the application starts, the **Decimal** behavior should be configured to appropriate decimal places for its purpose, as well as the preferred rounding mode.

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

| Rounding Mode | Explanation |
|---------------|-------------|
| UP            | Rounds away from 0 (positive or negative) |
| DOWN          | Rounds towards 0 (positive or negative) |
| CEILING       | Round towards positive Infinity (i.e., positive: away from 0; negative: towards 0) |
| FLOOR         | Round towards negative Infinity (i.e., positive: towards 0; negative: away from 0) |
| HALF_UP | When half between values, i.e. 5, rounds away from 0 |
| HALF_DOWN | When half between values, i.e. 5, rounds towards 0 |
| HALF_EVEN | When half between values, i.e. 5, rounds towards the next even neighbor.<br>So 2.5 will become 2, while 3.5 will become 4 |
| UNNECESSARY | Rounding should not be necessary, i.e. the value to round must have no more decimal places than desired one.<br>If it has, an ArithmeticException will be thrown|


#### Automatic Rounding

There is also an automatic rounding mode, which is per default *RoundingMode.HALF_UP* (commercial rounding).  
This mode can be changed via **Decimal.setRoundingMode(roundingMode: Decimal.RoundingMode)**.
``` kotlin
Decimal.setRoundingMode(roundingMode: Decimal.RoundingMode)

Decimal.getRoundingMode(): Decimal.RoundingMode
```
The automatic rounding mode is used when a Decimal must be rounded because it would otherwise contain too many decimal places. 
This might occur when a numeric String is parsed, or a calculation took place, and the resulting decimal places are more than desired (see [text](url) or more than 15

#### How to use

The rounding modes can be used in SetScale:
``` kotlin
setScale(desiredDecimalPlaces: Int, rounding: Decimal.RoundingMode = autoRoundingConfig.roundingMode): Decimal
```

Furthermore, there are four standard rounding functions that round to whole values (no decimal places):
``` kotlin
trunc(): Decimal  // RoundingMode.DOWN

floor(): Decimal  // RoundingMode.FLOOR

ceil(): Decimal  // RoundingMode.CEILING

round(): Decimal  // RoundingMode.HALF_EVEN
``` 


