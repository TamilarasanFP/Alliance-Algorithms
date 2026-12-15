<!-- ============ SLIDE 9 : Randomized Algorithms ============ -->
<Slide2 topic="Randomized Algorithms">
  <template #content>
<div class="fp">

<div class="slide-h1" style="margin-bottom:12px;">Randomized <span class="highlight">Algorithms</span></div>

<div class="g2" style="gap:14px;align-items:start;">

<div class="flex-col">
  <div v-click class="card-navy" style="border-radius:10px;">
    <div style="font-size:.82rem;line-height:1.6;color:var(--slate);">
      A <strong style="color:var(--red);">randomized algorithm</strong> makes <strong style="color:var(--green);">random choices while it runs</strong>. Instead of <em>hoping</em> the input is random, it <strong>creates</strong> the randomness itself.
    </div>
  </div>

  <div v-click class="card card-red">
    <div class="slide-h3" style="color:var(--red-dark);">The Problem with "Assume Random Input"</div>
    <div class="small-text" style="margin-top:4px;">What if the recruiting agency always sends candidates in <strong>increasing order</strong>? Our O(log n) average never happens — we get the worst case every time.</div>
  </div>

  <div v-click class="card card-green">
    <div class="slide-h3" style="color:var(--green);">Fix — Shuffle First</div>
    <div class="code-block" style="margin-top:6px;font-size:.7rem;">
      Collections.shuffle(candidates);&nbsp;&nbsp;<span style="color:#7A7A7A;">// random order</span><br>
      <span style="color:#C93E27;">for</span> (<span style="color:#C93E27;">int</span> score : candidates)<br>
      &nbsp;&nbsp;<span style="color:#C93E27;">if</span> (score &gt; best) { best = score; hires++; }
    </div>
  </div>
</div>

<div class="flex-col">
  <div v-click class="card card-blue">
    <div class="slide-h3">Classic Example — Randomized Quick Sort</div>
    <div class="small-text" style="margin-top:4px;">Normal Quick Sort with the first element as pivot is <strong>O(n²)</strong> on already-sorted data. Picking a <strong>random pivot</strong> gives expected <strong>O(n log n)</strong> on <em>any</em> input.</div>
    <div class="code-block" style="margin-top:6px;font-size:.7rem;">
      <span style="color:#C93E27;">int</span> p = lo + rand.nextInt(hi - lo + <span style="color:#1E7A4B;">1</span>);<br>
      swap(a, p, hi);&nbsp;&nbsp;<span style="color:#7A7A7A;">// then partition as usual</span>
    </div>
  </div>

  <div v-click class="callout callout-info" style="font-size:.7rem;">
    <div><strong>Big shift:</strong> No input is "bad" any more. Only an unlucky coin toss is — and that is very unlikely.</div>
  </div>

  <div v-click class="card card-blue">
    <div class="small-text"><strong>Where you see it:</strong></div>
    <div style="display:flex;gap:6px;margin-top:4px;flex-wrap:wrap;">
      <span class="pill pill-red">Quick Sort pivot</span>
      <span class="pill pill-blue">Hashing</span>
      <span class="pill pill-green">Primality testing</span>
    </div>
  </div>
</div>

</div>

</div>
  </template>
</Slide2>