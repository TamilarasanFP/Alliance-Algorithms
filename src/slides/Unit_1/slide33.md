<!-- ============ SLIDE 8 : Master Theorem Examples ============ -->
<Slide2 topic="Master Theorem">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Master Theorem — <span class="highlight">Solved Examples</span></div>

<div class="flex-col" style="gap:10px;">
  <div v-click class="section-label">Read a, b, d → Compare d with log<sub>b</sub>a → Pick the Case</div>
  <table v-after class="trace-table">
    <tr><th>Recurrence</th><th>Where</th><th>a</th><th>b</th><th>d</th><th>log<sub>b</sub>a</th><th>Case</th><th>Answer</th></tr>
    <tr><td>T(n/2) + 1</td><td>Binary search</td><td>1</td><td>2</td><td>0</td><td>0</td><td>2 (tie)</td><td class="hl">Θ(log n)</td></tr>
    <tr><td>2T(n/2) + n</td><td>Merge sort</td><td>2</td><td>2</td><td>1</td><td>1</td><td>2 (tie)</td><td class="hl">Θ(n log n)</td></tr>
    <tr><td>4T(n/2) + n</td><td>—</td><td>4</td><td>2</td><td>1</td><td>2</td><td>1 (leaves)</td><td class="hl">Θ(n²)</td></tr>
    <tr><td>8T(n/2) + n²</td><td>Matrix multiply (naive D&amp;C)</td><td>8</td><td>2</td><td>2</td><td>3</td><td>1 (leaves)</td><td class="hl">Θ(n³)</td></tr>
    <tr><td>7T(n/2) + n²</td><td>Strassen</td><td>7</td><td>2</td><td>2</td><td>≈ 2.81</td><td>1 (leaves)</td><td class="hl">Θ(n<sup>2.81</sup>)</td></tr>
    <tr><td>2T(n/2) + n²</td><td>—</td><td>2</td><td>2</td><td>2</td><td>1</td><td>3 (root)</td><td class="hl">Θ(n²)</td></tr>
  </table>
</div>

<div class="g2" style="gap:14px;margin-top:10px;align-items:start;">
  <div v-click class="card card-blue">
    <div class="small-text"><strong>Strassen in one line:</strong> cutting 8 sub-multiplications to 7 drops the answer from n³ to n<sup>2.81</sup>. Reducing <strong>a</strong> beats speeding up f(n).</div>
  </div>
  <div v-click class="callout callout-info">
    <div><strong>Case 3 check for 2T(n/2) + n²:</strong> 2·(n/2)² = n²/2 ≤ ½·n² ✔ so the regularity condition holds.</div>
  </div>
</div>

  </template>
</Slide2>
