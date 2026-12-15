<!-- ============ SLIDE 3 : Back Substitution ============ -->
<Slide2 topic="Substitution Method">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Substitution Method — <span class="highlight">Unroll It</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text"><strong style="color:var(--red);">Back substitution</strong> (iteration): replace T(·) by its own definition again and again until you see the pattern after <strong>k</strong> steps, then pick k to hit the base case.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Example 1 — T(n) = T(n−1) + n</div>
    <div class="code-block" style="margin-top:6px;font-size:.68rem;">
      T(n) = T(n−1) + n<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= T(n−2) + (n−1) + n<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= T(n−3) + (n−2) + (n−1) + n<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= T(1) + 2 + 3 + … + n<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= <strong>n(n+1)/2</strong> &nbsp;<span style="color:#7A7A7A;">// with T(1) = 1</span>
    </div>
    <div class="small-text" style="margin-top:6px;">→ <strong>O(n²)</strong>. This is recursive selection sort.</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">Example 2 — T(n) = T(n/2) + 1</div>
    <div class="code-block" style="margin-top:6px;font-size:.68rem;">
      T(n) = T(n/2) + 1<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= T(n/4) + 1 + 1<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= T(n/8) + 3<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= T(n/2<sup>k</sup>) + k
    </div>
    <div class="small-text" style="margin-top:6px;">Stop when n/2<sup>k</sup> = 1 → <strong>k = log₂n</strong> → T(n) = 1 + log₂n → <strong>O(log n)</strong>. This is binary search.</div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3">The Key Step</div>
    <div class="small-text">Write the <strong>k-th</strong> line in general form, then set the argument equal to the base case and solve for k.</div>
  </div>

  <div v-click class="callout callout-info">
    <div><strong>Works best for "subtract" recurrences</strong> and simple divide ones. For messier ones, use a tree or the master theorem.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
