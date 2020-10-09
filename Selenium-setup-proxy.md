Helpful links:

https://stackoverflow.com/questions/57814043/set-up-proxy-on-selenium-geckodriver

https://developer.mozilla.org/en-US/docs/Mozilla/Preferences/Mozilla_networking_preferences

https://github.com/mozilla/geckodriver/issues/97

Example:

```python
webdriver.DesiredCapabilities.CHROME['proxy'] = {
        "proxyType": "manual",
        "socksProxy": "url:port",
        "socksVersion": 5,
}
```