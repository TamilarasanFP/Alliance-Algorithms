<!-- ============ SLIDE 16 : Pair Activity ============ -->
<Slide2 topic="Activity">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Pair Activity — <span class="highlight">Tree &amp; Theorem</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="activity-box">
  <div class="act-title">Task 1 — Draw the Tree (4 min)</div>
  <div class="act-task">Draw 3 levels of the recursion tree for <span class="mono"><strong>T(n) = 3T(n/3) + n</strong></span>. Write the cost of each level and the height.</div>
  <div class="hint">Hint: how many nodes at level i, and what size is each?</div>
  <div v-click class="act-task" style="margin-top:8px;">
    Each level: 3<sup>i</sup> × n/3<sup>i</sup> = <strong>n</strong>. Height: <strong>log₃n</strong>.<br>
    Total: n log₃n → <strong>Θ(n log n)</strong>. Master theorem agrees: log₃3 = 1 = d, case 2.
  </div>
</div>

<div class="activity-box">
  <div class="act-title">Task 2 — Code → Recurrence → Answer (5 min)</div>
  <div class="code-block" style="font-size:.66rem;margin-bottom:8px;">
    <span style="color:#C93E27;">int</span> f(<span style="color:#C93E27;">int</span> n) {<br>
    &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (n &lt;= <span style="color:#1E7A4B;">1</span>) <span style="color:#C93E27;">return</span> <span style="color:#1E7A4B;">1</span>;<br>
    &nbsp;&nbsp;<span style="color:#C93E27;">return</span> f(n / <span style="color:#1E7A4B;">2</span>) + f(n / <span style="color:#1E7A4B;">2</span>);<br>
    }
  </div>
  <div class="act-task">Write T(n), solve it, and give the stack depth.</div>
  <div class="hint">Hint: count the calls, not the + sign.</div>
  <div v-click class="act-task" style="margin-top:8px;">
    <strong>T(n) = 2T(n/2) + c.</strong> log₂2 = 1 &gt; d = 0 → case 1 → <strong>Θ(n)</strong>.<br>
    <strong>Stack depth:</strong> log₂n.
  </div>
</div>

</div>

<div v-click class="callout callout-info" style="margin-top:10px;">
  <div><strong>Exit ticket:</strong> each pair writes the recurrence for a function that calls itself 3 times on n/2 with O(n) extra work — and solves it.</div>
</div>

  </template>
</Slide2>
