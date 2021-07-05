## Import LiveBroadcast SDK

Before calling any LiveBroadcast API in your project, please use
```
import LiveBroadcast
```

## Configure API SDK

To configure API SDK you need to add the following code in `didFinishLaunchingWithOptions` function of your project's `AppDelegate.swift` file.

```swift
var configurations = LBConfig()
configurations.apiPublicKey = "YOUR_CHANNELIZE_PUBLIC_KEY" 
configurations.storeUrl = "YOUR_STORE_URL"
LiveBroadcast.configure(with: configurations)
```

## Configure UI SDK

To configure API SDK you need to add the following code in `didFinishLaunchingWithOptions` function of your project's `AppDelegate.swift` file.

```swift
LiveBroadcastUI.configure()
```
