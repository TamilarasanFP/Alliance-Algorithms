<!-- ============ Insertion Sort as Decrease and Conquer ============ -->
<Slide2 topic="Decrease and Conquer">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Insertion Sort as <span class="highlight">Decrease and Conquer</span></div>

<div class="g2" style="gap:14px;align-items:start;">
<div class="flex-col" style="gap:10px;">
<div v-click class="card-navy">
<div class="body-text"><strong>Decrease by one:</strong> assume A[0 … n−2] is already sorted. Then sorting A[0 … n−1] only needs one more step — <strong style="color:var(--red);">insert A[n−1]</strong> into its right place.</div>
</div>
<div v-click class="card card-blue">
<div class="slide-h3">Recursive View (Top-Down)</div>
<div class="code-block" style="margin-top:6px;font-size:.68rem;padding:8px 12px;line-height:1.7;">
<span style="color:#C93E27;">void</span> insertionSort(<span style="color:#C93E27;">int</span>[] a, <span style="color:#C93E27;">int</span> n) {<br>
&nbsp;&nbsp;<span style="color:#C93E27;">if</span> (n &lt;= <span style="color:#1E7A4B;">1</span>) <span style="color:#C93E27;">return</span>;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// 1 item is sorted</span><br>
&nbsp;&nbsp;insertionSort(a, n - <span style="color:#1E7A4B;">1</span>);&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// DECREASE + SOLVE</span><br>
&nbsp;&nbsp;insertLast(a, n);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// EXTEND: insert a[n-1]</span><br>
}
</div>
<div class="small-text" style="margin-top:4px;">The usual loop version is the same idea done <strong>bottom-up</strong>: grow the sorted part one element at a time.</div>
</div>
</div>
<div class="flex-col" style="gap:8px;">
<div v-click class="card card-blue">
<div class="slide-h3">Recurrence</div>
<div class="mono" style="font-size:.8rem;margin:4px 0;">T(n) = T(n − 1) + (cost of inserting 1 item)</div>
<div class="small-text">Worst case: inserting shifts up to n−1 items → T(n−1) + (n−1) → <strong>n(n−1)/2 = Θ(n²)</strong> (back substitution).</div>
</div>
<div v-click class="section-label">Cost by Input</div>
<table v-after class="cmp-table"><tbody>
<tr><th>Input</th><th>Insert cost</th><th>Total</th></tr>
<tr><td>Already sorted</td><td>1 comparison</td><td>Θ(n)</td></tr>
<tr><td>Random</td><td>~ i/2 shifts</td><td>Θ(n²), ~ n²/4</td></tr>
<tr><td>Reverse sorted</td><td>i shifts</td><td>Θ(n²), n(n−1)/2</td></tr>
</tbody></table>
<div v-click class="card card-red">
<div class="small-text"><strong>Live demo:</strong> open the <strong>Insertion Sort visualiser</strong> and try <span class="mono">10 20 30 40</span> (best) vs <span class="mono">40 30 20 10</span> (worst).</div>
</div>
</div>
</div>

  </template>
</Slide2>
