<!-- ============ SLIDE 1 : Why Analyse ============ -->
<Slide2 topic="Algorithm Analysis">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Why Measure an <span class="highlight">Algorithm ?</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text">
      Seconds depend on the <strong>laptop, language and load</strong>. So we measure how the <strong style="color:var(--red);">number of steps grows</strong> as the input size <span class="mono">n</span> grows. That number is the same on every machine.
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Way 1 — Loop (Sum 1 to n)</div>
    <div class="code-block" style="margin-top:6px;font-size:.7rem;">
      <span style="color:#C93E27;">int</span> sum = <span style="color:#1E7A4B;">0</span>;<br>
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">1</span>; i &lt;= n; i++) sum += i;
    </div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3">Way 2 — Formula</div>
    <div class="code-block" style="margin-top:6px;font-size:.7rem;">
      <span style="color:#C93E27;">int</span> sum = n * (n + <span style="color:#1E7A4B;">1</span>) / <span style="color:#1E7A4B;">2</span>;
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">Steps Needed as n Grows</div>
  <table v-after class="cmp-table">
    <tr><th>n</th><th>Way 1 (loop)</th><th>Way 2 (formula)</th></tr>
    <tr><td>10</td><td>10 additions</td><td>3 operations</td></tr>
    <tr><td>1,000</td><td>1,000 additions</td><td>3 operations</td></tr>
    <tr><td>1,000,000</td><td>1,000,000 additions</td><td>3 operations</td></tr>
  </table>

  <div v-click class="callout callout-info">
    <div><strong>Same answer, very different growth.</strong> Way 1 grows with n, Way 2 never grows. Analysis tells you this <em>before</em> you run anything.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Two things we measure:</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-red">Time — steps</span>
      <span class="pill pill-blue">Space — memory</span>
    </div>
  </div>
</div>

</div>

  </template>
</Slide2>
