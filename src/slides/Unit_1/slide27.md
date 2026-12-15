<!-- ============ SLIDE 2 : Code to Recurrence ============ -->
<Slide2 topic="Recurrence Relations">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">From Code to <span class="highlight">Recurrence</span></div>

<div class="g2" style="gap:12px;align-items:start;">

<div v-click class="card card-blue">
  <div class="slide-h3">Binary Search</div>
  <div class="code-block" style="margin-top:6px;font-size:.64rem;">
    <span style="color:#C93E27;">int</span> mid = (lo + hi) / <span style="color:#1E7A4B;">2</span>;<br>
    <span style="color:#C93E27;">if</span> (a[mid] &lt; key) <span style="color:#C93E27;">return</span> bs(a, mid+<span style="color:#1E7A4B;">1</span>, hi, key);<br>
    <span style="color:#C93E27;">else</span> <span style="color:#C93E27;">return</span> bs(a, lo, mid-<span style="color:#1E7A4B;">1</span>, key);
  </div>
  <div class="small-text" style="margin-top:6px;">1 call on half + constant work → <span class="mono"><strong>T(n) = T(n/2) + c</strong></span></div>
</div>

<div v-click class="card card-blue">
  <div class="slide-h3">Merge Sort</div>
  <div class="code-block" style="margin-top:6px;font-size:.64rem;">
    mergeSort(a, lo, mid);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// left half</span><br>
    mergeSort(a, mid+<span style="color:#1E7A4B;">1</span>, hi);&nbsp;&nbsp;<span style="color:#7A7A7A;">// right half</span><br>
    merge(a, lo, mid, hi);&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// n steps</span>
  </div>
  <div class="small-text" style="margin-top:6px;">2 calls on half + linear merge → <span class="mono"><strong>T(n) = 2T(n/2) + cn</strong></span></div>
</div>

<div v-click class="card card-blue">
  <div class="slide-h3">Tower of Hanoi</div>
  <div class="code-block" style="margin-top:6px;font-size:.64rem;">
    hanoi(n-<span style="color:#1E7A4B;">1</span>, from, via, to);<br>
    move(from, to);<br>
    hanoi(n-<span style="color:#1E7A4B;">1</span>, via, to, from);
  </div>
  <div class="small-text" style="margin-top:6px;">2 calls on n−1 + 1 move → <span class="mono"><strong>T(n) = 2T(n−1) + c</strong></span></div>
</div>

<div v-click class="card card-blue">
  <div class="slide-h3">Naive Fibonacci</div>
  <div class="code-block" style="margin-top:6px;font-size:.64rem;">
    <span style="color:#C93E27;">if</span> (n &lt;= <span style="color:#1E7A4B;">1</span>) <span style="color:#C93E27;">return</span> n;<br>
    <span style="color:#C93E27;">return</span> fib(n-<span style="color:#1E7A4B;">1</span>) + fib(n-<span style="color:#1E7A4B;">2</span>);
  </div>
  <div class="small-text" style="margin-top:6px;">2 calls of different sizes → <span class="mono"><strong>T(n) = T(n−1) + T(n−2) + c</strong></span></div>
</div>

</div>

<div v-click class="callout callout-info" style="margin-top:10px;">
  <div><strong>Two families:</strong> "subtract" recurrences shrink by 1 (<span class="mono">T(n−1)</span>); "divide" recurrences shrink by a factor (<span class="mono">T(n/b)</span>). The master theorem handles only the divide family.</div>
</div>

  </template>
</Slide2>
