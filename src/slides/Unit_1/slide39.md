<!-- ============ SLIDE 15 : True or False ============ -->
<Slide2 topic="Quick Check">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">True or <span class="highlight">False ?</span></div>

<div class="flex-col" style="gap:8px;">

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>1.</strong> Every recurrence can be solved with the master theorem.</div>
  <div v-click class="small-text"><span class="badge-hard">False</span> &nbsp;Only a·T(n/b) + f(n), and not the gap cases.</div>
</div>

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>2.</strong> In the tree for 2T(n/2) + n, every level costs n.</div>
  <div v-click class="small-text"><span class="badge-easy">True</span> &nbsp;2<sup>i</sup> nodes × n/2<sup>i</sup> each = n.</div>
</div>

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>3.</strong> T(n) = 2T(n−1) + 1 is O(n).</div>
  <div v-click class="small-text"><span class="badge-hard">False</span> &nbsp;Level costs double: 1 + 2 + 4 + … = 2ⁿ − 1 → O(2ⁿ).</div>
</div>

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>4.</strong> A recursive function's stack space equals its total number of calls.</div>
  <div v-click class="small-text"><span class="badge-hard">False</span> &nbsp;It equals the deepest chain — fib has 2ⁿ-ish calls but depth n.</div>
</div>

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>5.</strong> In guess &amp; prove, reaching "cn + n ≤ cn" means the guess was wrong.</div>
  <div v-click class="small-text"><span class="badge-easy">True</span> &nbsp;You must reach the exact guessed form, not "= O(n)".</div>
</div>

<div v-click class="callout callout-info">
  <div><strong>Stand-up vote:</strong> stand for True, sit for False. Click to reveal after each vote.</div>
</div>

</div>

  </template>
</Slide2>
