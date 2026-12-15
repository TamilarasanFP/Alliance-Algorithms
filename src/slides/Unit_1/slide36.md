<!-- ============ SLIDE 11 : Worked Example — Fibonacci ============ -->
<Slide2 topic="Worked Example">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Worked Example — <span class="highlight">Why fib(40) Is Slow</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="section-label">Call Tree for fib(5) — Repeats Coloured</div>
  <div v-after class="card card-blue" style="padding:10px;">
    <div class="flex-col" style="gap:6px;align-items:center;">
      <div class="flow-node flow-start" style="padding:5px 12px;">f(5)</div>
      <div class="flex-row" style="gap:70px;"><div class="flow-node flow-cond" style="padding:5px 10px;">f(4)</div><div class="flow-node flow-start" style="padding:5px 10px;background:var(--red);">f(3)</div></div>
      <div class="flex-row" style="gap:12px;"><div class="flow-node flow-start" style="padding:5px 8px;background:var(--red);">f(3)</div><div class="flow-node flow-cond" style="padding:5px 8px;">f(2)</div><div class="flow-node flow-cond" style="padding:5px 8px;">f(2)</div><div class="flow-node flow-end" style="padding:5px 8px;">f(1)</div></div>
      <div class="flex-row" style="gap:6px;"><div class="flow-node flow-cond" style="padding:4px 6px;">f(2)</div><div class="flow-node flow-end" style="padding:4px 6px;">f(1)</div><div class="flow-node flow-end" style="padding:4px 6px;">f(1)</div><div class="flow-node flow-end" style="padding:4px 6px;">f(0)</div><div class="flow-node flow-end" style="padding:4px 6px;">f(1)</div><div class="flow-node flow-end" style="padding:4px 6px;">f(0)</div></div>
      <div class="flex-row" style="gap:6px;"><div class="flow-node flow-end" style="padding:4px 6px;">f(1)</div><div class="flow-node flow-end" style="padding:4px 6px;">f(0)</div></div>
    </div>
  </div>
  <div v-click class="callout callout-info">
    <div><strong>15 calls for fib(5).</strong> f(3) is solved twice, f(2) three times. The same work is redone again and again.</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">The Numbers</div>
    <div class="small-text" style="line-height:1.7;">Calls(n) = 2·F(n+1) − 1<br>fib(40) → <strong>~33 crore calls</strong> (331,160,281)</div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3">Fix — Memoisation</div>
    <div class="code-block" style="margin-top:6px;font-size:.64rem;">
      <span style="color:#C93E27;">long</span> fib(<span style="color:#C93E27;">int</span> n, <span style="color:#C93E27;">long</span>[] memo) {<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (n &lt;= <span style="color:#1E7A4B;">1</span>) <span style="color:#C93E27;">return</span> n;<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (memo[n] != <span style="color:#1E7A4B;">0</span>) <span style="color:#C93E27;">return</span> memo[n];&nbsp;&nbsp;<span style="color:#7A7A7A;">// reuse</span><br>
      &nbsp;&nbsp;<span style="color:#C93E27;">return</span> memo[n] = fib(n-<span style="color:#1E7A4B;">1</span>, memo) + fib(n-<span style="color:#1E7A4B;">2</span>, memo);<br>
      }
    </div>
    <div class="small-text" style="margin-top:6px;">Each value computed once → <strong>Θ(n) time</strong>, Θ(n) space.</div>
  </div>

  <div v-click class="card card-red">
    <div class="small-text"><strong>Ask the class:</strong> naive fib is exponential. What is its stack depth? <span v-click style="color:var(--green);"><strong>→ n</strong>, only one path is open at a time.</span></div>
  </div>
</div>

</div>

  </template>
</Slide2>
