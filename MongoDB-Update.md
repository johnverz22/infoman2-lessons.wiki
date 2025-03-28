<html>
<body>
<!--StartFragment--><html><head></head><body>

<hr>
<h2><strong>1. Update Methods</strong></h2>
<h3><strong>1.1 <code inline="">updateOne()</code></strong> – Update <strong>one</strong> matching document</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $set: { active_years: 55 } })
</code></pre>
<h3><strong>1.2 <code inline="">updateMany()</code></strong> – Update <strong>all</strong> matching documents</h3>
<pre><code class="language-js">db.photographers.updateMany({ country: "USA" }, { $set: { genre: "Documentary" } })
</code></pre>
<h3><strong>1.3 <code inline="">replaceOne()</code></strong> – Replace an entire document</h3>
<pre><code class="language-js">db.photographers.replaceOne(
    { name: "Ansel Adams" },
    { name: "Ansel Adams", genre: "Nature", country: "USA", active_years: 60 }
)
</code></pre>
<hr>
<h2><strong>2. Update Operators</strong></h2>
<h3><strong>2.1 <code inline="">$set</code></strong> – Modify a field’s value</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $set: { active_years: 60 } })
</code></pre>
<h3><strong>2.2 <code inline="">$unset</code></strong> – Remove a field</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $unset: { genre: "" } })
</code></pre>
<h3><strong>2.3 <code inline="">$inc</code></strong> – Increment a number</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $inc: { active_years: 5 } })
</code></pre>
<h3><strong>2.4 <code inline="">$mul</code></strong> – Multiply a number</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $mul: { active_years: 2 } })
</code></pre>
<h3><strong>2.5 <code inline="">$rename</code></strong> – Rename a field</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $rename: { active_years: "years_active" } })
</code></pre>
<h3><strong>2.6 <code inline="">$min</code> / <code inline="">$max</code></strong> – Set a minimum or maximum value</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $min: { active_years: 30 } })
</code></pre>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $max: { active_years: 70 } })
</code></pre>
<hr>
<h2><strong>3. Updating Arrays</strong></h2>
<h3><strong>3.1 <code inline="">$push</code></strong> – Add an element to an array</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $push: { awards: "Pulitzer Prize" } })
</code></pre>
<h3><strong>3.2 <code inline="">$pull</code></strong> – Remove an element from an array</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $pull: { awards: "Pulitzer Prize" } })
</code></pre>
<h3><strong>3.3 <code inline="">$addToSet</code></strong> – Add an element only if it doesn’t exist</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $addToSet: { awards: "Lifetime Achievement Award" } })
</code></pre>
<h3><strong>3.4 <code inline="">$pop</code></strong> – Remove first (<code inline="">-1</code>) or last (<code inline="">1</code>) element</h3>
<pre><code class="language-js">db.photographers.updateOne({ name: "Ansel Adams" }, { $pop: { awards: 1 } })
</code></pre>
<h3><strong>3.5 <code inline="">$each</code> with <code inline="">$push</code></strong> – Add multiple elements</h3>
<pre><code class="language-js">db.photographers.updateOne(
    { name: "Ansel Adams" },
    { $push: { awards: { $each: ["Award1", "Award2"] } } }
)
</code></pre>
<hr>
<h2><strong>4. Upsert (Update + Insert)</strong></h2>
<p>If no document matches, a new one is inserted.</p>
<pre><code class="language-js">db.photographers.updateOne(
    { name: "New Photographer" },
    { $set: { genre: "Portrait", country: "Canada" } },
    { upsert: true }
)
</code></pre>
<hr>
<h1><strong>Summary Table</strong></h1>

Operator | Description
-- | --
$set | Update or add a field
$unset | Remove a field
$inc | Increment a number
$mul | Multiply a number
$rename | Rename a field
$min | Set minimum value
$max | Set maximum value
$push | Add element to array
$pull | Remove element from array
$addToSet | Add element if not present
$pop | Remove first or last element
$each | Add multiple elements
upsert | Insert if not found


<hr>
<h1><strong>Final Notes</strong></h1>
<ul>
<li>
<p>Use <code inline="">updateOne()</code> for single updates, <code inline="">updateMany()</code> for multiple.</p>
</li>
<li>
<p>Use <code inline="">$set</code> to modify fields, <code inline="">$inc</code> to increment.</p>
</li>
<li>
<p>Use array operators (<code inline="">$push</code>, <code inline="">$pull</code>, <code inline="">$addToSet</code>) for handling lists.</p>
</li>
</ul>
<p>This guide will help you <strong>update MongoDB documents efficiently</strong> using <code inline="">mongosh</code>. 🚀</p></body></html><!--EndFragment-->
</body>
</html>