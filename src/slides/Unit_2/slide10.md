<!-- ============ Closest Pair — Divide and Conquer ============ -->
<Slide2 topic="Closest Pair Problem">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Closest Pair — <span class="highlight">Divide and Conquer</span></div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1fr;">
<div class="flex-col" style="gap:7px;">
<div v-click class="card card-blue flex-row" style="gap:10px;align-items:flex-start;padding:9px 12px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;">1</div><div><div class="slide-h3" style="font-size:.8rem;">Sort &amp; Divide</div><div class="small-text">Sort points by x. Split at the middle x into a left and right half.</div></div></div>
<div v-click class="card card-blue flex-row" style="gap:10px;align-items:flex-start;padding:9px 12px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;">2</div><div><div class="slide-h3" style="font-size:.8rem;">Conquer</div><div class="small-text">Recursively find the closest distance in each half: <strong>dL</strong> and <strong>dR</strong>. Let <strong>d = min(dL, dR)</strong>.</div></div></div>
<div v-click class="card card-blue flex-row" style="gap:10px;align-items:flex-start;padding:9px 12px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;">3</div><div><div class="slide-h3" style="font-size:.8rem;">Check the Strip</div><div class="small-text">The closest pair might cross the line. Only points within <strong>d</strong> of the line can beat d — the red strip.</div></div></div>
<div v-click class="card card-red flex-row" style="gap:10px;align-items:flex-start;padding:9px 12px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;">4</div><div><div class="slide-h3" style="font-size:.8rem;">Combine</div><div class="small-text">Sort strip points by y. Each needs comparing with at most the <strong>next 7</strong> — so the strip costs O(n), not O(n²).</div></div></div>
</div>
<div class="flex-col" style="gap:8px;">
<div v-click class="card card-blue" style="padding:10px;">
<svg viewBox="0 0 300 175" style="width:100%;height:auto;max-height:135px;display:block;" xmlns="http://www.w3.org/2000/svg">
<rect x="128" y="8" width="44" height="150" fill="#FDEDE9"/>
<line x1="150" y1="8" x2="150" y2="158" stroke="#F05136" stroke-width="2" stroke-dasharray="5 4"/>
<text x="150" y="172" text-anchor="middle" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#C93E27;">dividing line x = mid</text>
<text x="128" y="20" text-anchor="end" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:800;fill:#C93E27;">d</text>
<text x="172" y="20" text-anchor="start" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:800;fill:#C93E27;">d</text>
<circle cx="30" cy="40" r="5" fill="#141414"/>
<circle cx="60" cy="110" r="5" fill="#141414"/>
<circle cx="95" cy="70" r="5" fill="#141414"/>
<circle cx="120" cy="130" r="5" fill="#141414"/>
<circle cx="140" cy="60" r="5" fill="#F05136"/>
<circle cx="160" cy="95" r="5" fill="#F05136"/>
<circle cx="185" cy="30" r="5" fill="#141414"/>
<circle cx="215" cy="120" r="5" fill="#141414"/>
<circle cx="255" cy="60" r="5" fill="#141414"/>
<circle cx="280" cy="140" r="5" fill="#141414"/>
<text x="70" y="150" text-anchor="middle" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#3A3A3A;">left half → dL</text>
<text x="230" y="150" text-anchor="middle" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#3A3A3A;">right half → dR</text>
</svg>
</div>
<div v-click class="section-label">Running Time</div>
<table v-after class="cmp-table"><tbody>
<tr><th>Method</th><th>Recurrence</th><th>Time</th></tr>
<tr><td>Brute force</td><td>—</td><td>O(n²)</td></tr>
<tr><td>D&amp;C, sort strip each time</td><td>2T(n/2) + n log n</td><td>O(n log² n)</td></tr>
<tr><td>D&amp;C, points pre-sorted by y</td><td>2T(n/2) + n</td><td><strong>O(n log n)</strong></td></tr>
</tbody></table>
</div>
</div>

  </template>
</Slide2>
