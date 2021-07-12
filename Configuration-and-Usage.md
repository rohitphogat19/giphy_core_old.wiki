To use SDK in your Project you need to first configure SDK with Channelize keys.

### Configure SDK

To configure SDK you need to add the following code in `didFinishLaunchingWithOptions` function of your project's `AppDelegate.swift` file.

```swift
var configurations = LBConfig()
configurations.apiPublicKey = "YOUR_CHANNELIZE_PUBLIC_KEY"
LiveBroadcast.configure(with: configurations)
```

### Open Broadcast List Screen

Broadcast List screen contains list of Live, Upcoming and Past Broadcasts.
Use below code to open the screen.

```swift
let controller = LBBroadcastsViewController()
self.navigationController?.pushViewController(controller, animated: true)
```

### Open a Particular Broadcast

If you have a Broadcast Id, you can directly see that broadcast without navigating to List Screen. If broadcast is Live, it will show you live screen, if broadcast is completed, then it will show you recorded video along with chat messages and products list and if broadcast has not started yet, it will show you preview mode. Also it will automatically switch view according to broadcast status. For e.g, if broadcast was in upcoming state and host started the broadcast, then it will switch its view from preview mode to live mode.
Use below code to open the screen.

```swift
let controller = LBBroadcastScreenViewController()
controller.broadcastId = broadcast.id ?? ""
self.navigationController?.pushViewController(controller, animated: true)
```

**Note:** 


