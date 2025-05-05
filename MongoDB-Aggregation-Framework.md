## What Is Aggregation?
Aggregation processes data records and returns computed results. It's like using SQL's `GROUP BY`, `JOIN`, and aggregate functions.

## Why Use Aggregation?
* Summarize large datasets
* Transform documents
* Join collections
* Filter and group results

## Basic Structure
An aggregation pipeline is an array of **stages**.
Each stage performs an operation on the input documents and passes the result to the next stage.

```js
db.collection.aggregate([
  { stage1 },
  { stage2 },
  ...
])
```

## Common Stages

### 1. `$match`
Filters documents (like `find`).

```js
{ $match: { status: "active" } }
```

### 2. `$project`
Selects specific fields or adds new ones.

```js
{ $project: { name: 1, email: 1, isAdult: { $gte: ["$age", 18] } } }
```

### 3. `$group`
Groups by a field and applies aggregation functions.

```js
{ 
  $group: {
    _id: "$status",
    total: { $sum: 1 }
  }
}
```

### 4. `$sort`
Sorts documents.

```js
{ $sort: { createdAt: -1 } } // descending
```

### 5. `$limit` and `$skip`
Limits or skips number of documents.

```js
{ $limit: 10 }
{ $skip: 5 }
```

## Aggregation Examples

### Count documents by status
```js
db.users.aggregate([
  { $group: { _id: "$status", count: { $sum: 1 } } }
])
```

### Get average age
```js
db.users.aggregate([
  { $group: { _id: null, averageAge: { $avg: "$age" } } }
])
```

### Filter, project, and sort
```js
db.products.aggregate([
  { $match: { price: { $gte: 50 } } },
  { $project: { name: 1, price: 1 } },
  { $sort: { price: 1 } }
])
```

## Advanced: Working With Arrays

### `$unwind`
Breaks apart arrays to separate documents.

```js
{ $unwind: "$tags" }
```

### Count how many times each tag appears
```js
db.articles.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
])
```

## Advanced: Joining Collections

### `$lookup`
Performs a left outer join with another collection.

```js
db.orders.aggregate([
  {
    $lookup: {
      from: "customers",         // foreign collection
      localField: "customerId",  // field in orders
      foreignField: "_id",       // field in customers
      as: "customerInfo"
    }
  }
])
```

### Access joined fields
```js
{ $unwind: "$customerInfo" }

{ $project: { 
    orderId: 1,
    customerName: "$customerInfo.name"
  }
}
```

## Real-World Example: Users and Posts

### Goal: List users with post counts
```js
db.users.aggregate([
  {
    $lookup: {
      from: "posts",
      localField: "_id",
      foreignField: "userId",
      as: "userPosts"
    }
  },
  {
    $project: {
      name: 1,
      email: 1,
      postCount: { $size: "$userPosts" }
    }
  }
])
```

## Tips
* Each stage only sees what the previous stage outputs.
* Use `$match` early to reduce data size.
* Always use indexes when possible with `$match` and `$sort`.

## Useful Operators

| Operator | Purpose |
|----------|---------|
| `$sum` | Total |
| `$avg` | Average |
| `$min` | Minimum |
| `$max` | Maximum |
| `$push` | Collect values into an array |
| `$addToSet` | Collect unique values |
| `$first` / `$last` | First/last document in a group |
