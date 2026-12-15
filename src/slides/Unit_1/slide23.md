<!-- ============ SLIDE 13 : MCQ Round 2 — Guess the Complexity ============ -->
<Slide2 topic="Quick Check">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">MCQ Round 2 — <span class="highlight">Guess the Complexity</span></div>

<div class="g2" style="gap:12px;align-items:start;">

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="slide-h3">Q1</div>
  <div class="code-block" style="font-size:.66rem;">
    <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">1</span>; i &lt;= n; i++) sum++;<br>
    <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">1</span>; j &lt;= n; j++) sum++;
  </div>
  <div class="small-text">A. O(n) &nbsp; B. O(2n²) &nbsp; C. O(n²) &nbsp; D. O(log n)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>A — O(n).</strong> One after the other: n + n = 2n → O(n). Not nested.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="slide-h3">Q2</div>
  <div class="code-block" style="font-size:.66rem;">
    <span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">1</span>;<br>
    <span style="color:#C93E27;">while</span> (i &lt; n) i = i * <span style="color:#1E7A4B;">2</span>;
  </div>
  <div class="small-text">A. O(n) &nbsp; B. O(log n) &nbsp; C. O(√n) &nbsp; D. O(1)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>B — O(log n).</strong> i doubles: 1, 2, 4, 8 … reaches n in log₂n steps.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="slide-h3">Q3</div>
  <div class="code-block" style="font-size:.66rem;">
    <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
    &nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">1</span>; j &lt; n; j = j * <span style="color:#1E7A4B;">2</span>) sum++;
  </div>
  <div class="small-text">A. O(n²) &nbsp; B. O(n) &nbsp; C. O(n log n) &nbsp; D. O(log n)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>C — O(n log n).</strong> Outer n times × inner log n times (product rule).</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="slide-h3">Q4</div>
  <div class="code-block" style="font-size:.66rem;">
    <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
    &nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">0</span>; j &lt; <span style="color:#1E7A4B;">100</span>; j++) sum++;
  </div>
  <div class="small-text">A. O(n²) &nbsp; B. O(100n) &nbsp; C. O(n) &nbsp; D. O(1)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>C — O(n).</strong> Trap! Inner loop is a fixed 100 — a constant, not n.</div></div>
</div>

</div>


  </template>
</Slide2>
