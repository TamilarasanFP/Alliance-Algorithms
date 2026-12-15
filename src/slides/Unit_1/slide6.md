<!-- ============ SLIDE 6 : Correctness & Analysis ============ -->
<Slide2 topic="Algorithmic Problem Solving">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">Proving <span class="highlight">Correctness</span> &amp; Analysing <span class="highlight">Efficiency</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy" style="border-radius:10px;">
    <div style="font-size:.82rem;line-height:1.6;color:var(--slate);">
      Testing shows a few inputs work. A <strong style="color:var(--red);">proof</strong> shows <strong style="color:var(--green);">every</strong> valid input works. A common tool is the <strong>loop invariant</strong>.
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Loop Invariant — Find Max</div>
    <div class="small-text" style="margin-top:4px;line-height:1.7;">
      <strong>Claim:</strong> before step <span class="mono">i</span>, <span class="mono">max</span> = largest of <span class="mono">marks[0..i-1]</span>.<br>
      <strong>Start:</strong> true for i = 1 (only one mark seen).<br>
      <strong>Each step:</strong> comparing with <span class="mono">marks[i]</span> keeps it true.<br>
      <strong>End:</strong> i = n, so max is the largest of all.
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">Time Efficiency</div>
    <div class="small-text">Count basic operations as input size <span class="mono">n</span> grows. Find Max does <span class="mono">n - 1</span> comparisons → <strong>O(n)</strong>.</div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3" style="color:var(--red-dark);">Space Efficiency</div>
    <div class="small-text">Extra memory used. Find Max needs only <span class="mono">max</span> and <span class="mono">i</span> → <strong>O(1)</strong>.</div>
  </div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>Linear search for a key in n items:</strong> Best = 1 check (first item). Worst = n checks (last / absent). Average = about n/2 checks.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Three cases to always state:</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-green">Best case</span>
      <span class="pill pill-blue">Average case</span>
      <span class="pill pill-red">Worst case</span>
    </div>
  </div>
</div>

</div>

</div>
  </template>
</Slide2>