<!-- ============ SLIDE 13 : MCQ Round 2 — Solve It ============ -->
<Slide2 topic="Quick Check">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">MCQ Round 2 — <span class="highlight">Solve with the Master Theorem</span></div>

<div class="g2" style="gap:12px;align-items:start;">

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="slide-h3 mono">Q1. T(n) = 9T(n/3) + n</div>
  <div class="small-text">A. Θ(n) &nbsp; B. Θ(n log n) &nbsp; C. Θ(n²) &nbsp; D. Θ(n³)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>C — Θ(n²).</strong> log₃9 = 2 &gt; d = 1. Case 1, leaves win.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="slide-h3 mono">Q2. T(n) = T(2n/3) + 1</div>
  <div class="small-text">A. Θ(1) &nbsp; B. Θ(log n) &nbsp; C. Θ(n) &nbsp; D. Θ(n log n)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>B — Θ(log n).</strong> a = 1, b = 3/2: log = 0 = d. Case 2.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="slide-h3 mono">Q3. T(n) = 3T(n/4) + n log n</div>
  <div class="small-text">A. Θ(n^0.79) &nbsp; B. Θ(n log n) &nbsp; C. Θ(n²) &nbsp; D. Θ(log n)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>B — Θ(n log n).</strong> log₄3 ≈ 0.79 &lt; 1, f(n) is bigger. Case 3, root wins.</div></div>
</div>

<div class="card card-red flex-col" style="gap:6px;">
  <div class="slide-h3 mono">Q4. T(n) = 2T(n/2) + n log n</div>
  <div class="small-text">A. Θ(n log n) &nbsp; B. Θ(n²) &nbsp; C. Θ(n) &nbsp; D. Basic master theorem can't decide</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>D — Trap!</strong> n log n isn't polynomially bigger than n. Falls in the gap. (Answer: Θ(n log² n).)</div></div>
</div>

</div>

<div v-click class="callout callout-info" style="margin-top:10px;">
  <div><strong>Method on the board:</strong> write a, b, d → compute log<sub>b</sub>a → compare → name the case. Every time.</div>
</div>

  </template>
</Slide2>
