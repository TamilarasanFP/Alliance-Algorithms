<!-- ============ SLIDE 9 : Best, Worst, Average ============ -->
<Slide2 topic="Case Analysis">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Best, Worst and <span class="highlight">Average Case</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text">
      The <strong>same algorithm</strong> can take a different number of steps on <strong style="color:var(--red);">different inputs of the same size</strong>. So we describe three cases.
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Linear Search</div>
    <div class="code-block" style="margin-top:6px;font-size:.68rem;">
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (a[i] == key) <span style="color:#C93E27;">return</span> i;<br>
      <span style="color:#C93E27;">return</span> -<span style="color:#1E7A4B;">1</span>;
    </div>
  </div>

  <div v-click class="section-label">a = {42, 17, 8, 23, 56}</div>
  <div v-after class="arr-strip-with-idx">
    <div class="arr-strip">
      <div class="arr-cell done">42</div>
      <div class="arr-cell">17</div>
      <div class="arr-cell hl2">8</div>
      <div class="arr-cell">23</div>
      <div class="arr-cell hl">56</div>
    </div>
    <div class="idx-row">
      <div>[0]</div><div>[1]</div><div>[2]</div><div>[3]</div><div>[4]</div>
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-green">
    <div class="slide-h3">Best Case — key = 42 &nbsp;<span class="mono" style="font-size:.75rem;">O(1)</span></div>
    <div class="small-text">Found at the first position. <strong>1 comparison.</strong></div>
  </div>
  <div v-click class="card card-red">
    <div class="slide-h3">Worst Case — key = 56 or 99 &nbsp;<span class="mono" style="font-size:.75rem;">O(n)</span></div>
    <div class="small-text">Last position, or not there at all. <strong>n comparisons.</strong></div>
  </div>
  <div v-click class="card card-blue">
    <div class="slide-h3">Average Case — key = 8 &nbsp;<span class="mono" style="font-size:.75rem;">O(n)</span></div>
    <div class="small-text">If every position is equally likely: (1 + 2 + … + n) / n = <strong>(n + 1) / 2</strong> comparisons.</div>
  </div>
  <div v-click class="callout callout-info">
    <div><strong>Worst case is what we quote by default.</strong> It is a guarantee: the algorithm never does worse.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
