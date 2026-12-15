<!-- ============ SLIDE 12 : MCQ Round 1 ============ -->
<Slide2 topic="Quick Check">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">MCQ Round 1 — <span class="highlight">Concepts</span></div>

<div class="g3" style="gap:10px;align-items:stretch;">

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">1</div><div class="slide-h3">Recurrence for binary search?</div></div>
  <div class="small-text mono" style="line-height:1.8;">A. T(n−1) + 1 &nbsp; B. 2T(n/2) + 1<br>C. T(n/2) + 1 &nbsp;&nbsp; D. T(n/2) + n</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>C.</strong> One call on half the array, constant extra work.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">2</div><div class="slide-h3">Master theorem can't solve…</div></div>
  <div class="small-text mono" style="line-height:1.8;">A. 2T(n/2) + n &nbsp; B. T(n−1) + 1<br>C. 4T(n/2) + n² D. T(n/2) + 1</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>B.</strong> It shrinks by subtracting 1, not dividing by b.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">3</div><div class="slide-h3">Height of the tree for 2T(n/2) + n?</div></div>
  <div class="small-text mono" style="line-height:1.8;">A. n &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; B. log₂n<br>C. n/2 &nbsp;&nbsp;&nbsp; D. 2ⁿ</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>B.</strong> Size halves each level until it reaches 1.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">4</div><div class="slide-h3">Solve T(n) = T(n−1) + 1</div></div>
  <div class="small-text mono" style="line-height:1.8;">A. O(1) &nbsp;&nbsp;&nbsp; B. O(log n)<br>C. O(n) &nbsp;&nbsp;&nbsp; D. O(n²)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>C.</strong> Unroll n times: 1 + 1 + … + 1 = n.</div></div>
</div>

<div class="card card-blue flex-col" style="gap:6px;">
  <div class="flex-row" style="align-items:center;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">5</div><div class="slide-h3">Stack space of recursive binary search?</div></div>
  <div class="small-text mono" style="line-height:1.8;">A. O(1) &nbsp;&nbsp;&nbsp; B. O(log n)<br>C. O(n) &nbsp;&nbsp;&nbsp; D. O(n log n)</div>
  <div v-click class="callout callout-success" style="font-size:.68rem;"><div><strong>B.</strong> At most log n calls open at once.</div></div>
</div>

<div class="card card-red flex-col" style="gap:6px;">
  <div class="slide-h3">How to Run It</div>
  <div class="small-text">30 seconds per question. Students hold up 1–4 fingers for A–D. Reveal, then ask a student who got it wrong to explain their reasoning.</div>
</div>

</div>

  </template>
</Slide2>
