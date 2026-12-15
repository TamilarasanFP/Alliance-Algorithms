<!-- ============ SLIDE 6 : Tree Shapes ============ -->
<Slide2 topic="Recursion Tree Method">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Three Tree <span class="highlight">Shapes</span></div>

<div class="g3" style="gap:10px;align-items:stretch;">

<div v-click class="card card-blue flex-col" style="gap:6px;">
  <div class="slide-h3">Root-Heavy</div>
  <div class="mono" style="font-size:.72rem;">T(n) = 2T(n/2) + n²</div>
  <div class="small-text">Level costs: n², n²/2, n²/4 … shrink each level. The <strong>root dominates</strong>.</div>
  <div class="small-text">Sum ≤ 2n² → <strong>Θ(n²)</strong></div>
  <span class="pill pill-blue" style="align-self:flex-start;">Answer = root's work</span>
</div>

<div v-click class="card card-red flex-col" style="gap:6px;">
  <div class="slide-h3">Balanced</div>
  <div class="mono" style="font-size:.72rem;">T(n) = 2T(n/2) + n</div>
  <div class="small-text">Level costs: n, n, n … <strong>every level equal</strong>.</div>
  <div class="small-text">n × log n levels → <strong>Θ(n log n)</strong></div>
  <span class="pill pill-red" style="align-self:flex-start;">Answer = level × height</span>
</div>

<div v-click class="card card-blue flex-col" style="gap:6px;">
  <div class="slide-h3">Leaf-Heavy</div>
  <div class="mono" style="font-size:.72rem;">T(n) = 2T(n−1) + 1</div>
  <div class="small-text">Level costs: 1, 2, 4 … 2<sup>n−1</sup> grow each level. The <strong>leaves dominate</strong>.</div>
  <div class="small-text">Sum = 2ⁿ − 1 → <strong>Θ(2ⁿ)</strong> (Tower of Hanoi)</div>
  <span class="pill pill-blue" style="align-self:flex-start;">Answer = leaves' work</span>
</div>

</div>

<div class="g2" style="gap:14px;margin-top:12px;align-items:start;">
  <div v-click class="card card-blue">
    <div class="slide-h3">Unequal Splits — Still Works</div>
    <div class="small-text">T(n) = T(n/3) + T(2n/3) + n. Each level ≤ n; longest path is log<sub>3/2</sub>n → <strong>O(n log n)</strong>. The master theorem can't do this one.</div>
  </div>
  <div v-click class="callout callout-info">
    <div><strong>Ask one question:</strong> do level costs shrink, stay equal, or grow? That decides the answer — and it is exactly the master theorem's 3 cases.</div>
  </div>
</div>

  </template>
</Slide2>
