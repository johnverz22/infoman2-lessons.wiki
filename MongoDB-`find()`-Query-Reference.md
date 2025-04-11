#### 🔸 Comparison Operators

| Operator | Description                  | Example                         |
|----------|------------------------------|----------------------------------|
| `$eq`    | Equals                       | `{ age: { $eq: 30 } }`          |
| `$ne`    | Not equal                    | `{ age: { $ne: 30 } }`          |
| `$gt`    | Greater than                 | `{ age: { $gt: 30 } }`          |
| `$gte`   | Greater than or equal        | `{ age: { $gte: 30 } }`         |
| `$lt`    | Less than                    | `{ age: { $lt: 30 } }`          |
| `$lte`   | Less than or equal           | `{ age: { $lte: 30 } }`         |
| `$in`    | In array                     | `{ age: { $in: [25, 30] } }`    |
| `$nin`   | Not in array                 | `{ age: { $nin: [25, 30] } }`   |

---

#### 🔸 Logical Operators

| Operator | Description                  | Example                                                         |
|----------|------------------------------|-----------------------------------------------------------------|
| `$and`   | Match all conditions          | `{ $and: [ { age: { $gt: 25 } }, { city: "NY" } ] }`            |
| `$or`    | Match any condition           | `{ $or: [ { age: { $lt: 20 } }, { city: "LA" } ] }`             |
| `$nor`   | Match none of the conditions  | `{ $nor: [ { age: 30 }, { city: "LA" } ] }`                     |
| `$not`   | Negates a condition           | `{ age: { $not: { $gt: 25 } } }`                                |

---

#### 🔸 Element Operators

| Operator   | Description               | Example                          |
|------------|---------------------------|----------------------------------|
| `$exists`  | Field exists              | `{ email: { $exists: true } }`  |
| `$type`    | Match data type           | `{ age: { $type: "int" } }`     |

---

#### 🔸 Array Operators

| Operator        | Description                                | Example                                                  |
|-----------------|--------------------------------------------|----------------------------------------------------------|
| Direct Match     | Match entire array                         | `{ tags: ["a", "b", "c"] }`                              |
| `$all`          | Match all values in any order              | `{ tags: { $all: ["a", "c"] } }`                         |
| `$elemMatch`    | Match element meeting multiple conditions  | `{ scores: { $elemMatch: { $gt: 80, $lt: 90 } } }`       |
| `$size`         | Match array length                         | `{ tags: { $size: 3 } }`                                 |
| Indexed Match   | Match specific index value                 | `{ "tags.0": "a" }`                                      |

---

#### 🔸 Object/Nested Fields

| Type             | Description                             | Example                                  |
|------------------|-----------------------------------------|------------------------------------------|
| Dot Notation     | Access nested fields                    | `{ "address.city": "New York" }`        |
| Full Object Match| Match entire subdocument                | `{ address: { city: "NY", zip: "10001" } }` |

---

#### 🔸 Evaluation Operators

| Operator   | Description                       | Example                                               |
|------------|-----------------------------------|-------------------------------------------------------|
| `$regex`   | Match using regular expression    | `{ name: { $regex: "^A", $options: "i" } }`          |
| `$expr`    | Use aggregation expression        | `{ $expr: { $gt: ["$spent", "$budget"] } }`          |
| `$mod`     | Modulo                            | `{ age: { $mod: [2, 0] } }`                          |

---

#### 🔸 Geospatial Operators

| Operator       | Description                     | Example                                                        |
|----------------|----------------------------------|----------------------------------------------------------------|
| `$geoWithin`   | Match within shape              | `{ location: { $geoWithin: { $centerSphere: [[lng, lat], r] } } }` |
| `$near`        | Match nearest location          | `{ location: { $near: [lng, lat] } }`                          |

---

#### 🔸 Bitwise Operators

| Operator        | Description             | Example                             |
|-----------------|-------------------------|-------------------------------------|
| `$bitsAllSet`   | All bits must be set    | `{ permissions: { $bitsAllSet: 6 } }` |
| `$bitsAnySet`   | Any bit must be set     | `{ permissions: { $bitsAnySet: 4 } }` |

---

#### 🔸 Text Search

| Operator   | Description             | Example                                           |
|------------|-------------------------|---------------------------------------------------|
| `$text`    | Full-text search        | `{ $text: { $search: "mongodb" } }`              |
| `$language`| Specify language        | `{ $text: { $search: "mongodb", $language: "en" } }` |

---

#### 🔸 Null and Missing Fields

| Query                      | Description                        |
|---------------------------|------------------------------------|
| `{ field: null }`         | Match null or missing fields       |
| `{ field: { $exists: false } }` | Only match missing fields         |