If you want to create your own UI screens, please take reference of these methods

### Getting Broadcasts Lists

To get Broadcasts lists, create a `LBBroadCastsListQueryBuilder` object and assign query params to get broadcasts from database according to your requirements. If you don't assign any Params then you will get default results from API Request.

`LBBroadCastsListQueryBuilder` Variables
```swift

// Specifies string array of broadcast IDs to retrieve.
public var ids: [String]?

// Specifies status of Broadcasts to retrieve. Possible values are .upcoming, .live and .completed
public var status: LBBroadcastStatus?

// Specifies the maximum number of results to return.
public var limit: Int?

//Specifies the number of results you want to skip from the beginning. (Useful in Pagination)
public var skip: Int?

// Specifies the sorting criteria on the basis of broadcast creation date for the returned results. Allowed values are .ASC and .DESC.
public var sort: LBBroadCastListSortOrder?

// Filter broadcasts on the basis of recorded video. true to include only those broadcasts who have recorded video. false to include only those broadcasts who have no recorded video. nil will include both
public var recording: Bool?

```

**Request Example**
```swift

//Live Broadcasts List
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


// Upcoming Broadcasts List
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


// Past Broadcasts List
var queryBuilder = LBBroadCastsListQueryBuilder()
queryBuilder.limit = 30
queryBuilder.skip = 0
queryBuilder.status = .completed
queryBuilder.sort = .DESC
queryBuilder.recording = true 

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