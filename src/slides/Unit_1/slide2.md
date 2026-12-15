<!-- ============ SLIDE 2 : Characteristics ============ -->
<Slide2 topic="Characteristics of Algorithms">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">5 <span class="highlight">Characteristics</span> of an Algorithm</div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">1. Input</div>
    <div class="small-text">Zero or more well-defined inputs. <span class="mono">marks[]</span> in the topper example.</div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">2. Output</div>
    <div class="small-text">At least one output that answers the problem. <span class="mono">max = 92</span>.</div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3" style="color:var(--red-dark);">3. Definiteness</div>
    <div class="small-text">Every step is clear and has only one meaning. "Compare with the next mark" — not "check some marks".</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">4. Finiteness</div>
    <div class="small-text">It must stop after a finite number of steps. The loop ends when <span class="mono">i == marks.length</span>.</div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">5. Effectiveness</div>
    <div class="small-text">Each step is basic enough to be done exactly, by hand with pen and paper, in finite time.</div>
  </div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>Memory trick — "I-O-D-F-E":</strong> <strong>I</strong>nput, <strong>O</strong>utput, <strong>D</strong>efinite, <strong>F</strong>inite, <strong>E</strong>ffective. Miss any one and it is not an algorithm.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Also expected in practice:</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-green">Correct</span>
      <span class="pill pill-blue">Language-independent</span>
      <span class="pill pill-red">Efficient</span>
    </div>
  </div>
</div>

</div>

</div>
  </template>
</Slide2>