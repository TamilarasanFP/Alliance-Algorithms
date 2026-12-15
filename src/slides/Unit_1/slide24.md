<!-- ============ SLIDE 15 : True or False ============ -->
<Slide2 topic="Quick Check">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">True or <span class="highlight">False ?</span></div>

<div class="flex-col" style="gap:8px;">

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>1.</strong> An O(n) algorithm is always faster than an O(n²) one.</div>
  <div v-click class="small-text"><span class="badge-hard">False</span> &nbsp;For small n, constants win: 100n is slower than n² until n = 100.</div>
</div>

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>2.</strong> If f(n) = Θ(g(n)), then f(n) = O(g(n)).</div>
  <div v-click class="small-text"><span class="badge-easy">True</span> &nbsp;Θ means both O and Ω hold.</div>
</div>

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>3.</strong> Best case and Big-Ω mean the same thing.</div>
  <div v-click class="small-text"><span class="badge-hard">False</span> &nbsp;A case picks the input; Ω is a bound on growth.</div>
</div>

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>4.</strong> 2<sup>n+1</sup> = O(2ⁿ).</div>
  <div v-click class="small-text"><span class="badge-easy">True</span> &nbsp;2<sup>n+1</sup> = 2 · 2ⁿ, and constants vanish.</div>
</div>

<div class="card card-blue g2" style="grid-template-columns:1.25fr 1fr;align-items:center;gap:12px;padding:10px 14px;">
  <div class="small-text"><strong>5.</strong> An algorithm with no new arrays always uses O(1) space.</div>
  <div v-click class="small-text"><span class="badge-hard">False</span> &nbsp;Recursion uses the call stack — factorial is O(n).</div>
</div>

<div v-click class="callout callout-info">
  <div><strong>Run it as a stand-up vote:</strong> stand for True, sit for False. Click to reveal after each vote.</div>
</div>

</div>

  </template>
</Slide2>
