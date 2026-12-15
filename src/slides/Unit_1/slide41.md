<!-- ============ Q1 : Sum of an Array ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q1 · <span class="highlight">Sum of an Array</span></div>
  <span class="badge-easy">easy</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">int</span> sum = <span style="color:#1E7A4B;">0</span>;<br>
<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;sum += arr[i];<br>
System.out.println(sum);
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Find the loop</div><div class="small-text">i goes 0, 1, 2 … n−1, so the loop body runs <strong>n times</strong>.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Work inside</div><div class="small-text"><span class='mono'>sum += arr[i]</span> is one operation → <strong>n operations</strong>. The lines outside run once each.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Add it up</div><div class="small-text">T(n) = n + 2. For n = 8 → 8 additions. Drop the constant 2.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(n)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>One loop over n items with constant work inside is always O(n).</div>
  </div>
</div>

</div>

  </template>
</Slide2>

---

<!-- ============ Q2 : Nested Loops ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q2 · <span class="highlight">Nested Loops</span></div>
  <span class="badge-easy">easy</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">0</span>; j &lt; n; j++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;System.out.print(i * j);
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Outer loop</div><div class="small-text">i runs <strong>n times</strong>.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Inner loop</div><div class="small-text">For <em>each</em> i, j runs <strong>n times</strong>.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Multiply</div><div class="small-text">n × n = <strong>n²</strong> prints. For n = 8 → 64 prints.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(n²)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>Nested loops multiply. Two loops that both go to n give n².</div>
  </div>
</div>

</div>

  </template>
</Slide2>

---

<!-- ============ Q3 : Two Separate Loops ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q3 · <span class="highlight">Two Separate Loops</span></div>
  <span class="badge-easy">easy</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;sum += a[i];<br>
<br>
<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">0</span>; j &lt; m; j++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;sum += b[j];
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">First loop</div><div class="small-text">Runs <strong>n times</strong> over array a.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Second loop</div><div class="small-text">Starts <em>after</em> the first ends. Runs <strong>m times</strong> over array b.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Add, don't multiply</div><div class="small-text">One after another → <strong>n + m</strong>. They are different inputs, so keep both letters.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(n + m)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>Trap: writing O(n) is wrong unless you are told m ≤ n. Writing O(n·m) is wrong because the loops aren't nested.</div>
  </div>
</div>

</div>

  </template>
</Slide2>

---

<!-- ============ Q4 : Triangle Loop ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q4 · <span class="highlight">Triangle Loop</span></div>
  <span class="badge-medium">medium</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">0</span>; j &lt; i; j++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;count++;
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Inner depends on i</div><div class="small-text">When i = 0 inner runs 0 times, i = 1 → 1, i = 2 → 2 … i = n−1 → n−1.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Sum the series</div><div class="small-text">0 + 1 + 2 + … + (n−1) = <strong>n(n−1)/2</strong>. For n = 8 → 28.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Simplify</div><div class="small-text">n(n−1)/2 = ½n² − ½n. Drop ½ and the smaller term → <strong>n²</strong>.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(n²)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>Half of n² is still O(n²). Constants like ½ never change the order.</div>
  </div>
</div>

</div>

  </template>
</Slide2>

---

<!-- ============ Q5 : Halving Loop ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q5 · <span class="highlight">Halving Loop</span></div>
  <span class="badge-medium">medium</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">int</span> count = <span style="color:#1E7A4B;">0</span>;<br>
<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = n; i &gt; <span style="color:#1E7A4B;">1</span>; i = i / <span style="color:#1E7A4B;">2</span>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;count++;
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Track i</div><div class="small-text">i = n, n/2, n/4, n/8 … After k steps, i = <strong>n / 2<sup>k</sup></strong>.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Find when it stops</div><div class="small-text">Stops when n / 2<sup>k</sup> = 1 → 2<sup>k</sup> = n → <strong>k = log₂n</strong>.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Check</div><div class="small-text">n = 64 → i = 64, 32, 16, 8, 4, 2 → <strong>6 steps</strong> = log₂64.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(log n)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>If the loop variable is halved (or doubled) each step, think log n.</div>
  </div>
</div>

</div>

  </template>
</Slide2>

---

<!-- ============ Q6 : Loop Inside a Doubling Loop ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q6 · <span class="highlight">Loop Inside a Doubling Loop</span></div>
  <span class="badge-medium">medium</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">1</span>; j &lt; n; j = j * <span style="color:#1E7A4B;">2</span>)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;count++;
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Outer loop</div><div class="small-text">i runs <strong>n times</strong>.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Inner loop</div><div class="small-text">j = 1, 2, 4, 8 … doubles until it reaches n → <strong>log₂n times</strong>. n = 16 → j = 1, 2, 4, 8 → 4.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Multiply</div><div class="small-text">n × log n. For n = 16 → 16 × 4 = 64.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(n log n)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>Product rule: n outer iterations, each doing log n work.</div>
  </div>
</div>

</div>

  </template>
</Slide2>

---

<!-- ============ Q7 : Prime Check ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q7 · <span class="highlight">Prime Check</span></div>
  <span class="badge-medium">medium</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">boolean</span> isPrime(<span style="color:#C93E27;">int</span> n) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">if</span> (n &lt; <span style="color:#1E7A4B;">2</span>) <span style="color:#C93E27;">return false</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">2</span>; i * i &lt;= n; i++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">if</span> (n % i == <span style="color:#1E7A4B;">0</span>) <span style="color:#C93E27;">return false</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">return true</span>;<br>
}
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Read the condition</div><div class="small-text"><span class='mono'>i * i &lt;= n</span> means the loop stops once i &gt; <strong>√n</strong>.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Worst case</div><div class="small-text">n is prime, so no early return: about <strong>√n</strong> checks. n = 97 → i = 2 … 9 → 8 checks, not 95.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Best case</div><div class="small-text">n is even → returns at i = 2 → <strong>O(1)</strong>. We quote the worst case.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(√n)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>When the condition is i * i ≤ n, the loop runs √n times.</div>
  </div>
</div>

</div>

  </template>
</Slide2>

---

<!-- ============ Q8 : Three Loops — Count Carefully ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q8 · <span class="highlight">Three Loops — Count Carefully</span></div>
  <span class="badge-medium">medium</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">0</span>; i &lt; n; i++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = <span style="color:#1E7A4B;">0</span>; j &lt; n; j++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> k = <span style="color:#1E7A4B;">0</span>; k &lt; <span style="color:#1E7A4B;">100</span>; k++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sum++;
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Check each limit</div><div class="small-text">i goes to <strong>n</strong>, j goes to <strong>n</strong>, but k always goes to <strong>100</strong>.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">k is a constant</div><div class="small-text">The k loop runs 100 times whether n is 10 or 10 lakh. It doesn't grow with n.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Multiply and drop</div><div class="small-text">n × n × 100 = 100n². Drop the 100 → <strong>n²</strong>.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(n²)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>Trap: three loops, but not O(n³). Count only the loops whose limit depends on n.</div>
  </div>
</div>

</div>

  </template>
</Slide2>

---

<!-- ============ Q9 : Harmonic Loop ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q9 · <span class="highlight">Harmonic Loop</span></div>
  <span class="badge-hard">hard</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">1</span>; i &lt;= n; i++)<br>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> j = i; j &lt;= n; j += i)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;count++;
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Inner jumps by i</div><div class="small-text">j moves in steps of i, so the inner loop runs about <strong>n / i</strong> times.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Write the sum</div><div class="small-text">n/1 + n/2 + n/3 + … + n/n = n × (1 + ½ + ⅓ + … + 1/n).</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Harmonic series</div><div class="small-text">1 + ½ + … + 1/n ≈ ln n, so total ≈ <strong>n ln n</strong>. n = 8 → 20 iterations.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(n log n)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>The step size grows with i, so each round is shorter. The harmonic sum gives log n, not n.</div>
  </div>
</div>

</div>

  </template>
</Slide2>

---

<!-- ============ Q10 : Double Recursion ============ -->
<Slide2 topic="Time Complexity Practice">
  <template #content>

<div class="flex-row" style="justify-content:space-between;align-items:center;margin-bottom:12px;">
  <div class="slide-h1">Q10 · <span class="highlight">Double Recursion</span></div>
  <span class="badge-hard">hard</span>
</div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.1fr;">

<div class="flex-col" style="gap:10px;">
  <div class="section-label">Find the Time Complexity</div>
  <div class="code-block" style="font-size:.74rem;line-height:1.8;">
<span style="color:#C93E27;">void</span> fun(<span style="color:#C93E27;">int</span> n) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#C93E27;">if</span> (n &lt;= <span style="color:#1E7A4B;">1</span>) <span style="color:#C93E27;">return</span>;<br>
&nbsp;&nbsp;&nbsp;&nbsp;fun(n - <span style="color:#1E7A4B;">1</span>);<br>
&nbsp;&nbsp;&nbsp;&nbsp;fun(n - <span style="color:#1E7A4B;">1</span>);<br>
}
  </div>
  <div class="card-navy" style="padding:10px 14px;">
    <div class="small-text"><strong>Predict first.</strong> Write your answer before the steps appear.</div>
    <div style="display:flex;gap:6px;margin-top:6px;flex-wrap:wrap;">
      <span class="pill pill-blue" style="text-transform:none;">O(1)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n log n)</span>
      <span class="pill pill-blue" style="text-transform:none;">O(n²)</span>
      <span class="pill pill-blue" style="text-transform:none;">other</span>
    </div>
  </div>
</div>

<div class="flex-col" style="gap:8px;">
  <div class="section-label">Step-by-Step</div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">1</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Write the recurrence</div><div class="small-text">Each call makes 2 calls on n−1 plus constant work → <strong>T(n) = 2T(n−1) + 1</strong>.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">2</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Draw the calls</div><div class="small-text">Level 0: 1 call, level 1: 2, level 2: 4 … the count <strong>doubles</strong> every level for n levels.</div></div>
  </div>
  <div v-click class="card card-blue flex-row" style="align-items:flex-start;gap:10px;padding:9px 12px;">
    <div class="icon-circle ic-navy" style="width:24px;height:24px;font-size:.7rem;margin-top:1px;">3</div>
    <div><div class="slide-h3" style="font-size:.8rem;">Add the levels</div><div class="small-text">1 + 2 + 4 + … + 2<sup>n−1</sup> = <strong>2ⁿ − 1</strong> calls. n = 5 → 31 calls.</div></div>
  </div>
  <div v-click class="card card-red flex-row" style="justify-content:space-between;align-items:center;padding:10px 14px;">
    <div class="slide-h3">Time Complexity</div>
    <div class="mono" style="font-size:1.25rem;font-weight:800;color:var(--red-dark);">O(2ⁿ)</div>
  </div>
  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div>Two recursive calls that each shrink by only 1 → exponential. Stack space is only O(n): one path is open at a time.</div>
  </div>
</div>

</div>

  </template>
</Slide2>