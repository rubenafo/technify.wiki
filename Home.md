# Stock documentation




 
## Adding technical indicators
Technify uses the [ta-lib library](https://github.com/mrjbq7/ta-lib) so the algorithms provided are the ones described in their repository [documentation](https://github.com/mrjbq7/ta-lib#indicator-groups).   
Check the [Indicators](https://github.com/rubenafo/technify/wiki/Indicators) wiki page to see how they are implemented.

```python
from technify import indicators
```
The indicators can be added by means of the __append__ function, the signature is the same for all of them:
1) the indicator _function name_
2) parameter list with the input columns
3) map of parameters to overwrite (optional)
4) _saveas_ parameter with a list of column names that will overwrite the default generated columns.

Example:

```python
msft = Stock.fromQuandl("EOD/MSFT").append(ov.ema, "Open", timeperiod=40)   # stores the result as 'ema'
msft = Stock.fromQuandl("EOD/MSFT").append(ov.bbands, saveas=["low", "medium", "high"])  # custom Bollinger bands
```
