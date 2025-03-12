<html>
<body>
<!--StartFragment--><html><head></head><body>
<p>MongoDB stores data in a flexible, document-based format using JSON-like structures. Querying data in MongoDB involves using filters, operators, and options to retrieve relevant documents efficiently. This guide covers the basics of querying with field filters, comparison operators, logical operators, projection selection, and methods for sorting, limiting, and skipping results.</p>
<h2>1. Basic Queries with Field Filters</h2>
<p>MongoDB queries use the <code inline="">find()</code> method to retrieve documents from a collection.</p>
<h3>Syntax:</h3>
<pre><code class="language-javascript"> db.collection.find({ field: value })
</code></pre>
<h3>Example:</h3>
<p>Consider a <code inline="">students</code> collection with the following documents:</p>
<pre><code class="language-json">[
  { "name": "Alice", "age": 22, "grade": "A" },
  { "name": "Bob", "age": 24, "grade": "B" },
  { "name": "Charlie", "age": 23, "grade": "A" }
]
</code></pre>
<p>To find all students with grade "A":</p>
<pre><code class="language-javascript">db.students.find({ grade: "A" })
</code></pre>
<h2>2. Using Comparison Operators</h2>
<p>MongoDB provides comparison operators for more flexible queries.</p>
<h3>Common Comparison Operators:</h3>

Operator | Description
-- | --
$eq | Matches values equal to a specified value
$ne | Matches values not equal to a specified value
$gt | Matches values greater than a specified value
$lt | Matches values less than a specified value
$gte | Matches values greater than or equal to a specified value
$lte | Matches values less than or equal to a specified value
$in | Matches values in a specified array
$nin | Matches values not in a specified array


<h3>Examples:</h3>
<ul>
<li>Find students who are older than 22 and have grade "A":</li>
</ul>
<pre><code class="language-javascript">db.students.find({ $and: [ { age: { $gt: 22 } }, { grade: "A" } ] })
</code></pre>
<ul>
<li>Find students who are either older than 22 or have grade "B":</li>
</ul>
<pre><code class="language-javascript">db.students.find({ $or: [ { age: { $gt: 22 } }, { grade: "B" } ] })
</code></pre>
<ul>
<li>Find students who are not 22 years old:</li>
</ul>
<pre><code class="language-javascript">db.students.find({ age: { $not: { $eq: 22 } } })
</code></pre>
<h2>4. Projection Selection</h2>
<p>Projection allows selecting specific fields to return in the query result.</p>
<h3>Syntax:</h3>
<pre><code class="language-javascript">db.collection.find({ query }, { field1: 1, field2: 1, _id: 0 })
</code></pre>
<ul>
<li><code inline="">1</code> includes the field in the result.</li>
<li><code inline="">0</code> excludes the field (except <code inline="">_id</code>, which must be explicitly excluded if not needed).</li>
</ul>
<h3>Example:</h3>
<p>Return only the <code inline="">name</code> and <code inline="">grade</code> fields, excluding <code inline="">_id</code>:</p>
<pre><code class="language-javascript">db.students.find({}, { name: 1, grade: 1, _id: 0 })
</code></pre>
<h2>5. Sorting, Limiting, and Skipping Results</h2>
<p>To refine query results, MongoDB provides options to sort, limit, and skip records.</p>
<h3>Sorting Results</h3>
<p>The <code inline="">sort()</code> method orders documents in ascending (<code inline="">1</code>) or descending (<code inline="">-1</code>) order.</p>
<h4>Example:</h4>
<p>Sort students by age in descending order:</p>
<pre><code class="language-javascript">db.students.find().sort({ age: -1 })
</code></pre>
<h3>Limiting Results</h3>
<p>The <code inline="">limit()</code> method restricts the number of documents returned.</p>
<h4>Example:</h4>
<p>Retrieve only the first 2 students:</p>
<pre><code class="language-javascript">db.students.find().limit(2)
</code></pre>
<h3>Skipping Results</h3>
<p>The <code inline="">skip()</code> method offsets the results by a given number of documents.</p>
<h4>Example:</h4>
<p>Skip the first student and return the rest:</p>
<pre><code class="language-javascript">db.students.find().skip(1)
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>