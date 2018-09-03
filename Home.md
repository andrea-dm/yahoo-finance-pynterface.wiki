**Welcome to the `yahoo-finance-pynterface` wiki!**

<br />

# A brief review
It is really easy to use the Yahoo Finance Python Interface!<br />
We may use `yahoo-finance-pynterface` to retrieve the timeseries of stock prices (anything between open, high, low, and close) and volumes as well as the timeseries of dividends and stock splits.<br />
The package provides the following three methods to interact with the Yahoo Finance API:

- *yahoo*.`Get.Prices`
- *yahoo*.`Get.Dividends`
- *yahoo*.`Get.Splits`

As a matter of fact, the Yahoo Finance Python Interface provides also the method

- *yahoo*.`Get.Info`

which is designed to expose basic info about the financial instrument we are interested in.

<br />

### *yahoo*.`Get.Prices`
This method has just one mandatory argument: the ticker!<br />
As an example, the following three lines of code will print on screen the timeseries of `AAPL` close prices:

<br />

```python
    In[1]: import yahoo_finance_pynterface as yahoo
    
    In[2]: data = yahoo.Get.Prices("AAPL")
    In[3]: print(data['Close'])
```

<br />

> Notice that the object `data` returned by the method `yahoo.Get.Prices` is an instance of the class `pandas.DataFrame`

<br />

Since `data` is a `pandas.DataFrame`, we can plot the result in a line chart as follows:

<br />

```python    
    In[4]: import matplotlib.pyplot as plt
    In[5]: data.plot(y='Close')
    In[6]: plt.show()
```

<br />

Check the script [`getting_price.py`](https://github.com/andrea-dm/yahoo-finance-pynterface/blob/master/examples/getting_price.py) for a complete example!<br />

<br />

The first argument of *yahoo*.`Get.Prices` is not restricted to only one ticker at the time!<br />
As the function annotations suggest, it is ready to accept a list of `str` as well:

<br />

```python
    In[7]: of_these_tickers = ["AAPL", "GOOGL"]
    In[8]: data = yahoo.Get.Prices(of_these_tickers)
```

<br />
However, in such a case a `dict` of `str, pandas.Dataframe` pairs is returned:<br />

<br />

```python
    In[9]: type(data)
    Out: <class 'dict'>
```

<br />

# Advanced usage
*work in progress*

<br />

# For the developers
If you are a developer, or just a very curious person, you might be interested in the following:

- why the namespace `Get`?
- what are the "access modes" (or "api")?
- why concurrency?

<br />

# Implementation
The following are the classes implemented in **yahoo-finance-pynterface**:
- *class* `Get`
- *class* `api.Session`
- *class* `api.Response`
- *class* `api.Query`
- *enumeration class* `api.EventsInQuery`
- *enumeration class* `api.AccessModeInQuery`
- *enumeration class* `core.ProcessingMode`
- *enumeration class* `core.API`