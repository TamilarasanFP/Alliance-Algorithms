<!-- ============ SLIDE 4 : Growth Rates ============ -->
<Slide2 topic="Time Complexity">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Common <span class="highlight">Growth Rates</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="section-label">Approx. Steps for Input Size n</div>
  <table v-after class="cmp-table">
    <tr><th>Order</th><th>n = 10</th><th>n = 100</th><th>n = 1,000</th></tr>
    <tr><td>O(1)</td><td>1</td><td>1</td><td>1</td></tr>
    <tr><td>O(log n)</td><td>3</td><td>7</td><td>10</td></tr>
    <tr><td>O(n)</td><td>10</td><td>100</td><td>1,000</td></tr>
    <tr><td>O(n log n)</td><td>33</td><td>664</td><td>~10,000</td></tr>
    <tr><td>O(n²)</td><td>100</td><td>10,000</td><td>1,000,000</td></tr>
    <tr><td>O(2ⁿ)</td><td>1,024</td><td>~10<sup>30</sup></td><td>~10<sup>301</sup></td></tr>
  </table>

  <div v-click class="callout callout-info">
    <div><strong>At 10<sup>8</sup> steps per second,</strong> 2<sup>100</sup> steps would take longer than the age of the universe.</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">Where You Meet Each One</div>
    <div class="small-text" style="line-height:1.75;">
      <strong>O(1)</strong> — read <span class="mono">a[5]</span><br>
      <strong>O(log n)</strong> — binary search<br>
      <strong>O(n)</strong> — find the max<br>
      <strong>O(n log n)</strong> — merge sort<br>
      <strong>O(n²)</strong> — compare every pair<br>
      <strong>O(2ⁿ)</strong> — try every subset
    </div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3">Order to Remember</div>
    <div class="mono" style="font-size:.75rem;margin-top:4px;">1 &lt; log n &lt; √n &lt; n &lt; n log n &lt; n² &lt; n³ &lt; 2ⁿ &lt; n!</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>For placement tests (n up to ~10<sup>5</sup>):</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-green" style="text-transform:none;">n log n — passes</span>
      <span class="pill pill-red" style="text-transform:none;">n² — usually times out</span>
    </div>
  </div>
</div>

</div>

  </template>
</Slide2>
