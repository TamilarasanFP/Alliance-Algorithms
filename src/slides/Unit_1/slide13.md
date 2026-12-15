<!-- ============ SLIDE 3 : Space Complexity ============ -->
<Slide2 topic="Space Complexity">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Space Complexity — <span class="highlight">Count the Memory</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text">
      <strong style="color:var(--red);">Space complexity</strong> is the extra memory an algorithm needs as <span class="mono">n</span> grows.<br>
      <strong>S(n) = Fixed part + Variable part</strong>
    </div>
  </div>

  <div v-click class="g2" style="gap:8px;">
    <div class="card card-blue">
      <div class="slide-h3">Fixed Part</div>
      <div class="small-text">Simple variables and constants. Same size for any n.</div>
    </div>
    <div class="card card-blue">
      <div class="slide-h3">Variable Part</div>
      <div class="small-text">Arrays you create, and the recursion stack. Grows with n.</div>
    </div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3">O(1) — Sum of Array</div>
    <div class="code-block" style="margin-top:6px;font-size:.68rem;">
      <span style="color:#C93E27;">int</span> sum = <span style="color:#1E7A4B;">0</span>;&nbsp;&nbsp;<span style="color:#7A7A7A;">// only sum and i, whatever n is</span><br>
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++) sum += a[i];
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">O(n) — Copy of Array</div>
    <div class="code-block" style="margin-top:6px;font-size:.68rem;">
      <span style="color:#C93E27;">int</span>[] b = <span style="color:#C93E27;">new int</span>[n];&nbsp;&nbsp;<span style="color:#7A7A7A;">// n new slots</span><br>
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++) b[i] = a[i];
    </div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3">O(n) — Hidden Cost of Recursion</div>
    <div class="code-block" style="margin-top:6px;font-size:.68rem;">
      <span style="color:#C93E27;">int</span> fact(<span style="color:#C93E27;">int</span> n) {<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (n &lt;= <span style="color:#1E7A4B;">1</span>) <span style="color:#C93E27;">return</span> <span style="color:#1E7A4B;">1</span>;<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">return</span> n * fact(n - <span style="color:#1E7A4B;">1</span>);&nbsp;&nbsp;<span style="color:#7A7A7A;">// n calls wait on the stack</span><br>
      }
    </div>
  </div>

  <div v-click class="callout callout-info">
    <div><strong>No array, still O(n) space.</strong> <span class="mono">fact(5)</span> keeps 5 calls open on the stack at once.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
