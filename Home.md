**Welcome to the `yahoo-finance-pynterface` wiki!**

<br />

## Getting Started
It is really easy to use the Yahoo Finance Python Interface!<br />
We may use `yahoo-finance-pynterface` to retrieve the timeseries of stock prices (anything between open, high, low, and close) and volumes as well as the timeseries of dividends and stock splits.<br />
The package provides the following three methods to interact with the Yahoo Finance API:
- `yahoo.Get.Prices`
- `yahoo.Get.Dividends`
- `yahoo.Get.Splits`

<br />
#### `yahoo.Get.Prices`
This method has just one mandatory argument: the ticker!
As an example, the following three lines of code will print on screen the timeseries of `AAPL` close prices:

```python
    import yahoo_finance_pynterface as yahoo
    
    data = yahoo.Get.Prices("AAPL")
    print(data['Close'])
```
<br />
> Notice that the object `data` returned by the method `yahoo.Get.Prices` is an instance of the class `pandas.DataFrame`
<br />
Since `data` is a `pandas.DataFrame`, we can plot the result in a line chart as follows:

```python    
    data.plot(y='Close')
```

<br />

Check the "examples" folder for further _examples_!