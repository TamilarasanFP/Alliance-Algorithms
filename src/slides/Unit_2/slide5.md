<!-- ============ SLIDE : Divide and Conquer ============ -->
<Slide2 topic="Divide and Conquer">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Divide and <span class="highlight">Conquer</span></div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">

<div v-click class="card-navy" style="padding:12px 14px;">
<div class="flex-row" style="align-items:center;gap:6px;">
<div class="flow-node flow-start" style="flex:1;padding:7px 4px;">1. DIVIDE<div style="font-weight:600;font-size:.58rem;opacity:.8;">split into smaller parts</div></div>
<div class="flow-arrow">→</div>
<div class="flow-node flow-cond" style="flex:1;padding:7px 4px;">2. CONQUER<div style="font-weight:600;font-size:.58rem;color:var(--muted);">solve each recursively</div></div>
<div class="flow-arrow">→</div>
<div class="flow-node flow-end" style="flex:1;padding:7px 4px;">3. COMBINE<div style="font-weight:600;font-size:.58rem;">merge the answers</div></div>
</div>
<div class="small-text" style="margin-top:8px;">Break a big problem into <strong>smaller copies of itself</strong>, solve those, then <strong>join</strong> their answers. When a part is tiny enough, solve it directly — that's the <strong>base case</strong>.</div>
</div>

<div v-click class="card card-blue" style="padding:10px 14px;">
<div class="slide-h3">The Template</div>
<div class="code-block" style="margin-top:6px;font-size:.66rem;padding:8px 12px;line-height:1.7;">
<span style="color:#C93E27;">solve</span>(problem):<br>
&nbsp;&nbsp;<span style="color:#C93E27;">if</span> problem is small: <span style="color:#C93E27;">return</span> direct answer&nbsp;&nbsp;<span style="color:#7A7A7A;">// base case</span><br>
&nbsp;&nbsp;parts = <strong>divide</strong>(problem)<br>
&nbsp;&nbsp;answers = [<span style="color:#C93E27;">solve</span>(p) <span style="color:#C93E27;">for</span> p <span style="color:#C93E27;">in</span> parts]&nbsp;&nbsp;<span style="color:#7A7A7A;">// conquer</span><br>
&nbsp;&nbsp;<span style="color:#C93E27;">return</span> <strong>combine</strong>(answers)
</div>
</div>

<div v-click class="card card-red" style="padding:10px 14px;">
<div class="slide-h3">Its Cost Is a Recurrence</div>
<div class="mono" style="font-size:.85rem;margin:4px 0;"><strong>T(n) = a · T(n/b) + f(n)</strong></div>
<div class="small-text">a parts, each of size n/b, plus f(n) to divide and combine. Solve it with the <strong>master theorem</strong>.</div>
</div>

</div>

<div class="flex-col" style="gap:8px;">

<div v-click class="section-label">Example — Merge Sort on [38, 27, 43, 3]</div>

<div v-after class="card card-blue" style="padding:8px 12px;">
<div class="flex-row" style="justify-content:space-between;align-items:center;">
<span class="pill pill-blue" style="min-width:96px;text-align:center;">Input</span>
<div class="flex-row" style="gap:3px;"><div class="arr-cell" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">38</div><div class="arr-cell" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">27</div><div class="arr-cell" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">43</div><div class="arr-cell" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">3</div></div>
<span class="small-text" style="min-width:96px;text-align:right;">n = 4</span>
</div>
</div>

<div v-click class="card card-blue" style="padding:8px 12px;">
<div class="flex-row" style="justify-content:space-between;align-items:center;">
<span class="pill pill-navy" style="min-width:96px;text-align:center;">Divide</span>
<div class="flex-row" style="gap:18px;">
<div class="flex-row" style="gap:3px;"><div class="arr-cell" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">38</div><div class="arr-cell" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">27</div></div>
<div class="flex-row" style="gap:3px;"><div class="arr-cell" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">43</div><div class="arr-cell" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">3</div></div>
</div>
<span class="small-text" style="min-width:96px;text-align:right;">2 × n/2</span>
</div>
</div>

<div v-click class="card card-blue" style="padding:8px 12px;">
<div class="flex-row" style="justify-content:space-between;align-items:center;">
<span class="pill pill-blue" style="min-width:96px;text-align:center;">Base case</span>
<div class="flex-row" style="gap:12px;"><div class="arr-cell hl2" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">38</div><div class="arr-cell hl2" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">27</div><div class="arr-cell hl2" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">43</div><div class="arr-cell hl2" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">3</div></div>
<span class="small-text" style="min-width:96px;text-align:right;">1 item = sorted</span>
</div>
</div>

<div v-click class="card card-green" style="padding:8px 12px;">
<div class="flex-row" style="justify-content:space-between;align-items:center;">
<span class="pill pill-green" style="min-width:96px;text-align:center;">Combine</span>
<div class="flex-row" style="gap:18px;">
<div class="flex-row" style="gap:3px;"><div class="arr-cell done" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">27</div><div class="arr-cell done" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">38</div></div>
<div class="flex-row" style="gap:3px;"><div class="arr-cell done" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">3</div><div class="arr-cell done" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">43</div></div>
</div>
<span class="small-text" style="min-width:96px;text-align:right;">merge pairs</span>
</div>
</div>

<div v-click class="card card-green" style="padding:8px 12px;">
<div class="flex-row" style="justify-content:space-between;align-items:center;">
<span class="pill pill-green" style="min-width:96px;text-align:center;">Combine</span>
<div class="flex-row" style="gap:3px;"><div class="arr-cell done" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">3</div><div class="arr-cell done" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">27</div><div class="arr-cell done" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">38</div><div class="arr-cell done" style="min-width:34px;height:30px;font-size:.72rem;border-radius:6px;border-right-width:2px;">43</div></div>
<span class="small-text" style="min-width:96px;text-align:right;">sorted ✔</span>
</div>
</div>

<div v-click class="callout callout-info" style="font-size:.68rem;">
<div><strong>Merge sort:</strong> a = 2, b = 2, f(n) = n → T(n) = 2T(n/2) + n = <strong>Θ(n log n)</strong>. Also D&amp;C: binary search Θ(log n), quick sort, Strassen.</div>
</div>

</div>

</div>

  </template>
</Slide2>

---

<!-- ============ SLIDE : Divide and Conquer Algorithms ============ -->
<Slide2 topic="Divide and Conquer">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Algorithms Built on <span class="highlight">Divide and Conquer</span></div>

<div class="g4" style="gap:8px;align-items:stretch;">

<div v-click class="card card-blue flex-col" style="gap:4px;padding:9px 11px;">
<div class="slide-h3" style="font-size:.82rem;">Binary Search</div>
<div class="small-text" style="color:var(--muted);">Search a sorted array</div>
<div class="small-text"><strong>D&amp;C:</strong> Check the middle, keep one half</div>
<div class="mono" style="font-size:.66rem;color:var(--ink);">T(n) = T(n/2) + 1</div>
<span class="pill pill-navy" style="text-transform:none;align-self:flex-start;">O(log n)</span>
</div>

<div v-click class="card card-red flex-col" style="gap:4px;padding:9px 11px;">
<div class="slide-h3" style="font-size:.82rem;">Merge Sort</div>
<div class="small-text" style="color:var(--muted);">Sort</div>
<div class="small-text"><strong>D&amp;C:</strong> Split in half, sort both, merge</div>
<div class="mono" style="font-size:.66rem;color:var(--ink);">T(n) = 2T(n/2) + n</div>
<span class="pill pill-navy" style="text-transform:none;align-self:flex-start;">O(n log n)</span>
</div>

<div v-click class="card card-blue flex-col" style="gap:4px;padding:9px 11px;">
<div class="slide-h3" style="font-size:.82rem;">Quick Sort</div>
<div class="small-text" style="color:var(--muted);">Sort</div>
<div class="small-text"><strong>D&amp;C:</strong> Partition around a pivot, sort both sides</div>
<div class="mono" style="font-size:.66rem;color:var(--ink);">T(n) = 2T(n/2) + n avg</div>
<span class="pill pill-navy" style="text-transform:none;align-self:flex-start;">O(n log n) avg</span>
</div>

<div v-click class="card card-blue flex-col" style="gap:4px;padding:9px 11px;">
<div class="slide-h3" style="font-size:.82rem;">Max–Min</div>
<div class="small-text" style="color:var(--muted);">Find largest & smallest</div>
<div class="small-text"><strong>D&amp;C:</strong> Solve halves, compare 2 winners</div>
<div class="mono" style="font-size:.66rem;color:var(--ink);">T(n) = 2T(n/2) + 2</div>
<span class="pill pill-navy" style="text-transform:none;align-self:flex-start;">O(n) · 3n/2 − 2 cmp</span>
</div>

<div v-click class="card card-blue flex-col" style="gap:4px;padding:9px 11px;">
<div class="slide-h3" style="font-size:.82rem;">Fast Power</div>
<div class="small-text" style="color:var(--muted);">Compute xⁿ</div>
<div class="small-text"><strong>D&amp;C:</strong> xⁿ = (x<sup>n/2</sup>)²</div>
<div class="mono" style="font-size:.66rem;color:var(--ink);">T(n) = T(n/2) + 1</div>
<span class="pill pill-navy" style="text-transform:none;align-self:flex-start;">O(log n)</span>
</div>

<div v-click class="card card-blue flex-col" style="gap:4px;padding:9px 11px;">
<div class="slide-h3" style="font-size:.82rem;">Karatsuba</div>
<div class="small-text" style="color:var(--muted);">Multiply big numbers</div>
<div class="small-text"><strong>D&amp;C:</strong> 3 half-size multiplications, not 4</div>
<div class="mono" style="font-size:.66rem;color:var(--ink);">T(n) = 3T(n/2) + n</div>
<span class="pill pill-navy" style="text-transform:none;align-self:flex-start;">O(n<sup>1.58</sup>)</span>
</div>

<div v-click class="card card-blue flex-col" style="gap:4px;padding:9px 11px;">
<div class="slide-h3" style="font-size:.82rem;">Strassen</div>
<div class="small-text" style="color:var(--muted);">Multiply matrices</div>
<div class="small-text"><strong>D&amp;C:</strong> 7 half-size products, not 8</div>
<div class="mono" style="font-size:.66rem;color:var(--ink);">T(n) = 7T(n/2) + n²</div>
<span class="pill pill-navy" style="text-transform:none;align-self:flex-start;">O(n<sup>2.81</sup>)</span>
</div>

<div v-click class="card card-blue flex-col" style="gap:4px;padding:9px 11px;">
<div class="slide-h3" style="font-size:.82rem;">Closest Pair</div>
<div class="small-text" style="color:var(--muted);">Nearest 2 points</div>
<div class="small-text"><strong>D&amp;C:</strong> Split by x, check a strip in the middle</div>
<div class="mono" style="font-size:.66rem;color:var(--ink);">T(n) = 2T(n/2) + n</div>
<span class="pill pill-navy" style="text-transform:none;align-self:flex-start;">O(n log n)*</span>
</div>

</div>

<div v-click class="callout callout-info" style="margin-top:10px;font-size:.7rem;">
<div><strong>Pattern to notice:</strong> Karatsuba and Strassen win by cutting the <strong>number of sub-problems</strong> (4 → 3, 8 → 7), not by making each one faster. In T(n) = aT(n/b) + f(n), a smaller <strong>a</strong> lowers the exponent. <span style="opacity:.7;">* with the points pre-sorted</span></div>
</div>

  </template>
</Slide2>

---

<!-- ============ SLIDE : Comparing D&C Algorithms ============ -->
<Slide2 topic="Divide and Conquer">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Where Does the <span class="highlight">Work</span> Happen?</div>

<div class="flex-col" style="gap:10px;">

<div v-click class="section-label">Divide · Conquer · Combine for Each Algorithm</div>
<table v-after class="cmp-table" style="font-size:.7rem;">
<tbody>
<tr><th>Algorithm</th><th>Divide</th><th>Conquer</th><th>Combine</th><th>Recurrence</th><th>Time</th></tr>
<tr><td><strong>Binary Search</strong></td><td>Middle index</td><td>1 half only</td><td>Nothing</td><td class="mono" style="font-size:.66rem;">T(n/2) + 1</td><td>O(log n)</td></tr>
<tr><td><strong>Merge Sort</strong></td><td>Cut in half — O(1)</td><td>Both halves</td><td>Merge — <strong>O(n)</strong></td><td class="mono" style="font-size:.66rem;">2T(n/2) + n</td><td>O(n log n)</td></tr>
<tr><td><strong>Quick Sort</strong></td><td>Partition — <strong>O(n)</strong></td><td>Both sides</td><td>Nothing</td><td class="mono" style="font-size:.66rem;">2T(n/2) + n</td><td>O(n log n) avg, O(n²) worst</td></tr>
<tr><td><strong>Max–Min</strong></td><td>Cut in half</td><td>Both halves</td><td>2 comparisons</td><td class="mono" style="font-size:.66rem;">2T(n/2) + 2</td><td>O(n)</td></tr>
<tr><td><strong>Strassen</strong></td><td>4 sub-blocks</td><td>7 products</td><td>Add blocks — O(n²)</td><td class="mono" style="font-size:.66rem;">7T(n/2) + n²</td><td>O(n<sup>2.81</sup>)</td></tr>
</tbody>
</table>

<div class="g3" style="gap:10px;align-items:stretch;">

<div v-click class="card card-blue">
<div class="slide-h3">Merge Sort — Easy Split, Hard Join</div>
<div class="small-text">Dividing is just finding the middle. All the real work is in <strong>merging</strong>. Always balanced → always O(n log n).</div>
</div>

<div v-click class="card card-red">
<div class="slide-h3">Quick Sort — Hard Split, Free Join</div>
<div class="small-text">All the work is in <strong>partitioning</strong>. After that the halves are already in place. A bad pivot makes it lopsided → O(n²).</div>
</div>

<div v-click class="card card-blue">
<div class="slide-h3">D&amp;C vs Dynamic Programming</div>
<div class="small-text">D&amp;C sub-problems are <strong>independent</strong>. If the same sub-problem repeats (like fib(n−1), fib(n−2)), store answers — that's DP.</div>
</div>

</div>

</div>

  </template>
</Slide2>