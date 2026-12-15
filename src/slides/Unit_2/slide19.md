<!-- ============ MCQ — Quick Check ============ -->
<Slide2 topic="Quick Check">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">MCQ — <span class="highlight">Quick Check</span></div>

<div class="g3" style="gap:10px;align-items:start;">
<div class="flex-col" style="gap:6px;">
<div class="card card-blue flex-col" style="gap:5px;padding:10px 12px;">
<div class="flex-row" style="align-items:flex-start;gap:8px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;flex-shrink:0;">1</div><div class="slide-h3" style="font-size:.76rem;">Strassen multiplies 2 × 2 blocks using how many block multiplications?</div></div>
<div class="small-text mono" style="font-size:.62rem;">A. 4 &nbsp; B. 6 &nbsp; C. 7 &nbsp; D. 8</div>
</div>
<div v-click="1" class="callout callout-success" style="font-size:.64rem;"><div><strong>C — 7.</strong> M1 … M7 instead of 8.</div></div>
<div class="card card-blue flex-col" style="gap:5px;padding:10px 12px;">
<div class="flex-row" style="align-items:flex-start;gap:8px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;flex-shrink:0;">4</div><div class="slide-h3" style="font-size:.76rem;">Brute-force convex hull checks every pair against every point. Its time?</div></div>
<div class="small-text mono" style="font-size:.62rem;">A. O(n) &nbsp; B. O(n log n) &nbsp; C. O(n²) &nbsp; D. O(n³)</div>
</div>
<div v-click="4" class="callout callout-success" style="font-size:.64rem;"><div><strong>D — O(n³).</strong> n² pairs × n points.</div></div>
</div>

<div class="flex-col" style="gap:6px;">
<div class="card card-blue flex-col" style="gap:5px;padding:10px 12px;">
<div class="flex-row" style="align-items:flex-start;gap:8px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;flex-shrink:0;">2</div><div class="slide-h3" style="font-size:.76rem;">Time complexity of Strassen's algorithm?</div></div>
<div class="small-text mono" style="font-size:.62rem;">A. Θ(n²) &nbsp; B. Θ(n<sup>2.81</sup>) &nbsp; C. Θ(n³) &nbsp; D. Θ(n log n)</div>
</div>
<div v-click="2" class="callout callout-success" style="font-size:.64rem;"><div><strong>B — Θ(n<sup>log₂7</sup>).</strong> 7T(n/2) + n², case 1.</div></div>
<div class="card card-blue flex-col" style="gap:5px;padding:10px 12px;">
<div class="flex-row" style="align-items:flex-start;gap:8px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;flex-shrink:0;">5</div><div class="slide-h3" style="font-size:.76rem;">A topological order exists only when the graph is…</div></div>
<div class="small-text mono" style="font-size:.62rem;">A. Undirected &nbsp; B. A DAG &nbsp; C. Complete &nbsp; D. Weighted</div>
</div>
<div v-click="5" class="callout callout-success" style="font-size:.64rem;"><div><strong>B — a DAG.</strong> A cycle has no valid first vertex.</div></div>
</div>

<div class="flex-col" style="gap:6px;">
<div class="card card-blue flex-col" style="gap:5px;padding:10px 12px;">
<div class="flex-row" style="align-items:flex-start;gap:8px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;flex-shrink:0;">3</div><div class="slide-h3" style="font-size:.76rem;">Best time for closest pair using divide and conquer?</div></div>
<div class="small-text mono" style="font-size:.62rem;">A. O(n) &nbsp; B. O(n log n) &nbsp; C. O(n²) &nbsp; D. O(n³)</div>
</div>
<div v-click="3" class="callout callout-success" style="font-size:.64rem;"><div><strong>B — O(n log n).</strong> With points pre-sorted by y.</div></div>
<div class="card card-blue flex-col" style="gap:5px;padding:10px 12px;">
<div class="flex-row" style="align-items:flex-start;gap:8px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;flex-shrink:0;">6</div><div class="slide-h3" style="font-size:.76rem;">Binary search is decrease and conquer by…</div></div>
<div class="small-text mono" style="font-size:.62rem;">A. 1 &nbsp; B. a constant factor &nbsp; C. variable size &nbsp; D. none</div>
</div>
<div v-click="6" class="callout callout-success" style="font-size:.64rem;"><div><strong>B — a constant factor (2).</strong> Keeps half each step.</div></div>
</div>
</div>
<div class="callout callout-info" style="margin-top:10px;font-size:.68rem;">
<div><strong>How to run it:</strong> 30 seconds per question, fingers up for A–D, then click to reveal. Answers appear in order 1 → 6.</div>
</div>

  </template>
</Slide2>
