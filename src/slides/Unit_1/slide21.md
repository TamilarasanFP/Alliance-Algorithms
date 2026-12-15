<!-- ============ SLIDE 11 : Worked Example — Duplicates ============ -->
<Slide2 topic="Worked Example">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Worked Example — <span class="highlight">Any Duplicate Marks?</span></div>
<div class="body-text" style="margin:-6px 0 10px;">Return <strong>true</strong> if any two of n students have the same mark. Two solutions, compared on time and space.</div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3">Solution A — Compare Every Pair</div><span class="badge-hard" style="text-transform:none;">O(n²)</span></div>
    <div class="code-block" style="margin-top:6px;font-size:.66rem;">
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = i + <span style="color:#1E7A4B;">1</span>; j &lt; n; j++)<br>
      &nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">if</span> (a[i] == a[j]) <span style="color:#C93E27;">return true</span>;<br>
      <span style="color:#C93E27;">return false</span>;
    </div>
  </div>

  <div v-click class="card card-green">
    <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3">Solution B — Remember What You've Seen</div><span class="badge-easy" style="text-transform:none;">O(n)</span></div>
    <div class="code-block" style="margin-top:6px;font-size:.66rem;">
      Set&lt;Integer&gt; seen = <span style="color:#C93E27;">new</span> HashSet&lt;&gt;();<br>
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> x : a)<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (!seen.add(x)) <span style="color:#C93E27;">return true</span>;&nbsp;&nbsp;<span style="color:#7A7A7A;">// add fails = seen</span><br>
      <span style="color:#C93E27;">return false</span>;
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">Compare</div>
  <table v-after class="cmp-table">
    <tr><th></th><th>A — Pairs</th><th>B — HashSet</th></tr>
    <tr><td>Best case</td><td>O(1)</td><td>O(1)</td></tr>
    <tr><td>Worst case</td><td>O(n²)</td><td>O(n)*</td></tr>
    <tr><td>Extra space</td><td class="yes">O(1)</td><td class="no">O(n)</td></tr>
    <tr><td>n = 10<sup>5</sup> worst</td><td class="no">~5 × 10<sup>9</sup> checks</td><td class="yes">~10<sup>5</sup> lookups</td></tr>
  </table>
  <div v-after class="small-text" style="color:var(--muted);font-style:italic;">* expected — HashSet lookups are O(1) on average</div>

  <div v-click class="callout callout-info">
    <div><strong>Time–space trade-off:</strong> B spends O(n) memory to save a whole factor of n in time.</div>
  </div>

</div>

</div>

  </template>
</Slide2>
