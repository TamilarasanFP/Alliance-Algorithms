<!-- ============ SLIDE 10 : Cases Across Algorithms ============ -->
<Slide2 topic="Case Analysis">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Cases Across <span class="highlight">Common Algorithms</span></div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1.45fr 1fr;">

<div class="flex-col">
  <div v-click class="section-label">Time and Space</div>
  <table v-after class="cmp-table">
    <tr><th>Algorithm</th><th>Best</th><th>Average</th><th>Worst</th><th>Space</th></tr>
    <tr><td>Linear Search</td><td>O(1)</td><td>O(n)</td><td>O(n)</td><td>O(1)</td></tr>
    <tr><td>Binary Search</td><td>O(1)</td><td>O(log n)</td><td>O(log n)</td><td>O(1)</td></tr>
    <tr><td>Bubble Sort*</td><td>O(n)</td><td>O(n²)</td><td>O(n²)</td><td>O(1)</td></tr>
    <tr><td>Insertion Sort</td><td>O(n)</td><td>O(n²)</td><td>O(n²)</td><td>O(1)</td></tr>
    <tr><td>Quick Sort</td><td>O(n log n)</td><td>O(n log n)</td><td>O(n²)</td><td>O(log n)</td></tr>
    <tr><td>Merge Sort</td><td>O(n log n)</td><td>O(n log n)</td><td>O(n log n)</td><td>O(n)</td></tr>
  </table>
  <div v-after class="small-text" style="color:var(--muted);font-style:italic;">* with the "no swaps → stop" check</div>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">Read the Table</div>
    <div class="small-text">Insertion sort is <strong>O(n)</strong> on already-sorted data, so it beats merge sort there. Quick sort is fast on average but <strong>O(n²)</strong> on a bad pivot.</div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3">Common Mistake</div>
    <div class="small-text">Best case ≠ Ω and worst case ≠ O. Cases pick <strong>which input</strong>; notations describe <strong>how a function grows</strong>. The worst case itself can be written in O, Ω or Θ.</div>
  </div>

  <div v-click class="callout callout-info">
    <div><strong>Time vs space:</strong> merge sort guarantees O(n log n) but pays O(n) extra memory.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
