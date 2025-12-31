The Decimals type can be configured in several ways for the needs of the application.

# Configuring Arithmetic Calculations

## setRoundingMode(RoundingMode)
configures all automatic rounding when no explicit rounding mode is given locally.

## setMaxDecimalPlaces(Int)
sets the number of decimal places every Decimal will be rounded to automatically.  
The supported range is from 0 to 15.   
15 is the default value and the maximum supported decimal places.  
**setMaxDecimalPlaces(2)** means that all Decimals will be rounded to two decimal places.  
**setMaxDecimalPlaces(0)** means that only whole numbers will be generated.

## setMinDecimals(Int)
sets the number of minimum decimal places the Decimal will be formatted to with **toString()**.  
The supported range is from 0 to any positive value.   
0 is the default value and means there is no mandatory number of decimal places to print.  
If this setting sets more decimal places than the Decimal value has, the remaining decimal places are filled with "0"s.  
**setMinDecimals(2)** means that at least two decimal places are shown when using **toString()** (but more if the Decimal has more decimal places).

## setThrowOnErrors(Boolean)
configures whether ArithmeticExceptions are thrown when NaN, overflows etc. occur.

# Configuring Output

## setMinDecimals(Int)
sets the number of minimum decimal places the Decimal will be formatted to with **toString()**.  
The supported range is from 0 to any positive value.   
0 is the default value and means there is no mandatory number of decimal places to print.  
If this setting sets more decimal places than the Decimal value has, the remaining decimal places are filled with "0"s.  
**setMinDecimals(2)** means that at least two decimal places are shown when using **toString()** (but more if the Decimal has more decimal places).

