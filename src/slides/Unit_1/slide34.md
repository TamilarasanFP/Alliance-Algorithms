<!-- ============ SLIDE 9 : When Master Theorem Fails ============ -->
<Slide2 topic="Master Theorem">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">When the Master Theorem <span class="highlight">Doesn't Apply</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3 mono" style="font-size:.78rem;">T(n) = T(n−1) + n</div><span class="pill pill-blue" style="text-transform:none;">Not n/b</span></div>
    <div class="small-text">Shrinks by subtracting, not dividing. Use back substitution → Θ(n²).</div>
  </div>
  <div v-click class="card card-blue">
    <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3 mono" style="font-size:.78rem;">T(n) = T(n/3) + T(2n/3) + n</div><span class="pill pill-blue">Unequal sizes</span></div>
    <div class="small-text">Sub-problems aren't the same size. Use a recursion tree → O(n log n).</div>
  </div>
  <div v-click class="card card-blue">
    <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3 mono" style="font-size:.78rem;">T(n) = 2ⁿ T(n/2) + n</div><span class="pill pill-blue">a not constant</span></div>
    <div class="small-text">a must be a fixed number ≥ 1.</div>
  </div>
  <div v-click class="card card-red">
    <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3 mono" style="font-size:.78rem;">T(n) = 2T(n/2) + n log n</div><span class="pill pill-red">The gap</span></div>
    <div class="small-text">n log n is bigger than n, but not by a power n<sup>ε</sup>. Falls between cases 2 and 3. (Extended form gives Θ(n log² n).)</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">Which Method Should I Use?</div>
  <table v-after class="cmp-table">
    <tr><th>Recurrence looks like</th><th>Use</th></tr>
    <tr><td>a·T(n/b) + n<sup>d</sup></td><td><strong>Master theorem</strong> — fastest</td></tr>
    <tr><td>T(n−1) + f(n)</td><td><strong>Back substitution</strong></td></tr>
    <tr><td>Unequal splits / odd f(n)</td><td><strong>Recursion tree</strong></td></tr>
    <tr><td>Need a rigorous proof</td><td><strong>Guess &amp; prove</strong> by induction</td></tr>
  </table>

  <div v-click class="callout callout-info">
    <div><strong>In exams:</strong> say which case and show the a, b, log<sub>b</sub>a comparison — the answer alone usually doesn't get full marks.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
