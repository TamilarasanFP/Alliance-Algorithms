<!-- ============ SLIDE 10 : Las Vegas vs Monte Carlo + Summary ============ -->
<Slide2 topic="Randomized Algorithms">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">Las Vegas vs Monte Carlo — <span class="highlight">and the Big Picture</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">Las Vegas Algorithm</div>
    <div class="small-text" style="margin-top:4px;"><strong>Always correct</strong>; only the <strong>running time</strong> is random.<br>Example: Randomized Quick Sort — output is always sorted, sometimes it is a bit slower.</div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3" style="color:var(--red-dark);">Monte Carlo Algorithm</div>
    <div class="small-text" style="margin-top:4px;"><strong>Fixed running time</strong>, but may be <strong>wrong</strong> with a small probability.<br>Example: Miller–Rabin primality test — may call a composite number "prime", and repeating it makes that error tiny.</div>
  </div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>Easy recall:</strong> Las Vegas gambles with <strong>time</strong>. Monte Carlo gambles with the <strong>answer</strong>.</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">Probabilistic Analysis vs Randomized Algorithm</div>

  <div v-after class="card card-blue">
    <div class="small-text" style="line-height:1.7;">
      <strong>Probabilistic analysis:</strong> the algorithm is fixed; we <em>assume</em> the input is random and compute the average cost.<br>
      <strong>Randomized algorithm:</strong> the algorithm <em>makes</em> random choices, so the expected cost holds for every input.
    </div>
  </div>

  <div v-click class="card-navy" style="border-radius:10px;">
    <div style="font-size:.78rem;line-height:1.6;color:var(--slate);">
      <strong style="color:var(--red);">Unit recap:</strong> An algorithm needs <strong>I-O-D-F-E</strong>. Build it by <strong>understand → design → prove → analyse → code</strong>. Use <strong style="color:var(--green);">probability</strong> to measure average cost, and <strong style="color:var(--green);">randomness</strong> to guarantee it.
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Remember:</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-green">Las Vegas = always right</span>
      <span class="pill pill-red">Monte Carlo = always fast</span>
    </div>
  </div>
</div>

</div>

</div>
  </template>
</Slide2>