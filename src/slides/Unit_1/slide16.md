<!-- ============ SLIDE 6 : Omega, Theta, little-o ============ -->
<Slide2 topic="Asymptotic Notations">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Big-<span class="highlight">Ω</span>, Big-<span class="highlight">Θ</span> and the Little Ones</div>

<div class="g3" style="gap:10px;align-items:stretch;">
  <div v-click class="card card-blue">
    <div class="slide-h3">O — Upper Bound</div>
    <div class="mono" style="font-size:.7rem;margin:4px 0;">f(n) ≤ c·g(n)</div>
    <div class="small-text">Grows <strong>at most</strong> as fast as g.<br>3n + 2 = O(n), also O(n²)</div>
  </div>
  <div v-click class="card card-blue">
    <div class="slide-h3">Ω — Lower Bound</div>
    <div class="mono" style="font-size:.7rem;margin:4px 0;">f(n) ≥ c·g(n)</div>
    <div class="small-text">Grows <strong>at least</strong> as fast as g.<br>3n + 2 ≥ 3n for n ≥ 1 → Ω(n)</div>
  </div>
  <div v-click class="card card-red">
    <div class="slide-h3">Θ — Tight Bound</div>
    <div class="mono" style="font-size:.7rem;margin:4px 0;">c₁·g(n) ≤ f(n) ≤ c₂·g(n)</div>
    <div class="small-text">Both O and Ω.<br>3n ≤ 3n + 2 ≤ 4n for n ≥ 2 → <strong>Θ(n)</strong></div>
  </div>
</div>

<div class="g2" style="gap:14px;align-items:start;margin-top:12px;">
  <div class="flex-col">
    <div v-click class="card card-blue">
      <div class="slide-h3">Little-o and Little-ω — Strict Bounds</div>
      <div class="small-text" style="line-height:1.7;">
        <strong>o(g):</strong> grows <em>strictly slower</em>. n = o(n²), but n ≠ o(n).<br>
        <strong>ω(g):</strong> grows <em>strictly faster</em>. n² = ω(n).
      </div>
    </div>
  </div>
  <div class="flex-col">
    <div v-click class="callout callout-info">
      <div><strong>Think of numbers:</strong> O is ≤, Ω is ≥, Θ is =, o is &lt;, ω is &gt;.</div>
    </div>
    <div v-click class="card card-blue">
      <div style="display:flex;gap:6px;flex-wrap:wrap;">
        <span class="pill pill-red">O = ceiling</span>
        <span class="pill pill-green">Ω = floor</span>
        <span class="pill pill-navy">Θ = exact</span>
      </div>
    </div>
  </div>
</div>

  </template>
</Slide2>
