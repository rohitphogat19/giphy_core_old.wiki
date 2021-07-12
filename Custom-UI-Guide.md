We have includes all features in our Prebuilt SDK. Still you wants to create your Custom UI follow this guide for all features description.

### Broadcast List Screen

`LBBroadCastsListQueryBuilder` is used to create params to filter broadcasts from database.

**LBBroadCastsListQueryBuilder** variables
| Name | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| ids | `[String]` | No | Specifies string array of broadcast IDs to retrieve. |
| status | `LBBroadcastStatus` | No | Specifies status of Broadcasts to retrieve. Possible values are `.upcoming`, `.live`, `.completed` |
| limit | `Int` | No | Specifies the number of results to return. | 
| skip | `Int` | No | Specifies the number of results you want to skip from the beginning. (Useful in Pagination) |
| sort | `LBBroadCastListSortOrder` | No | Specifies the sorting criteria on the basis of broadcast creation date for the returned results. Allowed values are .ASC and .DESC. |

#### Live Broadcasts List
To load lists of broadcasts whose status is `.live`, you can use below code.

```swift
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
    // Use Lists of Broadcasts to update your `UITableView` or `UICollectionView`
})
```

#### Upcoming Broadcasts List
To load lists of broadcasts whose status is `.upcoming`, you can use below code.

```swift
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
    // Use Lists of Broadcasts to update your `UITableView` or `UICollectionView`
})
```

#### Past Broadcasts List
To load lists of broadcasts whose status is `.completed`, you can use below code.

```swift
var queryBuilder = LBBroadCastsListQueryBuilder()
queryBuilder.limit = 30
queryBuilder.skip = 0
queryBuilder.status = .completed
queryBuilder.sort = .DESC
queryBuilder.recording = true // true to include only those broadcasts who have recorded video. false to include only those broadcasts who have no recorded video. nil will include both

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




