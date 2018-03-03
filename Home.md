# Stock documentation

## Installation

The quickest way is to use pip, which will install all the dependencies (basically pandas and ta-lib wrappers):
```bash
pip install technify
```

If you intend to use Quandl often, getting a [API key](https://docs.quandl.com/docs#section-authentication) is advised to skip the 50 calls/day limit.   
Technify will try to read that key from the user's .bashrc:
```bash
export QUANDL_TOKEN="your_API_key"
```

## Loading data

Technify accepts any json structure and does it best to convert it to a Pandas dataset:

```python
data = [{'date': datetime.datetime(2018, 2, 19, 0, 0), 'o': 90.0, 'h': 90.800003, 'l': 89.480003, 
         'c': 90.360001, 'adjc': 90.360001, 'v': 230265, 'ticker': 'HO.PA'}]

thales = Stock(data)
```
which prints
```bash
>> Stock - available cols:['adjc', 'c', 'date', 'h', 'l', 'o', 'ticker', 'v']
```

It is also possible to retrieve the data directly from Quandl given its ticker:

```python
from technify import Stock

bitusd = Stock.fromQuandl("BCHARTS/KRAKENUSD")
```
Once the data is loaded, a console message shows the available columns:
```
>> BCHARTS/KRAKENUSD - available cols:['Open', 'High', 'Low', 'Close', 'Volume (BTC)', 'Volume (Currency)', 'Weighted Price']
``` 
All the data is stored inside a inner Pandas dataframe which can be access just by doing:
```
print (bitusd.data)
```
 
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
