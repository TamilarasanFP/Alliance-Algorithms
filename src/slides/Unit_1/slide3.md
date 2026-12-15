<!-- ============ SLIDE 3 : Spot the Broken Algorithm ============ -->
<Slide2 topic="Characteristics of Algorithms">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">Spot the <span class="highlight">Broken Algorithm</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card card-red">
    <div class="slide-h3" style="color:var(--red-dark);">Breaks Finiteness — Never Stops</div>
    <div class="code-block" style="margin-top:6px;font-size:.7rem;">
      <span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">1</span>;<br>
      <span style="color:#C93E27;">while</span> (i != <span style="color:#1E7A4B;">10</span>) {<br>
      &nbsp;&nbsp;i = i + <span style="color:#1E7A4B;">2</span>;&nbsp;&nbsp;<span style="color:#7A7A7A;">// 1,3,5,7,9,11... skips 10</span><br>
      }
    </div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Breaks Definiteness — Vague Step</div>
    <div class="small-text" style="margin-top:4px;">"Add a <strong>suitable</strong> amount of salt." Two cooks, two different results. A computer cannot decide what "suitable" means.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="slide-h3">Breaks Effectiveness — Impossible Step</div>
    <div class="small-text" style="margin-top:4px;">"Write down the exact value of π." It has infinite digits, so no one can finish this step.</div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">Fixed — Now It Stops</div>
    <div class="code-block" style="margin-top:6px;font-size:.7rem;">
      <span style="color:#C93E27;">int</span> i = <span style="color:#1E7A4B;">1</span>;<br>
      <span style="color:#C93E27;">while</span> (i &lt; <span style="color:#1E7A4B;">10</span>) {<br>
      &nbsp;&nbsp;i = i + <span style="color:#1E7A4B;">2</span>;&nbsp;&nbsp;<span style="color:#7A7A7A;">// stops at 11</span><br>
      }
    </div>
  </div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>Lesson:</strong> Use <span class="mono">&lt;</span> instead of <span class="mono">!=</span> in loop conditions. It is the most common way students break finiteness.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Quick check before you code:</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-red">Does it stop?</span>
      <span class="pill pill-blue">Is every step clear?</span>
      <span class="pill pill-green">Can each step be done?</span>
    </div>
  </div>
</div>

</div>

</div>
  </template>
</Slide2>