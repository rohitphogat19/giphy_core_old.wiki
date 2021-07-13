LiveBroadcast SDK provides a simple way to notify client applications for real-time events happening across the application. Achieve this by registering event handlers for the events. Whenever an event occurs, the respective handler is executed.

To receive events happening for broadcasts from Channelize.io server confirm your class with `LBRealTimeEventsDelegate` protocol and register your class to this protocol with a unique ID.

To register your class, implement below example

```swift
class BroadcastsListsViewController: UIViewController, LBRealTimeEventsDelegate {
    var screenIdentifier = UUID()
    override func viewDidLoad() {
        LBRealTimeEventsHandler.instance.addDelegate(identifier: self.uniqueIdentifier, delegate: self)
    }
}
```

### Real Time Events CallBack Functions

Now implement `LBRealTimeEventsDelegate` methods in your class according to requirements
```swift
public protocol LBRealTimeEventsDelegate {
    func didBroadcastStatusUpdated(update: LBBroadcastStatusUpdateData)
    func didWatchersCountUpdated(update: LBWatchersUpdateData)
    func didNewReactionAddedToBroadcast(update: LBReactionData)
    func didRecievedNewMessageInBroadcast(update: LBBroadcastNewMessageData)
    func didMessageDeletedFromBroadcast(update: LBBroadcastMessagesDeletedData)
    func didBroadcastProductFeaturedUnfeatured(update: LBProductsFeaturedUnfeaturedData)
}
```
#### 1. Broadcast Started

This event is called when a host goes Live. Status of broadcast changes from `.upcoming` to `.live`.

**Function**
```swift
func didBroadcastStarted(update: LBBroadcastLiveUpdate)
```

**LBBroadcastLiveUpdate** Properties

| Name | Type | Description |
| ---- | ---- | ---- |
| broadcastId | `String?` | Broadcast Id whose Status is updated |
| broadcastTitle | `String?` | Broadcast Title |
| newStatus | `LBBroadcastStatus?` | Updated Broadcast Status |
| broadcastActualStartTime | `Date?` | Actual Broadcast Start Time. It is the time at which the Host goes live |
| liveUserId | `String?` | Id of the User who started the broadcast |
| liveUserDisplayName | `String?` | Display name of the user who started the broadcast |

#### 2. Broadcast Completed

This event is called when a host ended the broadcast. Status of broadcast changes from `.live` to `.completed`.

**Function**
```swift
func didBroadcastCompleted(update: LBBroadcastCompletedUpdate)
```

**LBBroadcastCompletedUpdate** Properties

| Name | Type | Description |
| ---- | ---- | ---- |
| broadcastId | `String?` | Broadcast Id whose Status is updated |
| broadcastTitle | `String?` | Broadcast Title |
| newStatus | `LBBroadcastStatus?` | Updated Broadcast Status |
| broadcastActualEndTime | `Date?` | Actual Broadcast End Time. It is the time at which the Host ended the broadcast |
| totalDuration | `Int?` | Total Durations in Seconds for completed broadcast. This value will be nil if newStatus is live. |
