<!-- ============ Convex Hull — QuickHull (Divide &amp; Conquer) ============ -->
<Slide2 topic="Convex Hull Problem">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Convex Hull — <span class="highlight">QuickHull (Divide &amp; Conquer)</span></div>

<div class="g2" style="gap:14px;align-items:start;">
<div class="flex-col" style="gap:7px;">
<div v-click class="card card-blue flex-row" style="gap:10px;align-items:flex-start;padding:9px 12px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;">1</div><div><div class="slide-h3" style="font-size:.8rem;">Two Sure Points</div><div class="small-text">The leftmost and rightmost points are always on the hull. Join them — this line splits the rest into an <strong>upper</strong> and <strong>lower</strong> set.</div></div></div>
<div v-click class="card card-blue flex-row" style="gap:10px;align-items:flex-start;padding:9px 12px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;">2</div><div><div class="slide-h3" style="font-size:.8rem;">Farthest Point</div><div class="small-text">In each set, the point <strong>farthest</strong> from the line is on the hull. It forms a triangle with the line.</div></div></div>
<div v-click class="card card-blue flex-row" style="gap:10px;align-items:flex-start;padding:9px 12px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;">3</div><div><div class="slide-h3" style="font-size:.8rem;">Discard the Inside</div><div class="small-text">Points inside the triangle can never be on the hull — throw them away.</div></div></div>
<div v-click class="card card-red flex-row" style="gap:10px;align-items:flex-start;padding:9px 12px;"><div class="icon-circle ic-red" style="width:24px;height:24px;font-size:.7rem;">4</div><div><div class="slide-h3" style="font-size:.8rem;">Recurse on Both Sides</div><div class="small-text">Repeat on the two new triangle edges until no points are left outside.</div></div></div>
</div>
<div class="flex-col" style="gap:8px;">
<div v-click class="card card-blue">
<div class="slide-h3">On the 8-Point Example</div>
<div class="small-text" style="line-height:1.7;">Line (0,0) → (4,4). Upper set: (0,3), (1,2) → farthest is <strong>(0,3)</strong>. Lower set: (3,1) → <strong>(3,1)</strong>. Nothing left outside → hull is (0,0), (3,1), (4,4), (0,3).</div>
</div>
<div v-click class="section-label">Convex Hull Algorithms</div>
<table v-after class="cmp-table"><tbody>
<tr><th>Algorithm</th><th>Technique</th><th>Time</th></tr>
<tr><td>Brute force</td><td>Check every pair</td><td>O(n³)</td></tr>
<tr><td>QuickHull</td><td>Divide &amp; conquer</td><td>O(n log n) avg, O(n²) worst</td></tr>
<tr><td>Merge hull</td><td>D&amp;C: split by x, merge hulls</td><td>O(n log n)</td></tr>
<tr><td>Graham scan</td><td>Sort by angle + stack</td><td>O(n log n)</td></tr>
</tbody></table>
<div v-click class="callout callout-info" style="font-size:.68rem;">
<div><strong>Same shape as quick sort:</strong> the farthest point acts like a pivot. Good splits → n log n; lopsided ones → n².</div>
</div>
</div>
</div>

  </template>
</Slide2>
