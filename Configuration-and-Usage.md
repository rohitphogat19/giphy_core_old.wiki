To use SDK in your Project you need to first configure SDK with Channelize keys.

### Configure SDK

To configure SDK you need to add the following code in `didFinishLaunchingWithOptions` function of your project's `AppDelegate.swift` file.

```swift
var configurations = LBConfig()
configurations.apiPublicKey = "YOUR_CHANNELIZE_PUBLIC_KEY"
LiveBroadcast.configure(with: configurations)
```