<!-- ============ SLIDE 16 : Pair Activity ============ -->
<Slide2 topic="Activity">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Pair Activity — <span class="highlight">Rank &amp; Analyse</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="activity-box">
  <div class="act-title">Task 1 — Rank the Growth (3 min)</div>
  <div class="act-task">Arrange from <strong>slowest</strong> to <strong>fastest</strong> growing:<br>
    <span class="mono">n² &nbsp; log n &nbsp; 2ⁿ &nbsp; n &nbsp; n log n &nbsp; 1 &nbsp; n! &nbsp; √n</span>
  </div>
  <div class="hint">Hint: try n = 16 and compare the numbers.</div>
  <div v-click class="act-task" style="margin-top:8px;">
    <span class="mono">1 &lt; log n &lt; √n &lt; n &lt; n log n &lt; n² &lt; 2ⁿ &lt; n!</span>
  </div>
</div>

<div class="activity-box">
  <div class="act-title">Task 2 — Analyse This (5 min)</div>
  <div class="code-block" style="font-size:.66rem;margin-bottom:8px;">
    <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++) {<br>
    &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (a[i] == target) <span style="color:#C93E27;">break</span>;<br>
    &nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> k = n; k &gt; <span style="color:#1E7A4B;">1</span>; k /= <span style="color:#1E7A4B;">2</span>) count++;<br>
    }
  </div>
  <div class="act-task">Write the <strong>best</strong> and <strong>worst</strong> case time, and the space used.</div>
  <div class="hint">Hint: what happens if target is at a[0]?</div>
  <div v-click class="act-task" style="margin-top:8px;">
    <strong>Best:</strong> O(1) — target at a[0], loop breaks at once.<br>
    <strong>Worst:</strong> O(n log n) — n outer × log n inner.<br>
    <strong>Space:</strong> O(1).
  </div>
</div>

</div>

<div v-click class="callout callout-info" style="margin-top:10px;">
  <div><strong>Exit ticket:</strong> each pair writes one line — "the difference between worst case and Big-O is…" — before leaving.</div>
</div>

  </template>
</Slide2>
