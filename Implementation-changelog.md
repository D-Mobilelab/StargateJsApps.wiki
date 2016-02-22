# Implementation changelog

**When you have a product that already integrate StargateJS and you want to update StargateJS to newer version, you may need to change something or to add new API calls.**

**Here you'll find what to do for new releases:**

## v0.1.8
> AppsFlyer conversion data callback

* Call Stargate.setConversionDataCallback(callBackFunction) before Stargate.initialize().

## v0.1.6
> Webapp analytics callback for MFP

* Call Stargate.setAnalyticsCallback(callBackFunction) before Stargate.initialize().

## v0.1.4
> Initialization outside hybrid and isHybrid

* Call Stargate.initialize(configurations, callback) with only two parameters. Deprecated pubKey and forge.
* Stargate.initialize() callback must NOT save hybrid status, because is called also when is not hybrid, but with _status_ = **false**
* Stargate.initialize() callback is called with a parameter that return the isHybrid status
* Stargate.initialize() when is running inside hybrid save it status with cookie and localStorage (hybrid=1 and stargateVersion=2 as cookie and localStorage), but is suggested to use Stargate.isHybrid() to check if we are running as hybrid
* Stargate.isHybrid() return a boolean indicating that we are inside hybrid; this works even when Stargate.initialize() has not be called

