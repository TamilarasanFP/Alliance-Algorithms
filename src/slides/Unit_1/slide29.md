<!-- ============ SLIDE 4 : Guess and Verify ============ -->
<Slide2 topic="Substitution Method">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Substitution Method — <span class="highlight">Guess &amp; Prove</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text">The formal version: <strong>1. Guess</strong> the answer. <strong>2. Prove</strong> it by mathematical induction. <strong>3. Find</strong> the constants that make the proof work.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Solve T(n) = 2T(n/2) + n</div>
    <div class="small-text" style="line-height:1.7;margin-top:4px;">
      <strong>Guess:</strong> T(n) ≤ c · n log n &nbsp;(merge sort shape)<br>
      <strong>Assume</strong> it holds for n/2:<br>
      <span class="mono">T(n/2) ≤ c(n/2) log(n/2)</span>
    </div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3">Substitute and Simplify</div>
    <div class="code-block" style="margin-top:6px;font-size:.66rem;">
      T(n) ≤ 2 · c(n/2) log(n/2) + n<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= cn (log n − 1) + n<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= cn log n − cn + n<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;≤ <strong>cn log n</strong> &nbsp;&nbsp;<span style="color:#7A7A7A;">// true when c ≥ 1</span>
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="callout callout-success">
    <div><strong>Proved:</strong> T(n) = O(n log n) with c ≥ 1 (logs base 2). Check the base case for some small n₀ to finish the induction.</div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3">Common Trap — Wrong Guess "Proves" Wrong</div>
    <div class="small-text" style="line-height:1.65;">Guess T(n) ≤ cn:<br>
      <span class="mono">T(n) ≤ 2c(n/2) + n = cn + n</span><br>
      cn + n is <strong>not</strong> ≤ cn. The proof fails, so O(n) is wrong. Writing "= O(n)" at the end is a classic mistake — you must reach the <strong>exact</strong> form you guessed.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Where good guesses come from:</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-blue">Similar known recurrence</span>
      <span class="pill pill-green">A recursion tree</span>
    </div>
  </div>
</div>

</div>

  </template>
</Slide2>
