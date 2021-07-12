If you want to create your custom UI Screens, please follow these steps

1. Confirm your class to `LiveBroadcastDelegate` to get real time Updates
```swift
class PreviewScreenController: UIViewController, LiveBroadcastDelegate {
    private var uniqueIdentifier = UUID()
    override func viewDidLoad() {
        super.viewDidLoad()
        LiveBroadcast.instance.addLBEventsDelegate(uuid: self.uniqueIdentifier, delegate: self)
    }
}
```

2. Load Broadcast Object
```swift
let broadcastId = "354df6f1-e2fc-11eb-ba07-791f5f0cd584"
LiveBroadcast.getBroadcast(with: broadcastId, completion: {[weak self](broadcast,error) in
    guard let strongSelf = self else {
        print(error?.errorCode ?? "")
        print(error?.errorMessage ?? "")
        print(error?.statusCode ?? 500)
        return
    }
// Use Broadcast Object to update UI
})
```

3. Subscribe Broadcast to get real Time Updates
```swift
self.broadcasts?.subscribeEvents()
```

4. Check Wether Anonymous user is allowed to watch
```swift

```

5. Check Wether Guest User is Allowed to Chat
```swift

```

6. Load Old Chat Message using broadcast object
```swift

```

7. Load Broadcast Products using Broadcast object
```swift

```

8. Send Reactions
```swift

```

9. Send Chat Messages
```swift

```

10. Start Watching Broadcast
```swift

```

11. Creat Guest User to send chat message if allowed
```swift

```

12.  

