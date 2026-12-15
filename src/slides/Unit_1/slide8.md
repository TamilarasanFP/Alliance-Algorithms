<!-- ============ SLIDE 8 : Expected Hires ============ -->
<Slide2 topic="Probabilistic Analysis">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">Expected Hires — <span class="highlight">Indicator Variables</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy" style="border-radius:10px;">
    <div style="font-size:.82rem;line-height:1.6;color:var(--slate);">
      An <strong style="color:var(--red);">indicator variable</strong> <span class="mono">X<sub>i</sub></span> is <strong>1</strong> if an event happens and <strong>0</strong> if it doesn't. Its expected value = <strong style="color:var(--green);">probability of the event</strong>.
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Key Insight</div>
    <div class="small-text" style="margin-top:4px;">Candidate <span class="mono">i</span> is hired only if they are the <strong>best of the first i</strong>. In a random order, each of those i people is equally likely to be the best.</div>
    <div class="code-block" style="margin-top:6px;font-size:.72rem;">P(candidate i hired) = 1 / i</div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">Add Them Up</div>
    <div class="code-block" style="margin-top:6px;font-size:.72rem;">
      E[hires] = 1/1 + 1/2 + 1/3 + … + 1/n<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;≈ ln n &nbsp;&nbsp;<span style="color:#7A7A7A;">// harmonic series</span>
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">Example — 5 Candidates</div>

  <div v-after class="arr-strip-with-idx">
    <div class="arr-strip">
      <div class="arr-cell">1</div>
      <div class="arr-cell">0.5</div>
      <div class="arr-cell">0.33</div>
      <div class="arr-cell">0.25</div>
      <div class="arr-cell">0.2</div>
    </div>
    <div class="idx-row">
      <div>C1</div><div>C2</div><div>C3</div><div>C4</div><div>C5</div>
    </div>
  </div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>Sum = 2.28.</strong> On average only about <strong>2–3 hires</strong> out of 5, not 5. For 1,000 candidates: about <strong>7.5 hires</strong>.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Takeaway:</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-red">Worst: O(n)</span>
      <span class="pill pill-green">Average: O(log n)</span>
      <span class="pill pill-blue">Assumes random order</span>
    </div>
  </div>
</div>

</div>

</div>
  </template>
</Slide2>