<!-- ============ SLIDE 5 : Recursion Tree — Merge Sort ============ -->
<Slide2 topic="Recursion Tree Method">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Recursion Tree — <span class="highlight">T(n) = 2T(n/2) + n</span></div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1.35fr 1fr;">

<div class="flex-col">
  <div v-click class="section-label">Draw Each Call as a Node, Label It with Its Own Work</div>
  <div v-after class="card card-blue" style="padding:12px;">
    <div class="g4" style="grid-template-columns:1fr 64px;gap:6px;align-items:center;">
      <div style="display:flex;justify-content:center;"><div class="flow-node flow-start" style="width:60px;">n</div></div>
      <div class="mono" style="font-size:.7rem;"><strong>= n</strong></div>
      <div style="display:flex;justify-content:center;gap:40px;"><div class="flow-node flow-cond" style="width:50px;">n/2</div><div class="flow-node flow-cond" style="width:50px;">n/2</div></div>
      <div class="mono" style="font-size:.7rem;"><strong>= n</strong></div>
      <div style="display:flex;justify-content:center;gap:10px;"><div class="flow-node flow-cond" style="width:40px;padding:8px 2px;">n/4</div><div class="flow-node flow-cond" style="width:40px;padding:8px 2px;">n/4</div><div class="flow-node flow-cond" style="width:40px;padding:8px 2px;">n/4</div><div class="flow-node flow-cond" style="width:40px;padding:8px 2px;">n/4</div></div>
      <div class="mono" style="font-size:.7rem;"><strong>= n</strong></div>
      <div class="flow-arrow">⋮</div>
      <div></div>
      <div style="display:flex;justify-content:center;gap:4px;"><div class="flow-node flow-end" style="padding:6px 8px;">1</div><div class="flow-node flow-end" style="padding:6px 8px;">1</div><div class="flow-node flow-end" style="padding:6px 8px;">1</div><div class="small-text" style="align-self:center;">… n leaves</div><div class="flow-node flow-end" style="padding:6px 8px;">1</div></div>
      <div class="mono" style="font-size:.7rem;"><strong>= n</strong></div>
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">Step 1 — Cost per Level</div>
    <div class="small-text">Level i has 2<sup>i</sup> nodes of size n/2<sup>i</sup>: 2<sup>i</sup> × n/2<sup>i</sup> = <strong>n</strong>. Every level costs n.</div>
  </div>
  <div v-click class="card card-blue">
    <div class="slide-h3">Step 2 — Number of Levels</div>
    <div class="small-text">Size halves until 1: n/2<sup>h</sup> = 1 → <strong>h = log₂n</strong>, so log₂n + 1 levels.</div>
  </div>
  <div v-click class="card card-red">
    <div class="slide-h3">Step 3 — Add the Levels</div>
    <div class="small-text">n × (log₂n + 1) = <strong>Θ(n log n)</strong></div>
  </div>
  <div v-click class="callout callout-info">
    <div><strong>Tree = picture of back substitution.</strong> Each level is one line of unrolling.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
