# Current Solution
We currently use MongoDB


# Why DynamoDB?

# Terminology
PK = Partition Key
SK = Sort Key
GSI = Global Secondary Index

# Dynamo DB structuring in relation to our current schema

The original schema for an entry in the Review table is: 
```
@Document("review")
@Data
public class Review {
    @Id
    private final String reviewId;

    @NonNull
    private final String restaurantId;

    @NonNull
    private final Double score;

    @NonNull
    private final String title;

    @NonNull
    private final String body;

    private final String isoDateTime;

    private final String accountId;

    private final PublicUserMetadata userMetadata;
}
```

We want to make these queries against the table:
1. Get all reviews for a given `restaurantId`
2. Get all reviews for a given `accountId`
3. Get n recent reviews
4. Get average score.

## Solution 1
To handle 1, we can create a GSI with restaurantID as PK. This will allow us to filter the existing data via just the restaurant ID since the original table is constructed in a way to make `reviewId` unique.  We should also have `timestamp` as SK because we need to have the data returned to us in chronological order which is not guaranteed by the base table. One last consideration is that we should have `ProjectionType: ALL` for the GSI. This allows us to have all the attributes accessible so we don't need to query the base table for the information again. While this causes the attributes to be duplicated, this is the tradeoff between another DB query and duplicating the data. [According to the DynamoDB guidelines](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-indexes-general.html#bp-indexes-general-projections), an index entry is 200 bytes, so us projecting the full set of attributes on our GSI may incur additional cost if above 1 KB.
> Consider projecting fewer attributes to minimize the size of items written to the index. However, this only applies if the size of projected attributes would otherwise be larger than a single write capacity unit (1 KB). For example, if the size of an index entry is only 200 bytes, DynamoDB rounds this up to 1 KB. In other words, as long as the index items are small, you can project more attributes at no extra cost.

If we examine an entry in our MongoDB database, we can see an entry roughly takes up anywhere from ~365-500 bytes but that's because the reviews are mostly short at the moment. We can probably expect this to exceed 1 KB per entry in the future.

Similarily, to handle A2, we can create a GSI with `accountId` as PK and `timestamp` as SK.

For A3, we can create a GSI with a static partition key "ALL_REVIEWS" and `timestamp` as SK.

For A4, because DynamoDB does not support aggregation operations natively, we should have our backend perform this logic before interfacing with DynamoDB. We should create an Aggregations table that has `restaurantId` as PK. This aggregations table will have the total number of reviews as well as the total score which will be written to in the same operation that adds a review. We can also include the average score field for convenience so it doesn't need to be computed every time we pull the data.

One consideration is to ensure that operations to reviews table also update the aggregations table meaning that it's important to consider atomicity. We can utilize DynamoDB Transactions (TransactWriteItems) which guarantees atomicity at the cost of being slower and more expensive than individual writes which seems worth in this case since we don't want data to desync.

See below for examples of what the tables and GSIs would look like:

These are our current use cases as well as a quick writeup on what GSI + query we would use for sanity check:
1. Get all reviews for a given `restaurantId` in descending time order + Get average score for the restaurant
    - For Reviews: Use GSI2 with 
    ```
    {
      "TableName": "RankingsTable",
      "IndexName": "GSI2",
      "KeyConditionExpression": "restaurantId = <restaurantId>",
      "ExpressionAttributeValues": {
        "<restaurantId>": { "S": "res1" }
      },
      "ScanIndexForward": false
    }
    ```
    - For Aggregate use main table with
    ```
    {
      "TableName": "RankingsTable",
      "Key": {
        "restaurantId": { "S": "res1" },
        "type": { "S": "AGGREGATE" }
      }
    }
    ```
2. Get all reviews for a given `accountId` in descending time order
    - Use GSI1 with
    ```
    {
      "TableName": "RankingsTable",
      "IndexName": "GSI1",
      "KeyConditionExpression": "accountId = <accountId>",
      "ExpressionAttributeValues": {
        "<accountId>": { "S": "acc123" }
      },
      "ScanIndexForward": false
    }
    ```
3. Get n recent reviews in descending time order
    - Use GSI3 with
    ```
    {
      "TableName": "RankingsTable",
      "IndexName": "GSI3",
      "KeyConditionExpression": "staticPK = :all",
      "ExpressionAttributeValues": {
        ":all": { "S": "ALL_REVIEWS" }
      },
      "ScanIndexForward": false,
      "Limit": 10
    }
    ```
4. Get average score for n restaurants
    - Use main table
    ```
    {
      "RequestItems": {
        "RankingsTable": {
          "Keys": [
            { "restaurantId": { "S": "res1" }, "type": { "S": "AGGREGATE" } },
            { "restaurantId": { "S": "res2" }, "type": { "S": "AGGREGATE" } },
            { "restaurantId": { "S": "res3" }, "type": { "S": "AGGREGATE" } },
            ...
          ]
        }
      }
    }
    ```

**Rankings Table**
restaurantId (PK) | type (SK) | accountId | timestamp | username | totalScore | reviewCount | averageScore | etc attributes
-- | -- | -- | -- | -- | -- | -- | -- | --
res1 | REVIEW#acc1 | acc1 | 2024-07-15 | user1 | | | | 
res3 | REVIEW#acc1 | acc1 | 2024-08-10 | user1 | | | |
res2 | REVIEW#acc2 | acc2 | 2024-07-18 | user2 | | | |
res3 | REVIEW#acc3 | acc3 | 2024-07-03 | user3 | | | | 
res1 | AGGREGATE | | AGGREGATE | | 100 | 10 | 10
res2 | AGGREGATE | | AGGREGATE | | 6 | 10 | 0.6

**User Table**


entityID (PK) | | type
restaurant_id  | | "RESTAURANT"
review_id | | "REVIEW"


**GSI 1 - reviews for account** (PK: accountId, SK: timestamp)  
accountId | timestamp | etc
-- | -- | --
acc1 | 2024-07-15 |  
acc1 | 2024-08-10 |  

**GSI 2 - reviews for restaurant in descending time order** (PK: restaurant_id SK: timestamp)
restaurant_id| timestamp | etc
-- | -- | --
res1 | 2024-07-15 |  
res2 | 2024-08-10 | 

**GSI 3 - recent reviews** (PK: "ALL_REVIEWS", SK: timestamp)
type | review_id | timestamp | etc
-- | -- | -- | --
"REVIEW" | r1 | 2024-07-15 |  
"REVIEW" | r4 | 2024-08-10 |

**Aggregation Table** (remove this)
restaurantId (PK) | totalScore | reviewCount | averageScore
-- | -- | -- | --
res1 | 100 | 10 | 10
res2 | 6 | 10 | 0.6

## Solution 2
Use GSIs with minimum attributes and query the base table again for the full reviews.

The tables and GSIs would look more like

**Reviews Table**
restaurantId (PK) | accountId (SK) | timestamp | etc attributes
-- | -- | -- | -- | --
res1 | acc1 | 2024-07-15 |  
res3 | acc1 | 2024-08-10 |  
res2 | acc2 | 2024-07-18 |  
res3 | acc3 | 2024-07-03 |  


**GSI 2 - reviews for account** (SK: accountId, PK: timestamp)  
accountId | timestamp
-- | --
acc1 | 2024-07-15
acc1 | 2024-08-10

**GSI 3 - recent reviews** (SK: "ALL_REVIEWS", PK: timestamp)

gsi_pk | review_id | timestamp
-- | -- | --
"ALL_REVIEWS" | r1 | 2024-07-15
"ALL_REVIEWS" | r4 | 2024-08-10

**Aggregation Table **
restaurantId (PK) | totalScore | reviewCount | averageScore
-- | -- | -- | --
res1 | 100 | 10 | 10
res2 | 6 | 10 | 0.6

## Solution Analysis
We're trying to balance data duplication and fetches speed and cost. 

Let's assume the following for the math below:
1. A row in the reviews table takes up ~2 KB for the full row
2. If we use the `INCLUDE` projection to only include the most basic attributes we can assume it takes ~0.2 KB 

### Storage
By having 3 GSIs our data will be duplicated a total of 3 times. We will read more than we write, so having the data easily accessible and reducing the amount of reads to the table may be preferable. However, this comes at a cost since we will also need to store 3x data, assuming review data takes ~2 KB, having 5 million reviews would result in around 10 GB which if we have 2 GSIs would be 30 GB. DynamoDB's free tier offers 25 GB for free so this is feasible even with the free tier in the near short term. Since we can always delete our GSI with projection type ALL and create a new one with limited scope later if we see ourselves approaching the limit. Another consideration is if we aggregate ~5 million reviews we probably would have other funding considerations other than our DB and also probably would have enough funds to justify keeping this for fast reads.

### Read/Write
[Write Capacity Units (WCUs) and Read Capacity Units (RCUs)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html) are used to track workload on a table and the pricing is specified [here](https://aws.amazon.com/dynamodb/pricing/on-demand/). We're assuming we're using on demand pricing vs provisioned capacity since we don't have regular traffic for now.
Every GSI write counts as a separate write meaning that if we have 2 KB row size we will write 6 KB each time to all GSIs. For around 100k writes per month and 1M reads the math is:

From DynamoDB pricing: `0.625 per million write request units` - with each WRU being up to 1 KB, we would need 600K WRUs if we use `ALL` or 100K WRUs if we use `INCLUDE` 


Projection Type | Monthly GSI Write Cost
-- | --
ALL (2 KB) | ~$0.75 (600K WRU * $1.25/million writes)
INCLUDE (0.2 KB) | ~$0.12 (100k WRU * $1.25/million writes)

And for reads:

`ALL` - 1 query to read everything
`INCLUDE` - 2 queries, 1 to read the key we need and another to query the actual data so 2x reads

with 1 million read queries and each consistent read being up to 4KB we will need 1M RCUs per month for `ALL` and 2M for `INCLUDE`.

From DynamoDB pricing: `$0.125 per million read request units`

Projection Type | Monthly GSI Read Cost
-- | --
ALL (2 KB) | ~$0.12 (1M * 0.125/million reads)
INCLUDE (0.2 KB) | ~$0.25 (2M * $0.125/million reads)

### Conclusion
All in all it doesn't seem to make a big difference for several millions of lines of data, the difference here is around half a dollar. With this in mind, it makes sense to start off with the ALL GSI for faster reads without having to query the database multiple times for the data we need even if this means that data is duplicated. We can then scale it down in the future if it becomes an issue by recreating the GSIs with only core attributes included.

# Dynamo DB migration plan
- Create DynamoDB using teraform in FryRankInfra and create an IAM role for lambda to assume with proper permissions.
- For migrating the data between the two: There are some key differences such as how DYNAMODB has specific data types whereas MongoDB uses BSON. We might be able to make some custom scripts to do this.
- Change FryRank Lambda code to call the new DB using a DynamoDB library
- Deprecate SSM Parameter store for MongoDB credentials.
- Deprecate MongoDB once FryRank stage and prod have been migrated to AWS.



NOTES: 
- Look to get a single table design to reduce reads.