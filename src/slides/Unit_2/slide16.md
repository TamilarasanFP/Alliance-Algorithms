<!-- ============ Topological Sorting ============ -->
<Slide2 topic="Topological Sorting">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Topological <span class="highlight">Sorting</span></div>

<div class="g2" style="gap:14px;align-items:start;">
<div class="flex-col" style="gap:10px;">
<div v-click class="card-navy">
<div class="body-text">A <strong style="color:var(--red);">topological order</strong> of a directed graph lists every vertex so that for each edge <strong>u → v</strong>, <strong>u comes before v</strong>.</div>
</div>
<div v-click class="card card-red">
<div class="slide-h3">Only for DAGs</div>
<div class="small-text">It exists <strong>only</strong> if the graph is a <strong>Directed Acyclic Graph</strong>. With a cycle A → B → A, neither can come first — so a cycle means no order is possible.</div>
</div>
<div v-click class="card card-blue">
<div class="slide-h3">Where It's Used</div>
<div class="small-text">Course prerequisites, build systems (compile dependencies first), spreadsheet formula updates, task scheduling, package installers like npm / pip.</div>
</div>
<div v-click class="callout callout-info" style="font-size:.7rem;">
<div><strong>Not unique:</strong> a DAG can have several valid orders. Any order that respects every arrow is correct.</div>
</div>
</div>
<div class="flex-col" style="gap:8px;">
<div v-click class="section-label">Example — 5 Courses, Arrows = "Must Come Before"</div>
<div v-after class="card card-blue" style="padding:10px;">
<svg viewBox="0 0 300 210" style="width:100%;height:auto;max-height:170px;display:block;" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#3A3A3A"/></marker></defs>
<line x1="64.1" y1="55.9" x2="129.2" y2="93.1" stroke="#3A3A3A" stroke-width="2" marker-end="url(#arr)"/>
<line x1="64.1" y1="154.1" x2="129.2" y2="116.9" stroke="#3A3A3A" stroke-width="2" marker-end="url(#arr)"/>
<line x1="169.1" y1="94.1" x2="234.2" y2="56.9" stroke="#3A3A3A" stroke-width="2" marker-end="url(#arr)"/>
<line x1="169.1" y1="115.9" x2="234.2" y2="153.1" stroke="#3A3A3A" stroke-width="2" marker-end="url(#arr)"/>
<line x1="255.0" y1="67.0" x2="255.0" y2="141.0" stroke="#3A3A3A" stroke-width="2" marker-end="url(#arr)"/>
<circle cx="45" cy="45" r="21" fill="#F05136" stroke="#F05136" stroke-width="2"/>
<text x="45" y="49" text-anchor="middle" style="font-family:Nunito Sans,sans-serif;font-size:12px;font-weight:800;fill:#FFFFFF;">C1</text>
<circle cx="45" cy="165" r="21" fill="#F05136" stroke="#F05136" stroke-width="2"/>
<text x="45" y="169" text-anchor="middle" style="font-family:Nunito Sans,sans-serif;font-size:12px;font-weight:800;fill:#FFFFFF;">C2</text>
<circle cx="150" cy="105" r="21" fill="#FFFFFF" stroke="#141414" stroke-width="2"/>
<text x="150" y="109" text-anchor="middle" style="font-family:Nunito Sans,sans-serif;font-size:12px;font-weight:800;fill:#141414;">C3</text>
<circle cx="255" cy="45" r="21" fill="#FFFFFF" stroke="#141414" stroke-width="2"/>
<text x="255" y="49" text-anchor="middle" style="font-family:Nunito Sans,sans-serif;font-size:12px;font-weight:800;fill:#141414;">C4</text>
<circle cx="255" cy="165" r="21" fill="#FFFFFF" stroke="#141414" stroke-width="2"/>
<text x="255" y="169" text-anchor="middle" style="font-family:Nunito Sans,sans-serif;font-size:12px;font-weight:800;fill:#141414;">C5</text>
<text x="150" y="203" text-anchor="middle" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#C93E27;">red = no prerequisites (in-degree 0)</text>
</svg>
</div>
<div v-click class="card card-green">
<div class="small-text"><strong>Valid orders:</strong> <span class="mono">C1 C2 C3 C4 C5</span> or <span class="mono">C2 C1 C3 C4 C5</span>.<br><strong>Invalid:</strong> <span class="mono">C1 C3 C2 …</span> — C3 needs C2 first.</div>
</div>
</div>
</div>

  </template>
</Slide2>
