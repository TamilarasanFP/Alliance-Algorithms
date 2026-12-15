<!-- ============ SLIDE 12 : MCQ Round 1 ============ -->
<Slide2 topic="Quick Check">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">MCQ Round 1 — <span class="highlight">Concepts</span></div>

<div class="g3" style="gap:10px;align-items:stretch;">

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">1</div><div class="slide-h3">Which notation gives an upper bound?</div></div>
  <div class="small-text" style="line-height:1.8;">A. Ω &nbsp;&nbsp; B. Θ<br>C. O &nbsp;&nbsp;&nbsp; D. ω</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>C — Big-O.</strong> f(n) ≤ c·g(n): it caps the growth.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">2</div><div class="slide-h3">f(n) = 5n³ + 2n² + 100 is…</div></div>
  <div class="small-text" style="line-height:1.8;">A. O(n²) &nbsp;&nbsp; B. Θ(n³)<br>C. Ω(n⁴) &nbsp;&nbsp; D. O(log n)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>B — Θ(n³).</strong> Keep the biggest term, drop the 5.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">3</div><div class="slide-h3">Worst case of binary search?</div></div>
  <div class="small-text" style="line-height:1.8;">A. O(1) &nbsp;&nbsp;&nbsp;&nbsp; B. O(log n)<br>C. O(n) &nbsp;&nbsp;&nbsp;&nbsp; D. O(n log n)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>B — O(log n).</strong> Each check throws away half.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">4</div><div class="slide-h3">Space of recursive factorial?</div></div>
  <div class="small-text" style="line-height:1.8;">A. O(1) &nbsp;&nbsp;&nbsp; B. O(log n)<br>C. O(n) &nbsp;&nbsp;&nbsp; D. O(n²)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>C — O(n).</strong> n calls sit on the stack at once.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">5</div><div class="slide-h3">Insertion sort on a sorted array?</div></div>
  <div class="small-text" style="line-height:1.8;">A. O(n) &nbsp;&nbsp;&nbsp; B. O(n log n)<br>C. O(n²) &nbsp;&nbsp; D. O(1)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>A — O(n).</strong> Best case: no element moves.</div></div>
</div>

<div class="card card-red flex-col" style="gap:6px;">
  <div class="slide-h3">How to Run It</div>
  <div class="small-text">Students show A / B / C / D with fingers (1–4). Count hands, then click to reveal. Ask one wrong answer to explain their thinking.</div>
</div>

</div>

  </template>
</Slide2>
