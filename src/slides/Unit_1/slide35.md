<!-- ============ SLIDE 10 : Summary / Recursion Space ============ -->
<Slide2 topic="Recursive Algorithms">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Recursion Costs <span class="highlight">Space Too</span> — and a Recap</div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text">Every call waiting for a result sits on the <strong>call stack</strong>. Space = <strong style="color:var(--red);">deepest chain of calls</strong> × space per call — not the total number of calls.</div>
  </div>

  <div v-click class="section-label">Time vs Stack Space</div>
  <table v-after class="cmp-table">
    <tr><th>Algorithm</th><th>Time</th><th>Stack depth</th></tr>
    <tr><td>Factorial</td><td>Θ(n)</td><td>n</td></tr>
    <tr><td>Binary search (recursive)</td><td>Θ(log n)</td><td>log n</td></tr>
    <tr><td>Merge sort</td><td>Θ(n log n)</td><td>log n (+ n for merge buffer)</td></tr>
    <tr><td>Naive Fibonacci</td><td>Θ(φⁿ) ≈ 1.618ⁿ</td><td>n</td></tr>
  </table>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">Recap — 4 Ways to Solve T(n)</div>
    <div class="small-text" style="line-height:1.75;">
      <strong>Back substitution:</strong> unroll k times, set base case, solve for k<br>
      <strong>Guess &amp; prove:</strong> guess, prove exact form by induction<br>
      <strong>Recursion tree:</strong> cost per level × number of levels<br>
      <strong>Master theorem:</strong> compare f(n) with n<sup>log<sub>b</sub>a</sup>
    </div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3">Fibonacci Fact</div>
    <div class="small-text">Fibonacci makes 2ⁿ-ish calls in time but only <strong>n</strong> are ever on the stack together — the left branch finishes before the right one starts.</div>
  </div>

  <div v-click class="callout callout-info">
    <div><strong>Deep recursion = StackOverflowError.</strong> Java's default stack runs out somewhere around 10<sup>4</sup>–10<sup>5</sup> frames.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
