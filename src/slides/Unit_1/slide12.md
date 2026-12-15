<!-- ============ SLIDE 2 : Time Complexity ============ -->
<Slide2 topic="Time Complexity">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Time Complexity — <span class="highlight">Count the Steps</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text">
      <strong style="color:var(--red);">Time complexity</strong> is the number of <strong>basic operations</strong> (compare, add, assign) an algorithm performs, written as a function of input size <span class="mono">n</span>.
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Sum of an Array</div>
    <div class="code-block" style="margin-top:6px;font-size:.7rem;">
      <span style="color:#C93E27;">int</span> sum = <span style="color:#1E7A4B;">0</span>;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// line 1</span><br>
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// line 2</span><br>
      &nbsp;&nbsp;sum += a[i];&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// line 3</span><br>
      <span style="color:#C93E27;">return</span> sum;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// line 4</span>
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">Step Count Table</div>
  <table v-after class="trace-table">
    <tr><th>Line</th><th>Runs</th><th>Why</th></tr>
    <tr><td>1</td><td>1</td><td>one assignment</td></tr>
    <tr><td>2</td><td>n + 1</td><td>n true checks + 1 false</td></tr>
    <tr><td>3</td><td>n</td><td>once per element</td></tr>
    <tr><td>4</td><td>1</td><td>one return</td></tr>
    <tr><td class="hl">Total</td><td class="hl">2n + 3</td><td class="hl">grows with n</td></tr>
  </table>

  <div v-click class="callout callout-info">
    <div><strong>T(n) = 2n + 3.</strong> For large n the <span class="mono">+3</span> and the <span class="mono">2</span> don't matter. It grows <strong>linearly</strong>, so we write <strong>O(n)</strong>.</div>
  </div>

  <div v-click class="card card-red">
    <div class="small-text"><strong>Rule of thumb:</strong> find the line that runs the most times. Its count decides the complexity.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
