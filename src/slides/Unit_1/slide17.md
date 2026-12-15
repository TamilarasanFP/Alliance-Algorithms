<!-- ============ SLIDE 7 : Properties ============ -->
<Slide2 topic="Asymptotic Notations">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Properties of <span class="highlight">Asymptotic Notations</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">1. Reflexivity</div>
    <div class="small-text">f(n) = O(f(n)), Ω(f(n)), Θ(f(n)). &nbsp;e.g. n² = O(n²)</div>
  </div>
  <div v-click class="card card-blue">
    <div class="slide-h3">2. Transitivity</div>
    <div class="small-text">If f = O(g) and g = O(h), then f = O(h).<br>e.g. n = O(n log n) and n log n = O(n²) → n = O(n²)</div>
  </div>
  <div v-click class="card card-blue">
    <div class="slide-h3">3. Symmetry (Θ only)</div>
    <div class="small-text">f = Θ(g) ⇔ g = Θ(f). &nbsp;e.g. 2n = Θ(n) and n = Θ(2n)</div>
  </div>
  <div v-click class="card card-blue">
    <div class="slide-h3">4. Transpose Symmetry</div>
    <div class="small-text">f = O(g) ⇔ g = Ω(f). &nbsp;e.g. n = O(n²) ⇔ n² = Ω(n)</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-red">
    <div class="slide-h3">5. Sum Rule — Keep the Biggest</div>
    <div class="small-text">O(f) + O(g) = O(max(f, g))<br>Loop of n, then nested loop of n² → O(n + n²) = <strong>O(n²)</strong></div>
  </div>
  <div v-click class="card card-blue">
    <div class="slide-h3">6. Product Rule — Nesting Multiplies</div>
    <div class="small-text">O(f) · O(g) = O(f · g)<br>Loop n times, each doing a binary search → <strong>O(n log n)</strong></div>
  </div>
  <div v-click class="card card-blue">
    <div class="slide-h3">7. Constants Vanish</div>
    <div class="small-text">O(c · f) = O(f). &nbsp;e.g. 100n = O(n), log₂n and log₁₀n are both O(log n)</div>
  </div>
  <div v-click class="callout callout-info">
    <div><strong>Rules 5 and 6 do most of the work</strong> when you analyse real code. Next slide.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
