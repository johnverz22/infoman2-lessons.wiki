<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here’s a <strong>beginner-friendly MongoDB Updating Guide (Wiki-Style)</strong> covering all update operations.</p>
<hr>
<ul>
<li>
<p>Change specific fields</p>
</li>
<li>
<p>Increment values</p>
</li>
<li>
<p>Add or remove elements from arrays</p>
</li>
<li>
<p>Rename fields</p>
</li>
<li>
<p>Replace entire documents</p>
</li>
</ul>
<hr>
<h2><strong>1. Update Methods</strong></h2>
<h3><strong>1.1 <code inline="">updateOne()</code></strong></h3>
<p>Updates <strong>only the first</strong> matching document.</p>
<pre><code class="language-json">db.collection.updateOne({ filter }, { update })
</code></pre>
<p>Example:</p>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$set' =&gt; ['active_years' =&gt; 55]]
);
</code></pre>
<hr>
<h3><strong>1.2 <code inline="">updateMany()</code></strong></h3>
<p>Updates <strong>all</strong> matching documents.</p>
<pre><code class="language-json">db.collection.updateMany({ filter }, { update })
</code></pre>
<p>Example:</p>
<pre><code class="language-php">$collection-&gt;updateMany(
    ['country' =&gt; 'USA'], 
    ['$set' =&gt; ['genre' =&gt; 'Documentary']]
);
</code></pre>
<hr>
<h3><strong>1.3 <code inline="">replaceOne()</code></strong></h3>
<p>Replaces the entire document (except <code inline="">_id</code>).</p>
<pre><code class="language-json">db.collection.replaceOne({ filter }, { newDocument })
</code></pre>
<p>Example:</p>
<pre><code class="language-php">$collection-&gt;replaceOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['name' =&gt; 'Ansel Adams', 'genre' =&gt; 'Nature', 'country' =&gt; 'USA', 'active_years' =&gt; 60]
);
</code></pre>
<hr>
<h2><strong>2. Update Operators</strong></h2>
<p>MongoDB provides special <strong>update operators</strong> to modify fields.</p>
<h3><strong>2.1 <code inline="">$set</code></strong> - Modify a field’s value</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$set' =&gt; ['active_years' =&gt; 60]]
);
</code></pre>
<hr>
<h3><strong>2.2 <code inline="">$unset</code></strong> - Remove a field</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$unset' =&gt; ['genre' =&gt; ""]]
);
</code></pre>
<hr>
<h3><strong>2.3 <code inline="">$inc</code></strong> - Increment a numerical field</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$inc' =&gt; ['active_years' =&gt; 5]]
);
</code></pre>
<p><strong>Explanation</strong>: If <code inline="">active_years</code> was 50, it becomes 55.</p>
<hr>
<h3><strong>2.4 <code inline="">$mul</code></strong> - Multiply a numerical field</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$mul' =&gt; ['active_years' =&gt; 2]]
);
</code></pre>
<p><strong>Explanation</strong>: If <code inline="">active_years</code> was 50, it becomes 100.</p>
<hr>
<h3><strong>2.5 <code inline="">$rename</code></strong> - Rename a field</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$rename' =&gt; ['active_years' =&gt; 'years_active']]
);
</code></pre>
<p><strong>Explanation</strong>: The field <code inline="">active_years</code> is now called <code inline="">years_active</code>.</p>
<hr>
<h3><strong>2.6 <code inline="">$min</code> / <code inline="">$max</code></strong> - Update only if the new value is smaller or larger</h3>
<h4><strong>Set a minimum value</strong></h4>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$min' =&gt; ['active_years' =&gt; 30]]
);
</code></pre>
<p><strong>Explanation</strong>: If <code inline="">active_years</code> is <strong>less than 30</strong>, it remains unchanged.</p>
<h4><strong>Set a maximum value</strong></h4>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$max' =&gt; ['active_years' =&gt; 70]]
);
</code></pre>
<p><strong>Explanation</strong>: If <code inline="">active_years</code> is <strong>more than 70</strong>, it remains unchanged.</p>
<hr>
<h2><strong>3. Array Update Operators</strong></h2>
<h3><strong>3.1 <code inline="">$push</code></strong> - Add an element to an array</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$push' =&gt; ['awards' =&gt; 'Pulitzer Prize']]
);
</code></pre>
<hr>
<h3><strong>3.2 <code inline="">$pull</code></strong> - Remove an element from an array</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$pull' =&gt; ['awards' =&gt; 'Pulitzer Prize']]
);
</code></pre>
<hr>
<h3><strong>3.3 <code inline="">$addToSet</code></strong> - Add an element only if it doesn’t exist</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$addToSet' =&gt; ['awards' =&gt; 'Lifetime Achievement Award']]
);
</code></pre>
<hr>
<h3><strong>3.4 <code inline="">$pop</code></strong> - Remove first (<code inline="">-1</code>) or last (<code inline="">1</code>) element</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$pop' =&gt; ['awards' =&gt; 1]]
);
</code></pre>
<p><strong>Explanation</strong>: Removes the <strong>last</strong> award.</p>
<hr>
<h3><strong>3.5 <code inline="">$each</code> with <code inline="">$push</code></strong> - Add multiple elements</h3>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'Ansel Adams'], 
    ['$push' =&gt; ['awards' =&gt; ['$each' =&gt; ['Award1', 'Award2']]]]
);
</code></pre>
<hr>
<h2><strong>4. Upsert (Update + Insert)</strong></h2>
<p>If no document matches, a new one is inserted.</p>
<pre><code class="language-php">$collection-&gt;updateOne(
    ['name' =&gt; 'New Photographer'], 
    ['$set' =&gt; ['genre' =&gt; 'Portrait', 'country' =&gt; 'Canada']], 
    ['upsert' =&gt; true]
);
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
<h1><strong>Final Thoughts</strong></h1>
<ul>
<li>
<p>Use <code inline="">updateOne()</code> for single documents, <code inline="">updateMany()</code> for multiple.</p>
</li>
<li>
<p>Use <code inline="">$set</code> to modify fields, <code inline="">$inc</code> to increment.</p>
</li>
<li>
<p>Use array operators (<code inline="">$push</code>, <code inline="">$pull</code>, <code inline="">$addToSet</code>) for handling lists.</p>
</li>
</ul>
</body></html><!--EndFragment-->
</body>
</html>