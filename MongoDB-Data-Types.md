<html>
<body>
<!--StartFragment--><html><head></head><body>
<h2>Overview</h2>
<p>MongoDB supports various data types that enable flexible and efficient data storage. This guide explains the most commonly used data types, their characteristics, and examples to help beginners understand how to structure data properly.</p>
<h2>Data Types</h2>
<h3>1. String (<code inline="">String</code>)</h3>
<ul>
<li>Stores textual data.</li>
<li>Enclosed in double quotes.</li>
<li>Supports indexing and full-text search.</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{ "name": "Alice" }
</code></pre>
<hr>
<h3>2. Number (<code inline="">Int</code>, <code inline="">Double</code>, <code inline="">Long</code>, <code inline="">Decimal128</code>)</h3>
<p>MongoDB supports different numeric types:</p>

Type | Description
-- | --
Int32 | 32-bit integer (-2,147,483,648 to 2,147,483,647)
Int64 | 64-bit integer for larger whole numbers
Double | 64-bit floating-point number
Decimal128 | High-precision decimal, useful for financial data


<h4>Example:</h4>
<pre><code class="language-json">{ "age": 25, "price": 19.99 }
</code></pre>
<hr>
<h3>3. Boolean (<code inline="">Boolean</code>)</h3>
<ul>
<li>Stores <code inline="">true</code> or <code inline="">false</code> values.</li>
<li>Used for flags or status indicators.</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{ "isActive": true }
</code></pre>
<hr>
<h3>4. Array (<code inline="">Array</code>)</h3>
<ul>
<li>Stores multiple values in a list.</li>
<li>Elements can be of mixed data types.</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{ "skills": ["JavaScript", "Python", "MongoDB"] }
</code></pre>
<hr>
<h3>5. Object (<code inline="">Embedded Document</code>)</h3>
<ul>
<li>Stores nested key-value pairs inside a document.</li>
<li>Used for structuring related data.</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "zip": 10001
  }
}
</code></pre>
<hr>
<h3>6. ObjectId (<code inline="">ObjectId</code>)</h3>
<ul>
<li>A unique identifier for each document.</li>
<li>Automatically generated when inserting a document.</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{ "_id": ObjectId("507f1f77bcf86cd799439011") }
</code></pre>
<hr>
<h3>7. Date (<code inline="">Date</code>)</h3>
<ul>
<li>Stores date and time values.</li>
<li>Can be queried and formatted.</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{ "createdAt": ISODate("2023-03-12T12:00:00Z") }
</code></pre>
<hr>
<h3>8. Null (<code inline="">Null</code>)</h3>
<ul>
<li>Represents missing or unknown values.</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{ "deletedAt": null }
</code></pre>
<hr>
<h3>9. Binary Data (<code inline="">BinData</code>)</h3>
<ul>
<li>Stores binary data, such as images, audio, or encrypted files.</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{ "profilePic": BinData(0, "base64encodeddata") }
</code></pre>
<hr>
<h3>10. Regular Expression (<code inline="">Regex</code>)</h3>
<ul>
<li>Used for pattern matching in string searches.</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{ "name": { "$regex": "^A" } }
</code></pre>
<hr>
<h3>11. JavaScript Code (<code inline="">JavaScript</code>)</h3>
<ul>
<li>Stores JavaScript code inside documents.</li>
<li>Can be executed on the server (limited use cases).</li>
</ul>
<h4>Example:</h4>
<pre><code class="language-json">{ "script": "function() { return 'Hello World'; }" }
</code></pre>
<hr>
<h2>Summary</h2>
<p>MongoDB provides a variety of data types to store different kinds of information. Choosing the right data type improves performance and storage efficiency. Understanding these types is key to designing optimal database schemas and writing effective queries.</p>
<h3>See Also:</h3>
<ul>
<li><a href="https://chatgpt.com/c/67d0f363-c10c-800b-a0bb-f2d96dd863b5#">MongoDB Schema Design</a></li>
<li><a href="https://chatgpt.com/c/67d0f363-c10c-800b-a0bb-f2d96dd863b5#">Querying Data in MongoDB</a></li>
<li><a href="https://chatgpt.com/c/67d0f363-c10c-800b-a0bb-f2d96dd863b5#">Indexes in MongoDB</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># MongoDB Data Types: A Beginner's Wiki Guide

## Overview
MongoDB supports various data types that enable flexible and efficient data storage. This guide explains the most commonly used data types, their characteristics, and examples to help beginners understand how to structure data properly.

## Data Types

### 1. String (`String`)
- Stores textual data.
- Enclosed in double quotes.
- Supports indexing and full-text search.

#### Example:
```json
{ "name": "Alice" }
```

---

### 2. Number (`Int`, `Double`, `Long`, `Decimal128`)
MongoDB supports different numeric types:

| Type         | Description |
|-------------|-------------|
| `Int32`     | 32-bit integer (-2,147,483,648 to 2,147,483,647) |
| `Int64`     | 64-bit integer for larger whole numbers |
| `Double`    | 64-bit floating-point number |
| `Decimal128` | High-precision decimal, useful for financial data |

#### Example:
```json
{ "age": 25, "price": 19.99 }
```

---

### 3. Boolean (`Boolean`)
- Stores `true` or `false` values.
- Used for flags or status indicators.

#### Example:
```json
{ "isActive": true }
```

---

### 4. Array (`Array`)
- Stores multiple values in a list.
- Elements can be of mixed data types.

#### Example:
```json
{ "skills": ["JavaScript", "Python", "MongoDB"] }
```

---

### 5. Object (`Embedded Document`)
- Stores nested key-value pairs inside a document.
- Used for structuring related data.

#### Example:
```json
{
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "zip": 10001
  }
}
```

---

### 6. ObjectId (`ObjectId`)
- A unique identifier for each document.
- Automatically generated when inserting a document.

#### Example:
```json
{ "_id": ObjectId("507f1f77bcf86cd799439011") }
```

---

### 7. Date (`Date`)
- Stores date and time values.
- Can be queried and formatted.

#### Example:
```json
{ "createdAt": ISODate("2023-03-12T12:00:00Z") }
```

---

### 8. Null (`Null`)
- Represents missing or unknown values.

#### Example:
```json
{ "deletedAt": null }
```

---

### 9. Binary Data (`BinData`)
- Stores binary data, such as images, audio, or encrypted files.

#### Example:
```json
{ "profilePic": BinData(0, "base64encodeddata") }
```

---

### 10. Regular Expression (`Regex`)
- Used for pattern matching in string searches.

#### Example:
```json
{ "name": { "$regex": "^A" } }
```

---

### 11. JavaScript Code (`JavaScript`)
- Stores JavaScript code inside documents.
- Can be executed on the server (limited use cases).

#### Example:
```json
{ "script": "function() { return 'Hello World'; }" }
```

---

## Summary
MongoDB provides a variety of data types to store different kinds of information. Choosing the right data type improves performance and storage efficiency. Understanding these types is key to designing optimal database schemas and writing effective queries.
