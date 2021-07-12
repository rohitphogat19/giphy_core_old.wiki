### Get Broadcasts List

Retrieves Broadcast List

**Function**
```swift
public static func getBroadcasts(queryBuilder: LBBroadCastsListQueryBuilder, completion: @escaping (_ broadcasts: [LBBroadcast]?, _ error: LBApiError?) -> Void)
```

**Function Params**
| Name | Type | Required | Description |
| ---- | ---- | ---- | ---- |
|queryBuilder | `LBBroadCastsListQueryBuilder` | Yes | Query Builder to generate parameters to call Api |

**LBBroadCastsListQueryBuilder** variables
| Name | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| ids | `[String]` | No | Specifies string array of broadcast IDs to retrieve. |
| status | `LBBroadcastStatus` | No | Specifies status of Broadcasts to retrieve. Possible values are `.upcoming`, `.live`, `.completed` |
| limit | `Int` | No | Specifies the number of results to return. | 
| skip | `Int` | No | Specifies the number of results you want to skip from the beginning. (Useful in Pagination) |
| sort | `LBBroadCastListSortOrder` | No | Specifies the sorting criteria on the basis of broadcast creation date for the returned results. Allowed values are .ASC and .DESC. |

**Request Example**
```swift
// Live Broadcasts
var queryBuilder = LBBroadCastsListQueryBuilder()
queryBuilder.limit = 30
queryBuilder.skip = 0
queryBuilder.status = .live
queryBuilder.sort = .DESC

LiveBroadcast.getBroadcasts(queryBuilder: queryBuilder, completion: {[weak self](broadcasts,error) in
    guard error == nil else {
        print(error?.errorCode ?? "")
        print(error?.errorMessage ?? "")
        print(error?.statusCode ?? 500)
        return
    }
    // Use Lists of Broadcasts
})

// Upcoming Broadcasts
var queryBuilder = LBBroadCastsListQueryBuilder()
queryBuilder.limit = 30
queryBuilder.skip = 0
queryBuilder.status = .upcoming
queryBuilder.sort = .ASC

LiveBroadcast.getBroadcasts(queryBuilder: queryBuilder, completion: {[weak self](broadcasts,error) in
    guard error == nil else {
        print(error?.errorCode ?? "")
        print(error?.errorMessage ?? "")
        print(error?.statusCode ?? 500)
        return
    }
    // Use Lists of Broadcasts
})

// Past Broadcasts
var queryBuilder = LBBroadCastsListQueryBuilder()
queryBuilder.limit = 30
queryBuilder.skip = 0
queryBuilder.status = .completed
queryBuilder.sort = .DESC

LiveBroadcast.getBroadcasts(queryBuilder: queryBuilder, completion: {[weak self](broadcasts,error) in
    guard error == nil else {
        print(error?.errorCode ?? "")
        print(error?.errorMessage ?? "")
        print(error?.statusCode ?? 500)
        return
    }
    // Use Lists of Broadcasts
})

```

**Completion Handler**
* `broadcasts`: `[LBBroadcast]` array if successful api call else nil
* `error`: `LBApiError` object for failed api else nil


### Get Broadcast with id

Retrieves information about a broadcast.

**Function**

```swift
public static func getBroadcast(with id: String, completion: @escaping (_ broadcast: LBBroadcast?, _ error: LBApiError?) -> Void)
```

**Function Parameters**
| Name | Type | Required | Description | 
| ---- | ---- | ---- | ---- |
| id | `String` | Yes | The unique ID of the broadcast. |

**Request Example**
```swift
let broadcastId = "354df6f1-e2fc-11eb-ba07-791f5f0cd584"
LiveBroadcast.getBroadcast(with: broadcastId, completion: {[weak self](broadcast,error) in
    guard let strongSelf = self else {
        print(error?.errorCode ?? "")
        print(error?.errorMessage ?? "")
        print(error?.statusCode ?? 500)
        return
    }
// Use Broadcast Object
})
```

**Completion Handler**
* `broadcast`: `LBBroadcast` Object for successful API Call else nil
* `error`: `LBApiError` objcet for failed API call else nil


### Create a guest User

Create a guest user to send Chat messages and reactions in a public broadcast

**Function**
```swift
public static func createGuestUser(displayName: String, completion: @escaping (_ user: LBUser?, _ error: LBApiError?) -> Void)
```

**Function Parameters**
| Name | Type | Required | Description | 
| ---- | ---- | ---- | ---- |
| displayName | `String` | Yes | Display Name for the guest User. |

**Request Example**
```swift
let guestUserName = "James Junior"
LiveBroadcast.createGuestUser(displayName: guestUserName, completion: {[weak self](user,error) in
    guard error == nil else {
        print(error?.errorCode ?? "")
        print(error?.errorMessage ?? "")
        print(error?.statusCode ?? 500)
        return
    }
    // Use Guest User Object
})
```

**Completion Handler**
* `user`: `LBUser` object for successful API Call else nil
* `error`: `LBApiError` object for failed API Call else nil
