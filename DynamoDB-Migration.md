# Current Solution
We currently use MongoDB


# Why DynamoDB?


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

If we examine an entry in our MongoDB database, we can see an entry roughly takes up 

Similarily, to handle A2, we can create a GSI with `accountId` as PK and `timestamp` as SK.

For A3, we can create a GSI with a static partition key "ALL_REVIEWS" and `timestamp` as SK.

For A4, because DynamoDB does not support aggregation operations natively, we should have our backend perform this logic before interfacing with DynamoDB. We should create an Aggregations table that has `restaurantId` Would you say it's feasible to have another table that holds for each restaurant - its total score and number of scores so we can calculate the average score on the backend before we return it to the client? 

See below for examples of what the tables and GSIs would look like:

Reviews Table
reviewId (PK) | restaurantId | accountId | timestamp | etc attributes
-- | -- | -- | -- | --
r1 | res1 | acc1 | 2024-07-15 |  
r4 | res3 | acc1 | 2024-08-10 |  
r2 | res2 | acc2 | 2024-07-18 |  
r3 | res3 | acc3 | 2024-07-03 |  


GSI 1 (SK: restaurantID, PK: timestamp)
restaurantId | timestamp | etc
-- | -- | --
res3 | 2024-07-03 |  
res3 | 2024-08-10 |  


GSI 2 (SK: accountId, PK: timestamp)  
accountId | timestamp | etc
-- | -- | --
acc1 | 2024-07-15 |  
acc1 | 2024-08-10 |  


Aggregation Table 
restaurantId (PK) | totalScore | reviewCount | averageScore
-- | -- | -- | --
res1 | 100 | 10 | 10
res2 | 6 | 10 | 0.6

## Data duplication vs fast fetches tradeoff consideration
By having 3 GSIs our data will be duplicat4e


# Dynamo DB migration plan
Because DynamoDB deals in JSON like MongoDB, moving the raw data between the two is relatively simple.

Deprecate SSM Parameter store for MongoDB credentials.