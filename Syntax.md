<table>
  <tr>
    <th></th>
    <th>Swift</th>
    <th>NSPredicate</th>
    <th>PredicatePal</th>
  </tr>

  <tr>
    <th rowspan="7">Terms</th>
    <td>N.A.</td>
    <td><code>ANYKEY</code></td>
    <td><code>AnyKey&lt;T&gt;</code></td>
  </tr>
  <tr>
    <td colspan="2">N.A.</td>
    <td><code>Block&lt;T&gt; {</code><br/><code>$0 == this &amp;&amp;</code><br/><code>$1 == bindings</code><br/><code>}</code></td>
  </tr>
  <tr>
    <td><code>true</code><br/><code>false</code></td>
    <td><code>TRUEPREDICATE</code><br/><code>FALSEPREDICATE</code></td>
    <td><code>Boolean(true)</code><br/><code>Boolean(false)</code></td>
  </tr>
  <tr>
    <td colspan="2"><code>42</code><br/><code>&quot;hello&quot;</code></td>
    <td><code>Const(42)</code><br/><code>Const("hello")</code></td>
  </tr>
  <tr>
    <td><code>self.age</code></td>
    <td><code>age</code></td>
    <td><code>Key&lt;T&gt;(&quot;age&quot;)</code></td>
  </tr>
  <tr>
    <td><code>self</code></td>
    <td><code>SELF</code></td>
    <td><code>This&lt;T&gt;()</code></td>
  </tr>
  <tr>
    <td>N.A.</td>
    <td><code>$age</code></td>
    <td><code>Var&lt;T&gt;(&quot;age&quot;)</code></td>
  </tr>

  <tr>
    <th>Binary Index</th>
    <td colspan="3"><code>age[1]</code><br/><code>age[&quot;one&quot;]</code></td>
  </tr>

  <tr>
    <th rowspan="5">Binary Integer</th>
    <td colspan="3"><code>age &amp; 42</code></td>
  </tr>
  <tr>
    <td colspan="3"><code>age | 42</code></td>
  </tr>
  <tr>
    <td colspan="3"><code>age ^ 42</code></td>
  </tr>
  <tr>
    <td colspan="3"><code>age &lt;&lt; 42</code></td>
  </tr>
  <tr>
    <td colspan="3"><code>age &gt;&gt; 42</code></td>
  </tr>

  <tr>
    <th>Binary Location to Number</th>
    <td><code>age.distanceFromLocation</code><br/><code>(beauty)</code></td>
    <td><code>distanceToLocation:</code><br/><code>fromLocation:</code><br/><code>(age, beauty)</code></td>
    <td><code>age - beauty</code></td>
  </tr>

  <tr>
    <th rowspan="6" style="font-size:50%">Binary Number</th>
    <td colspan="3"><code>age + 42</code></td>
    <tr>
      <td colspan="3"><code>age - 42</code></td>
    </tr>
    <tr>
      <td colspan="3"><code>age * 42</code></td>
    </tr>
    <tr>
      <td colspan="3"><code>age / 4</code></td>
    </tr>
    <tr>
      <td><code>age % 4</code></td>
      <td><code>modulus:by:(age, 4)</code></td>
      <td><code>age % 4</code></td>
    </tr>
    <tr>
      <td><code>pow(age, 4)</code></td>
      <td colspan="2"><code>age ** 4</code></td>
    </tr>

    <tr>
      <th>Difference</th>
      <td><code>age.subtract(beauty)</code></td>
      <td><code>age MINUS beauty</code></td>
      <td><code>age - beauty</code></td>
    </tr>

    <tr>
      <th>Intersect</th>
      <td><code>age.intersect(beauty)</code></td>
      <td><code>age INTERSECT beauty</code></td>
      <td><code>age &amp; beauty</code></td>
    </tr>

    <tr>
      <th>Nullary Date</th>
      <td><code>NSDate()</code></td>
      <td colspan="2"><code>now()</code></td>
    </tr>

    <tr>
      <th>Nullary Integer</th>
      <td>N.A.</td>
      <td colspan="2"><code>random()</code></td>
    </tr>

    <tr>
      <th>Subquery</th>
      <td><code>age.filter{ $0 &gt; 42 }</code></td>
      <td><code>SUBQUERY(age, $x, $x &gt; 42)</code></td>
      <td><code>subquery(age, iterator: x, predicate: x &gt; 42)</code></td>
    </tr>

    <tr>
      <th rowspan="2">Unary Integer</th>
      <td>N.A.</td>
      <td colspan="2"><code>randomn(age)</code></td>
    </tr>
    <tr>
      <td colspan="3"><code>~age</code></td>
    </tr>

    <tr>
      <th rowspan="8">Unary Number</th>
      <td colspan="3"><code>sqrt(age)</code></td>
    </tr>
    <tr>
      <td colspan="3"><code>log(age)</code></td>
    </tr>
    <tr>
      <td colspan="3"><code>ln(age)</code></td>
    </tr>
    <tr>
      <td colspan="3"><code>exp(age)</code></td>
    </tr>
    <tr>
      <td colspan="3"><code>floor(age)</code></td>
    </tr>
    <tr>
      <td><code>ceil(age)</code></td>
      <td><code>ceiling(age)</code></td>
      <td><code>ceil(age)</code></td>
    </tr>
    <tr>
      <td colspan="3"><code>abs(age)</code></td>
    </tr>
    <tr>
      <td colspan="3"><code>trunc(age)</code></td>
    </tr>

    <tr>
      <th rowspan="8">Unary Sequence to Number</th>
      <td>age.reduce(0, combine:+)</td>
      <td colspan="2">sum(age)</td>
    </tr>
    <tr>
      <td>age.count</td>
      <td colspan="2">count(age)</td>
    </tr>
    <tr>
      <td>age.minElement()</td>
      <td colspan="2">min(age)</td>
    </tr>
    <tr>
      <td>age.maxElement()</td>
      <td colspan="2">max(age)</td>
    </tr>
    <tr>
      <td>N.A.</td>
      <td colspan="2">average(age)</td>
    </tr>   
    <tr>
      <td>N.A.</td>
      <td colspan="2">median(age)</td>
    </tr>
    <tr>
      <td>N.A.</td>
      <td colspan="2">mode(age)</td>
    </tr>
    <tr>
      <td>N.A.</td>
      <td colspan="2">stddev(age)</td>
    </tr>

    <tr>
      <th rowspan="2">Unary String</th>
      <td>age.lowercaseString</td>
      <td colspan="2">lowercase(age)</td>
    </tr>
    <tr>
      <td>age.uppercaseString</td>
      <td colspan="2">uppercase(age)</td>
    </tr>

    <tr>
      <th>Unary String to Integer</th>
      <td>age.length</td>
      <td colspan="2">length(age)</td>
    </tr>

    <tr>
      <th>Union</th>
      <td>age.union(beauty)</td>
      <td>age UNION beauty</td>
      <td>age | beauty</td>
    </tr>

    <tr>
      <th>And</th>
      <td>age &gt; 21 &amp;&amp; age &lt; 42</td>
      <td>age &gt; 21 AND age &lt; 42</td>
      <td>age &gt; 21 &amp;&amp; age &lt; 42</td>
    </tr>

    <tr>
      <th rowspan="6">Comparison</th>
      <td colspan="3">age &lt; 42</td>
    </tr>
    <tr>
      <td colspan="3">age &lt;= 42</td>
    </tr>
    <tr>
      <td colspan="3">age &gt; 42</td>
    </tr>
    <tr>
      <td colspan="3">age &gt;= 42</td>
    </tr>
    <tr>
      <td colspan="3">age == 42</td>
    </tr>
    <tr>
      <td colspan="3">age != 42</td>
    </tr>

    <tr>
      <th>Not</th>
      <td colspan="3">!(age &gt; 42)</td>
    </tr>


    <tr>
      <th>Or</th>
      <td>age &gt; 21 || age &lt; 42</td>
      <td>age &gt; 21 OR age &lt; 42</td>
      <td>age &gt; 21 || age &lt; 42</td>
    </tr>

    <tr>
      <th rowspan="2">Quantified</th>
      <td>N.A.</td>
      <td>ALL age == 42</td>
      <td>all(age == 42)</td>
    </tr>

    <tr>
      <td>N.A.</td>
      <td>ANY age == 42</td>
      <td>any(age == 42)</td>
    </tr>


  </table>