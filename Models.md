### LBBroadcast

Broadcast Object. Properties and methods

#### Properties

| Name | Type | Description |
| ----- | ----- | ----- |
| id | `String` | Id of the broadcast |
| title | `String` | Title of the broadcast |
| description | `String` | Description of the broadcast |
| conversationId | `String` | Conversation Id associated with this broadcast |
| createdAt | `Date` | Date in ISO Format at which broadcast was created |
| startTime | `Date` | Start time of Broadcast in ISO format |
| endTime | `Date` | End time of Broadcast in ISO Format |
| actualStartTime | `Date` | Actual Time at which host started the broadcast |
| actualEndTime | `Date` | Actual time at which host ends the broadcast |
| maxWatchersTime | `Date` | Time at which maximum audience was watching the broadcast |
| statusFlag | `Int` | Status Flag of broadcast. 0 for completed, 1 for Live and 2 for upcoming |
| duration | `Int` | Total Duration of the broadcast. This property will have value only for completed broadcasts |
| watchersCount | `Int` | Watchers count at a time when broadcast is live |
| maxWatchersCount | `Int` | Maximum watchers count for broadcast. Access this property once a broadcast is ended. |
| viewersCount | `Int` | Unique audience count at a given time |
