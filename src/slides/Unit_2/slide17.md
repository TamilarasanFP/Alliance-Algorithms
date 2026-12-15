<!-- ============ Topological Sort — Two Methods ============ -->
<Slide2 topic="Topological Sorting">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Topological Sort — <span class="highlight">Two Methods</span></div>

<div class="g2" style="gap:14px;align-items:start;">
<div class="flex-col" style="gap:8px;">
<div v-click class="card card-blue">
<div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3">Method 1 — DFS</div><span class="pill pill-blue" style="text-transform:none;">O(V + E)</span></div>
<div class="small-text">Run DFS. Write down each vertex when it is <strong>popped</strong> (all its descendants are done). <strong>Reverse</strong> that list.</div>
</div>
<div v-click class="section-label">Trace on the Course Graph</div>
<table v-after class="trace-table"><tbody>
<tr><th>Action</th><th>Stack</th><th>Popped so far</th></tr>
<tr><td>start C1 → C3 → C4 → C5</td><td>C1 C3 C4 C5</td><td>—</td></tr>
<tr><td>C5, C4 done</td><td>C1 C3</td><td>C5 C4</td></tr>
<tr><td>C3, C1 done</td><td>—</td><td>C5 C4 C3 C1</td></tr>
<tr><td>start C2 (C3 visited)</td><td>C2</td><td>C5 C4 C3 C1 C2</td></tr>
</tbody></table>
<div v-click class="callout callout-success" style="font-size:.7rem;">
<div><strong>Reverse →</strong> <span class="mono">C2 C1 C3 C4 C5</span></div>
</div>
</div>
<div class="flex-col" style="gap:8px;">
<div v-click class="card card-red">
<div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3">Method 2 — Source Removal</div><span class="pill pill-red" style="text-transform:none;">O(V + E)</span></div>
<div class="small-text"><strong>Decrease and conquer:</strong> remove a vertex with <strong>in-degree 0</strong> (a source), output it, delete its edges. Repeat. Also called Kahn's algorithm.</div>
</div>
<div v-click class="section-label">Trace on the Course Graph</div>
<table v-after class="trace-table"><tbody>
<tr><th>Sources (in-degree 0)</th><th>Remove</th><th>Order</th></tr>
<tr><td>C1, C2</td><td>C1</td><td>C1</td></tr>
<tr><td>C2</td><td>C2</td><td>C1 C2</td></tr>
<tr><td>C3</td><td>C3</td><td>C1 C2 C3</td></tr>
<tr><td>C4</td><td>C4</td><td>C1 C2 C3 C4</td></tr>
<tr><td>C5</td><td>C5</td><td class="hl">C1 C2 C3 C4 C5</td></tr>
</tbody></table>
<div v-click class="callout callout-info" style="font-size:.68rem;">
<div><strong>Cycle check for free:</strong> if no source is left but vertices remain, the graph has a cycle.</div>
</div>
</div>
</div>

  </template>
</Slide2>
