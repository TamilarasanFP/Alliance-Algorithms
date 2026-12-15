<!-- ============ SLIDE 1 : What is an Algorithm ============ -->
<Slide2 topic="Algorithms">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">What is an <span class="highlight">Algorithm ?</span></div>

<div class="g2" style="gap:14px;align-items:start;grid-template-columns:1fr 1.05fr;">

<!-- LEFT -->
<div class="flex-col" style="gap:10px;">

  <div v-click class="card-navy" style="padding:12px 14px;">
    <div class="flex-row" style="align-items:center;justify-content:space-between;gap:6px;">
      <div class="flow-node flow-start" style="flex:1;padding:7px 6px;">INPUT<div style="font-weight:600;font-size:.6rem;opacity:.8;">marks[ ]</div></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node flow-cond" style="flex:1.3;padding:7px 6px;">CLEAR STEPS<div style="font-weight:600;font-size:.6rem;color:var(--muted);">finite, in order</div></div>
      <div class="flow-arrow">→</div>
      <div class="flow-node flow-end" style="flex:1;padding:7px 6px;">OUTPUT<div style="font-weight:600;font-size:.6rem;">topper = 92</div></div>
    </div>
    <div class="small-text" style="margin-top:8px;">An <strong style="color:var(--red);">algorithm</strong> is a <strong>finite set of clear steps</strong> that turns an input into the correct output.</div>
  </div>

  <div v-click class="card card-blue" style="padding:10px 14px;">
    <div class="slide-h3" style="margin-bottom:6px;">Find the Topper — in Plain English</div>
    <div class="flex-col" style="gap:5px;">
      <div class="flex-row" style="align-items:center;gap:8px;"><div class="icon-circle ic-red" style="width:20px;height:20px;font-size:.6rem;">1</div><div class="small-text">Assume the first mark is the highest.</div></div>
      <div class="flex-row" style="align-items:center;gap:8px;"><div class="icon-circle ic-red" style="width:20px;height:20px;font-size:.6rem;">2</div><div class="small-text">Compare it with every other mark.</div></div>
      <div class="flex-row" style="align-items:center;gap:8px;"><div class="icon-circle ic-red" style="width:20px;height:20px;font-size:.6rem;">3</div><div class="small-text">If a mark is bigger, it becomes the highest.</div></div>
      <div class="flex-row" style="align-items:center;gap:8px;"><div class="icon-circle ic-red" style="width:20px;height:20px;font-size:.6rem;">4</div><div class="small-text">After the last mark, announce the highest.</div></div>
    </div>
  </div>

  <div v-click class="card card-green" style="padding:10px 14px;">
    <div class="slide-h3">Same Steps in Java</div>
    <div class="code-block" style="margin-top:6px;font-size:.68rem;padding:8px 12px;line-height:1.7;">
      <span style="color:#C93E27;">int</span> max = marks[<span style="color:#1E7A4B;">0</span>];&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span style="color:#7A7A7A;">// step 1</span><br>
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">1</span>; i &lt; marks.length; i++)&nbsp;&nbsp;<span style="color:#7A7A7A;">// step 2</span><br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (marks[i] &gt; max) max = marks[i];&nbsp;<span style="color:#7A7A7A;">// step 3</span>
    </div>
  </div>

</div>

<!-- RIGHT -->
<div class="flex-col" style="gap:8px;">

  <div v-click class="section-label">Dry Run — marks = {78, 90, 85, 92, 88}</div>
  <div v-after class="arr-strip-with-idx">
    <div class="arr-strip" style="padding:8px 12px;">
      <div class="arr-cell" style="height:38px;">78</div>
      <div class="arr-cell" style="height:38px;">90</div>
      <div class="arr-cell" style="height:38px;">85</div>
      <div class="arr-cell" style="height:38px;">92</div>
      <div class="arr-cell" style="height:38px;">88</div>
    </div>
    <div class="idx-row">
      <div>[0]</div><div>[1]</div><div>[2]</div><div>[3]</div><div>[4]</div>
    </div>
  </div>

  <div v-after class="dr-row dr-head"><div>i</div><div>marks[i]</div><div>Bigger than max?</div><div>max</div></div>
  <div v-after class="dr-row"><div>—</div><div>78</div><div>start</div><div>78</div></div>
  <div v-click class="dr-row dr-alt"><div>1</div><div>90</div><div>✔ yes</div><div>90</div></div>
  <div v-click class="dr-row"><div>2</div><div>85</div><div>✘ no</div><div>90</div></div>
  <div v-click class="dr-row dr-alt"><div>3</div><div>92</div><div>✔ yes</div><div class="dr-hl">92</div></div>
  <div v-click class="dr-row dr-last"><div>4</div><div>88</div><div>✘ no</div><div class="dr-hl">92</div></div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>Output = 92.</strong> Same input, same steps → same answer, every single time.</div>
  </div>

  <div v-click class="g2" style="gap:8px;">
    <div class="card card-red" style="padding:9px 12px;">
      <div class="slide-h3" style="font-size:.8rem;">Algorithm</div>
      <div class="small-text">The <strong>idea</strong>. Written in plain English or pseudocode. Works in any language.</div>
    </div>
    <div class="card card-blue" style="padding:9px 12px;">
      <div class="slide-h3" style="font-size:.8rem;">Program</div>
      <div class="small-text">The idea written in <strong>one language</strong>, like Java, so a computer can run it.</div>
    </div>
  </div>

</div>

</div>

</div>
  </template>
</Slide2>

<style>
/* dry-run rows are siblings (not nested) so each v-click works on its own */
.dr-row { display: grid; grid-template-columns: .6fr 1fr 1.7fr .8fr; background: #FFFFFF;
  border: 1px solid #E4E4E4; border-top: none; font-family: 'Fira Code', monospace; font-size: .72rem; }
.dr-row + .dr-row { margin-top: -8px; }   /* cancels the column's 8px gap so rows touch */
.dr-row > div { padding: 5px 8px; text-align: center; color: #3A3A3A; }
.dr-alt { background: #FAFAFA; }
.dr-head { background: #F05136; border-color: #F05136; border-radius: 8px 8px 0 0; }
.dr-head > div { color: #FFFFFF; font-weight: 700; }
.dr-last { border-radius: 0 0 8px 8px; }
.dr-hl { background: #FDEDE9; color: #C93E27 !important; font-weight: 700; }
</style>