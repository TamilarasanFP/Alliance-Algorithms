<!-- ============ SLIDE 7 : Master Theorem ============ -->
<Slide2 topic="Master Theorem">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">The <span class="highlight">Master Theorem</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text">For recurrences of the form</div>
    <div class="mono" style="font-size:.95rem;margin:6px 0;"><strong>T(n) = a · T(n/b) + f(n)</strong></div>
    <div class="small-text">a ≥ 1 sub-problems, each of size n/b (b &gt; 1), plus f(n) work to split and combine.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">The One Number to Compute</div>
    <div class="mono" style="font-size:.85rem;margin:4px 0;">n<sup>log<sub>b</sub> a</sup></div>
    <div class="small-text">= total work done by the <strong>leaves</strong> of the tree. Compare it with f(n), the work at the <strong>root</strong>.</div>
  </div>

  <div v-click class="callout callout-info">
    <div><strong>Whichever is bigger wins.</strong> If they tie, multiply by log n.</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">The Three Cases</div>
  <table v-after class="cmp-table">
    <tr><th>Case</th><th>If f(n) is…</th><th>Then T(n) =</th></tr>
    <tr><td><strong>1</strong> Leaves win</td><td>O(n<sup>log<sub>b</sub>a − ε</sup>)</td><td>Θ(n<sup>log<sub>b</sub>a</sup>)</td></tr>
    <tr><td><strong>2</strong> Tie</td><td>Θ(n<sup>log<sub>b</sub>a</sup>)</td><td>Θ(n<sup>log<sub>b</sub>a</sup> log n)</td></tr>
    <tr><td><strong>3</strong> Root wins</td><td>Ω(n<sup>log<sub>b</sub>a + ε</sup>)*</td><td>Θ(f(n))</td></tr>
  </table>
  <div v-after class="small-text" style="color:var(--muted);font-style:italic;">ε &gt; 0. * Case 3 also needs a·f(n/b) ≤ c·f(n) for some c &lt; 1.</div>

  <div v-click class="card card-red">
    <div class="slide-h3">Shortcut When f(n) = Θ(n<sup>d</sup>)</div>
    <div class="small-text" style="line-height:1.75;">
      d &lt; log<sub>b</sub>a → <strong>Θ(n<sup>log<sub>b</sub>a</sup>)</strong><br>
      d = log<sub>b</sub>a → <strong>Θ(n<sup>d</sup> log n)</strong><br>
      d &gt; log<sub>b</sub>a → <strong>Θ(n<sup>d</sup>)</strong>
    </div>
  </div>
</div>

</div>

  </template>
</Slide2>
