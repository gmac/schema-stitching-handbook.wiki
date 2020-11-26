## What is Array Batching?

It's quite common for stitching to fetch supporting data for each record in an array. Given `[1, 2, 5]` as an array of record IDs, we _could_ query a subschema for each of those records individually:

```graphql
# product(id: Int!): Product

query { product(id: 1) { name } }
query { product(id: 2) { name } }
query { product(id: 5) { name } }
```

However, this is pretty inefficient (yes, this is absolutely an N+1 query). Each query must be delegated, resolved, and call the database individually. This would be significantly more efficient to resolve all of these records at once using an array service:

```graphql
# products(ids: [Int!]!): [Product]!

query { products(ids: [1, 2, 5]) { name } }
```

That, in a nutshell, is array batching. Rather than performing a delegation for each record in a list, we'd prefer to perform one delegation _total_ on behalf of the entire list.

## What is Query Batching?

tktk