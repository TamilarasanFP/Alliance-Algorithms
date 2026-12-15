<!-- ============ SLIDE 4 : Problem-Solving Steps ============ -->
<Slide2 topic="Algorithmic Problem Solving">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">Fundamentals of <span class="highlight">Algorithmic Problem Solving</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy" style="border-radius:10px;">
    <div style="font-size:.82rem;line-height:1.6;color:var(--slate);">
      Good programmers don't start by typing code. They follow a <strong style="color:var(--red);">sequence of decisions</strong> that takes a problem to a <strong style="color:var(--green);">correct, efficient program</strong>.
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Think Before You Design</div>
    <div class="small-text" style="margin-top:4px;line-height:1.7;">
      <strong>1.</strong> Understand the problem (inputs, outputs, edge cases)<br>
      <strong>2.</strong> Know the machine — sequential or parallel?<br>
      <strong>3.</strong> Exact answer or approximate answer?<br>
      <strong>4.</strong> Choose the data structure
    </div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">Design &amp; Write</div>
    <div class="small-text" style="margin-top:4px;line-height:1.7;">
      <strong>5.</strong> Pick a design technique (brute force, divide &amp; conquer, greedy, DP…)<br>
      <strong>6.</strong> Specify it — pseudocode or flowchart
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-red">
    <div class="slide-h3" style="color:var(--red-dark);">Verify &amp; Build</div>
    <div class="small-text" style="margin-top:4px;line-height:1.7;">
      <strong>7.</strong> Prove correctness — right output for <em>every</em> valid input<br>
      <strong>8.</strong> Analyse — time and space efficiency<br>
      <strong>9.</strong> Code it and test it
    </div>
  </div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>It's a loop, not a line.</strong> If analysis (step 8) shows it's too slow, go back to step 4 or 5 and redesign.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Where students usually skip:</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-red">Step 1 — edge cases</span>
      <span class="pill pill-blue">Step 7 — correctness</span>
      <span class="pill pill-green">Step 8 — analysis</span>
    </div>
  </div>
</div>

</div>

</div>
  </template>
</Slide2>