<!-- ============ SLIDE 5 : Steps Applied ============ -->
<Slide2 topic="Algorithmic Problem Solving">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">The Steps in Action — <span class="highlight">Search a Roll Number</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">Understand</div>
    <div class="small-text">Input: a <strong>sorted</strong> list of roll numbers and a key. Output: its position, or -1 if absent. Edge cases: empty list, key not present.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Data Structure &amp; Technique</div>
    <div class="small-text">Array (direct access by index). The list is sorted, so use <strong>divide &amp; conquer</strong>: check the middle and throw away half.</div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">Specify — Binary Search</div>
    <div class="code-block" style="margin-top:6px;font-size:.68rem;">
      <span style="color:#C93E27;">int</span> lo = <span style="color:#1E7A4B;">0</span>, hi = a.length - <span style="color:#1E7A4B;">1</span>;<br>
      <span style="color:#C93E27;">while</span> (lo &lt;= hi) {<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">int</span> mid = (lo + hi) / <span style="color:#1E7A4B;">2</span>;<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (a[mid] == key) <span style="color:#C93E27;">return</span> mid;<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (a[mid] &lt; key) lo = mid + <span style="color:#1E7A4B;">1</span>;<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">else</span> hi = mid - <span style="color:#1E7A4B;">1</span>;<br>
      }<br>
      <span style="color:#C93E27;">return</span> -<span style="color:#1E7A4B;">1</span>;
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">Trace — key = 41</div>

  <div v-after class="arr-strip-with-idx">
    <div class="arr-strip">
      <div class="arr-cell">12</div>
      <div class="arr-cell">25</div>
      <div class="arr-cell">33</div>
      <div class="arr-cell">41</div>
      <div class="arr-cell">57</div>
    </div>
    <div class="idx-row">
      <div>[0]</div><div>[1]</div><div>[2]</div><div>[3]</div><div>[4]</div>
    </div>
  </div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>mid = 2</strong> → 33 &lt; 41, go right. <strong>mid = 3</strong> → 41 found. Only <strong>2 checks</strong>, not 4.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Analyse:</strong> 1,000 roll numbers → linear search needs up to 1,000 checks; binary search needs at most <strong>10</strong>.</div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-red">Linear: O(n)</span>
      <span class="pill pill-green">Binary: O(log n)</span>
    </div>
  </div>
</div>

</div>

</div>
  </template>
</Slide2>