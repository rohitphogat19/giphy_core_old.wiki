Preview screen is used to display information about Broadcast. Before proceeding please have a look at `LBBroadcast` object's properties and methods

#### Properties

| Name | Type | Description |
| ---- | ---- | ---- |
| id | `String?` | Unique id of the broadcast. |
| title | `String?` | Title of the Broadcast. |
| description | `String?` | Description of the Broadcast. |
| conversationId | `String?` | Conversation Id associated with broadcast to load and send chat Messages. |
| ownerId | `String?` | User id of the user, who created the broadcast. |
| bannerImageUrl | `URL?` | Banner Image Url. |
| bannerVideoUrl | `URL?` | Banner Video Url. |
| recordingUrl | `URL?` | Recording URL for the completed broadcast. Value will be nil for live and upcoming broadcasts. |
| reactionsCountInfo | `[String : Int]?` | Reactions Count info for the broadcast. For e.g ["heart": 10, "angry": 2, "like": "50"]. |
| isAnonymousAllowedToWatch | `Bool` | Wether Anonymous user is allowed to watch the broadcast or not. |
| isGuestUserAllowedToChat | `Bool` | Wether Guest User is allowed to chat or not. |
| createdAt | `Date?` | Broadcast Creation time. |
| updatedAt | `Date?` | Broadcast Last Updation time. |
| startTime | `Date?` | Broadcast Start Time. |
| endTime | `Date?` | Broadcast End Time. |
| actualStartTime | `Date?` | Actual Start time at which Host started the Broadcast. Value will be nil for upcoming broadcast. |
| actualEndTime | `Date?` |  Actual End time at which Host ended the Broadcast. Value will be nil for upcoming and live broadcast. |
| maxWatchersTime | `Date?` |  Time at which maximum audience was watching broadcast. `nil` for upcoming broadcasts. |
| statusFlag | `Int?` | Status flag of broadcast to indicate Broadcast current status. 0 for completed, 1 for live and 2 for upcoming. |
| duration | `Int?` | Duration of a completed broadcast. Value will be nil for upcoming and live broadcasts. |
| watchersCount | `Int?` | Number of watchers at a given time. |
| maxWatchersCount | `Int?` | Maximum Number of watchers during whole broadcast. |
| viewersCount | `Int?` | Unique Number of views. |
| isRecordingAllowed | `Bool?` | Is recording enabled for this broadcast. | 
| status | `LBBroadcastStatus?` | Current Status of the broadcast. Possible values are `.live`, `.completed`, `.upcoming`. |
| hosts | `[LBHost]?` | Hosts Info. Click here to see `LBHost` object info. |
| products | `[LBProduct]?` | Products associated with broadcast. Click here to see `LBProduct` object info. |
