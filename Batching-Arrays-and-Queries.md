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

Query batching is a high-level strategy for combining all queries performed during an execution cycle into one GraphQL operation sent to a subschema. This will combine both array-batched and single-record queries performed across GraphQL types into combined query that executes all at once.

For example, given the following queries generated during an execution cycle:

```graphql
query { products(ids: [1, 2, 5]) { name } }
query { seller(id: 7) { name } }
query { seller(id: 8) { name } }
query { buyer(id: 9) { name } }
```

All of these discrete queries get rewritten into a single operation sent to the subschema:

```graphql
query { 
  products_0: products(ids: [1, 2, 5]) { name }
  seller_0: seller(id: 7) { name }
  seller_1: seller(id: 8) { name }
  buyer_id: buyer(id: 9) { name }
}
```

This consolidation of queries has several advantages:
- For remote servers, all networking is consolidated into a single network request per execution cycle.
- For apps running a synchronous execution language, the batch operation assures all operations are received together for request-level batching optimizations.