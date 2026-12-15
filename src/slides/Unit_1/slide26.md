<!-- ============ SLIDE 1 : Analysing Recursive Algorithms ============ -->
<Slide2 topic="Recursive Algorithms">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Analysing <span class="highlight">Recursive Algorithms</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy">
    <div class="body-text">
      A loop's cost is counted directly. A recursive function calls <strong>itself</strong>, so its cost is written in terms of <strong style="color:var(--red);">its own cost on a smaller input</strong>. That equation is a <strong>recurrence relation</strong>.
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Factorial</div>
    <div class="code-block" style="margin-top:6px;font-size:.7rem;">
      <span style="color:#C93E27;">int</span> fact(<span style="color:#C93E27;">int</span> n) {<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (n &lt;= <span style="color:#1E7A4B;">1</span>) <span style="color:#C93E27;">return</span> <span style="color:#1E7A4B;">1</span>;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// base case</span><br>
      &nbsp;&nbsp;<span style="color:#C93E27;">return</span> n * fact(n - <span style="color:#1E7A4B;">1</span>);&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// 1 call + 1 multiply</span><br>
      }
    </div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3">Its Recurrence</div>
    <div class="mono" style="font-size:.85rem;margin-top:4px;">T(n) = T(n − 1) + c, &nbsp;&nbsp;T(1) = c</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="section-label">3 Questions to Write Any Recurrence</div>
  <div v-after class="card card-blue flex-row" style="align-items:center;padding:10px 14px;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">1</div><div class="small-text"><strong>Base case:</strong> when does it stop, and what does that cost?</div></div>
  <div v-after class="card card-blue flex-row" style="align-items:center;padding:10px 14px;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">2</div><div class="small-text"><strong>Calls:</strong> how many recursive calls, and on what size? → <span class="mono">a · T(n/b)</span> or <span class="mono">T(n−1)</span></div></div>
  <div v-after class="card card-blue flex-row" style="align-items:center;padding:10px 14px;"><div class="icon-circle ic-red" style="width:30px;height:30px;font-size:.85rem;">3</div><div class="small-text"><strong>Extra work:</strong> what does one call do besides recursing? → <span class="mono">f(n)</span></div></div>

  <div v-click class="callout callout-info">
    <div><strong>Writing T(n) is half the job.</strong> Solving it to a Big-O is the other half — that's what the next three methods do.</div>
  </div>
</div>

</div>

  </template>
</Slide2>
