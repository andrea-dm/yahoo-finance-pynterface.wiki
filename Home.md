**Welcome to the `yahoo-finance-pynterface` wiki!**

<br />

## Getting Started
It is really easy to use the Yahoo Finance Python Interface!<br />
The following three lines of code will print on screen the timeseries of `AAPL` close prices:

```python
    import yahoo_finance_pynterface as yahoo
    
    data = yahoo.Get.Prices("AAPL")
    print(data['Close'])
```

> Notice that the object `data` returned by the method `yahoo.Get.Prices` is an instance of the class `*pandas*.**DataFrame**`

Check the "examples" folder for further _examples_!