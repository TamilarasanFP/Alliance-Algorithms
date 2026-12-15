<!-- ============ SLIDE 5 : Big-O ============ -->
<Slide2 topic="Asymptotic Notations">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Asymptotic Notation — <span class="highlight">Big-O</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text">
      <strong style="color:var(--red);">Asymptotic</strong> means "as n becomes very large". We keep only the <strong>fastest-growing term</strong> and drop constants.
    </div>
    <div class="mono" style="margin-top:6px;font-size:.78rem;">3n² + 5n + 2 &nbsp;→&nbsp; n²</div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3">Big-O — Upper Bound</div>
    <div class="code-block" style="margin-top:6px;font-size:.72rem;">
      f(n) = O(g(n)) if there exist c &gt; 0 and n₀<br>
      such that f(n) ≤ c · g(n) for all n ≥ n₀
    </div>
    <div class="small-text" style="margin-top:6px;">"f grows <strong>no faster</strong> than g." The ceiling.</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">Prove: 3n + 2 = O(n)</div>
    <div class="small-text" style="line-height:1.75;margin-top:4px;">
      Pick <strong>c = 4</strong>. We need 3n + 2 ≤ 4n.<br>
      That holds when <strong>n ≥ 2</strong>, so n₀ = 2. ✔
    </div>
  </div>

  <div v-click class="section-label">Check It</div>
  <table v-after class="trace-table">
    <tr><th>n</th><th>3n + 2</th><th>4n</th><th>≤ ?</th></tr>
    <tr><td>1</td><td>5</td><td>4</td><td>✘</td></tr>
    <tr><td>2</td><td>8</td><td>8</td><td>✔</td></tr>
    <tr><td>10</td><td>32</td><td>40</td><td>✔</td></tr>
  </table>

  <div v-click class="callout callout-info">
    <div><strong>Big-O only has to hold after n₀.</strong> Small inputs don't count, which is why n = 1 failing is fine.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
