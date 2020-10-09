Helpful links:

https://stackoverflow.com/questions/57814043/set-up-proxy-on-selenium-geckodriver

https://developer.mozilla.org/en-US/docs/Mozilla/Preferences/Mozilla_networking_preferences

https://github.com/mozilla/geckodriver/issues/97

Example:

- One solution
```python
webdriver.DesiredCapabilities.CHROME['proxy'] = {
        "proxyType": "manual",
        "socksProxy": "url:port",
        "socksVersion": 5,
}
```

- Another solution
```python
profiles = webdriver.FirefoxProfile()
profiles.set_preference('network.proxy.type', 1)
profiles.set_preference('network.proxy.socks', 'url')
profiles.set_preference('network.proxy.socks_port', port)
profiles.set_preference('network.proxy.socks_version', 5)
webdriver.Firefox(options=options, firefox_profile = profiles, executable_path=path,)
```