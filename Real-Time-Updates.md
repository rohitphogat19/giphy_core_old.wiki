LiveBroadcast SDK provides a simple way to notify client applications for real-time events happening across the application. Achieve this by registering event handlers for the events. Whenever an event occurs, the respective handler is executed.

To receive events happening for broadcasts from Channelize.io server confirm your class with `LBRealTimeEventsDelegate` protocol and register your class to this protocol with a unique ID.

#### Step 1. Register your class. implement below example

```swift
class BroadcastsListsViewController: UIViewController, LBRealTimeEventsDelegate {
    var screenIdentifier = UUID()
    override func viewDidLoad() {
        LBRealTimeEventsHandler.instance.addDelegate(identifier: self.uniqueIdentifier, delegate: self)
    }
}
```

#### Step 2. Add broadcast to Observe
```swift
LBRealTimeEventsHandler.instance.startObservingBroadcast(broadcast: self.broadcast)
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


#### 3. Watchers Count Updated

This event is called when a user start watching a broadcast or stop watching broadcast.

**Function**

```swift
func didWatchersCountUpdated(update: LBWatchersUpdateData)
```

**LBWatchersUpdateData** Properties

| Name | Type | Description |
| ---- | ---- | ---- |
| broadcastId | `String?` | Broadcast Id in which watchers are updated |
| broadcastTitle | `String?` | Broadcast Title |
| newWatchersCount | `Int?` | New Watchers Count |
| userId | `String?` | Id of the user who either start watching or Stop Watching Broadcast |
| userDisplayName | `String?` | Display Name of user who either start watching or Stop Watching Broadcast |
| updateType | `LBWatchersUpdateType?` | Type of update. Possible values are `.stopWatching` and `.startWatching` |


#### 4. New Reaction is Added to the Broadcast

This event is called when any audience send a reaction.

**Function**
```swift
func didNewReactionAddedToBroadcast(update: LBReactionData)
```

**LBReactionData** Properties

| Name | Type | Description |
| ---- | ---- | ---- |
| broadcastId | `String?` | Broadcast Id in which watchers are updated |
| broadcastTitle | `String?` | Broadcast Title |
| newReactionsCountInfo | `[String:Int]?` | New Reactions count info. For e.g ["heart": 20, "like": 60, "disLike": 5] |
| reactionTime | `Date?` | Time at which reaction is added |
| reactionId | `String?` | Unique reaction id |
| reactionType | `String?` | Reaction type. For e.g "heart", "like", etc. |
| userId | `String?` | Id of the user who send reaction |
| userDisplayName | `String?` | Display name of user who send reaction |


#### 5. New Chat Message

This event is called when a new message is added to chat by any user

**Function**

```swift
func didRecievedNewMessageInBroadcast(update: LBBroadcastNewMessageData)
```

**LBBroadcastNewMessageData** Properties

| Name | Type | Description |
| ---- | ---- | ---- |
| message | `LBMessage?` | Added Message. Please compare Message conversation id with broadcast conversation id to update correct screen. |
| timeStamp | `Date?` | Time of the event |


#### 6. Message Deleted from Broadcast

This event is called when Broadcast moderator deleted a message from chat.

**Function**
```swift
func didMessageDeletedFromBroadcast(update: LBBroadcastMessagesDeletedData)
```

**LBBroadcastMessagesDeletedData** Properties

| Name | Type | Description |
| ---- | ---- | ---- |
| deletedMessages | `[LBMessage]?` | Deleted Messages array. Please compare Message conversation id with broadcast conversation id to update correct screen. |
| timeStamp | `Date?` | Time of the event |


#### 6. Product Spotlight

This event is called when the host spotlight a product or remove a product from spotlight.

**Function**
```swift
func didBroadcastProductFeaturedUnfeatured(update: LBProductsFeaturedUnfeaturedData)
```

**LBProductsFeaturedUnfeaturedData** Properties

| Name | Type | Description |
| ---- | ---- | ---- |
| timeStamp | `Date?` | Time at which event happen |
| broadcastId | `String?` | Broadcast Id in which update happened |
| broadcastTitle | `String?` | Broadcast Title |
| productIds | `[String]` | Product Ids array for which update happened |
| updateType | `LBProductsFeaturedUpdateType?` | Type of update. Possible values are `.featured` and `.unFeatured`. `.featured` is when products are spotlighted. `.unFeatured` when products are removed from spotlight. |


### Example
```swift

import UIKit
import LiveBroadcast
import LiveBroadcastUI

class BroadcastsListViewController: UIViewController, LBRealTimeEventsDelegate {

    private var uniqueIdentifier = UUID()

    override func viewDidLoad() {
        super.viewDidLoad()
        
        // Do your UI Stuff
        
        // Add Delegate
        LBRealTimeEventsHandler.instance.addDelegate(identifier: self.uniqueIdentifier, delegate: self)
        
        // Load Live Broadcasts
        self.loadBroadcasts()
    }

    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        if self.isMovingFromParent {
            LBRealTimeEventsHandler.instance.removeDelegate(identifier: self.uniqueIdentifier)
        }
    }

    private func loadBroadcasts() {
        var queryBuilder = LBBroadCastsListQueryBuilder()
        queryBuilder.limit = 30
        queryBuilder.skip = 0
        queryBuilder.status = .live
        queryBuilder.sort = .ASC
        
        LiveBroadcast.getBroadcasts(queryBuilder: queryBuilder, completion: {[weak self](broadcasts,error) in
            guard error == nil else {
                print(error?.errorMessage ?? "")
                print(error?.errorCode ?? "")
                print(error?.statusCode ?? 500)
                return
            }
            
            let allBroadcasts = broadcasts ?? []
            
            // Start Observing broadcasts Events
            allBroadcasts.forEach({
                LBRealTimeEventsHandler.instance.startObservingBroadcast(broadcast: $0)
            })

            // Update your Screens
        })
    }

    // MARK: - Delegates Functions
    func didBroadcastCompleted(update: LBBroadcastCompletedUpdate) {
        // Called when Broadcast is completed
    }

    func didBroadcastStarted(update: LBBroadcastLiveUpdate) {
        // Called when Broadcast is Started
    }

    func didWatchersCountUpdated(update: LBWatchersUpdateData) {
        // Called when Watchers Number is updated
    }

    func didNewReactionAddedToBroadcast(update: LBReactionData) {
        // Called when a new reaction is added
    }

    func didRecievedNewMessageInBroadcast(update: LBBroadcastNewMessageData) {
        // Called When a new Message is recevied in chat
    }

    func didMessageDeletedFromBroadcast(update: LBBroadcastMessagesDeletedData) {
        // Called when a message is deleted from chat
    }

    func didBroadcastProductFeaturedUnfeatured(update: LBProductsFeaturedUnfeaturedData) {
        // Called when a product is spotlighted or removed from spotlight.
    }

}
```


