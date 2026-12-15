<!-- ============ SLIDE 8 : Analysing Loops ============ -->
<Slide2 topic="Time Complexity">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Reading Complexity <span class="highlight">from Loops</span></div>

<div class="g2" style="gap:12px;align-items:start;">

<div v-click class="card card-blue">
  <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3">Single Loop</div><span class="pill pill-blue" style="text-transform:none;">O(n)</span></div>
  <div class="code-block" style="margin-top:6px;font-size:.68rem;">
    <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
    &nbsp;&nbsp;count++;&nbsp;&nbsp;<span style="color:#7A7A7A;">// runs n times</span>
  </div>
</div>

<div v-click class="card card-blue">
  <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3">Nested Loops</div><span class="pill pill-blue" style="text-transform:none;">O(n²)</span></div>
  <div class="code-block" style="margin-top:6px;font-size:.68rem;">
    <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
    &nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">0</span>; j &lt; n; j++) count++;
  </div>
</div>

<div v-click class="card card-red">
  <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3">Halving Loop</div><span class="pill pill-red" style="text-transform:none;">O(log n)</span></div>
  <div class="code-block" style="margin-top:6px;font-size:.68rem;">
    <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = n; i &gt; <span style="color:#1E7A4B;">1</span>; i = i / <span style="color:#1E7A4B;">2</span>)<br>
    &nbsp;&nbsp;count++;&nbsp;&nbsp;<span style="color:#7A7A7A;">// 16 → 8 → 4 → 2 → stop: 4 steps</span>
  </div>
</div>

<div v-click class="card card-blue">
  <div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3">Triangle Loop</div><span class="pill pill-blue" style="text-transform:none;">O(n²)</span></div>
  <div class="code-block" style="margin-top:6px;font-size:.68rem;">
    <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
    &nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">0</span>; j &lt; i; j++) count++;
  </div>
</div>

</div>

<div v-click class="callout callout-info" style="margin-top:10px;">
  <div><strong>Triangle loop:</strong> 0 + 1 + 2 + … + (n−1) = n(n−1)/2. Half of n², but halving is a constant, so it is still <strong>O(n²)</strong>.</div>
</div>

  </template>
</Slide2>
