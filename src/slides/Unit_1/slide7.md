<!-- ============ SLIDE 7 : Probabilistic Analysis — Hiring Problem ============ -->
<Slide2 topic="Probabilistic Analysis">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">Probabilistic Analysis — <span class="highlight">The Hiring Problem</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy" style="border-radius:10px;">
    <div style="font-size:.82rem;line-height:1.6;color:var(--slate);">
      <strong style="color:var(--red);">Probabilistic analysis</strong> uses probability to find the <strong style="color:var(--green);">average (expected) cost</strong> of an algorithm, assuming the <strong>inputs arrive in random order</strong>.
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">The Story</div>
    <div class="small-text" style="margin-top:4px;">An HR manager interviews <span class="mono">n</span> candidates one per day. If today's candidate is better than the current employee, <strong>fire and hire</strong> immediately. Hiring is expensive.</div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">Algorithm</div>
    <div class="code-block" style="margin-top:6px;font-size:.7rem;">
      <span style="color:#C93E27;">int</span> best = <span style="color:#1E7A4B;">0</span>, hires = <span style="color:#1E7A4B;">0</span>;<br>
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> score : candidates)<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (score &gt; best) { best = score; hires++; }
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">Worst Order — Every Candidate Is Better</div>

  <div v-after class="arr-strip-with-idx">
    <div class="arr-strip">
      <div class="arr-cell">50</div>
      <div class="arr-cell">60</div>
      <div class="arr-cell">70</div>
      <div class="arr-cell">80</div>
      <div class="arr-cell">90</div>
    </div>
    <div class="idx-row">
      <div>Day 1</div><div>Day 2</div><div>Day 3</div><div>Day 4</div><div>Day 5</div>
    </div>
  </div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>5 hires out of 5!</strong> Worst case = <span class="mono">n</span> hires. But candidates rarely arrive in perfect increasing order.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>The real question:</strong> on <em>average</em>, over all possible orders, how many people do we hire?</div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-red">Worst: n hires</span>
      <span class="pill pill-green">Average: ? → next slide</span>
    </div>
  </div>
</div>

</div>

</div>
  </template>
</Slide2>