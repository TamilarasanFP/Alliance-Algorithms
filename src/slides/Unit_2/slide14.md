<!-- ============ Decrease and Conquer ============ -->
<Slide2 topic="Decrease and Conquer">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">Decrease and <span class="highlight">Conquer</span></div>

<div class="g2" style="gap:14px;align-items:start;">
<div class="flex-col" style="gap:10px;">
<div v-click class="card-navy">
<div class="flex-row" style="align-items:center;gap:6px;">
<div class="flow-node flow-start" style="flex:1;padding:7px 4px;">1. DECREASE<div style="font-weight:600;font-size:.58rem;opacity:.8;">make it one smaller</div></div>
<div class="flow-arrow">→</div>
<div class="flow-node flow-cond" style="flex:1;padding:7px 4px;">2. SOLVE<div style="font-weight:600;font-size:.58rem;color:var(--muted);">that one instance</div></div>
<div class="flow-arrow">→</div>
<div class="flow-node flow-end" style="flex:1;padding:7px 4px;">3. EXTEND<div style="font-weight:600;font-size:.58rem;">to the full problem</div></div>
</div>
<div class="small-text" style="margin-top:8px;">Solve the problem using the answer to <strong>one smaller instance</strong> of itself — top-down with recursion, or bottom-up with a loop.</div>
</div>
<div v-click class="card card-red">
<div class="slide-h3">vs Divide and Conquer</div>
<div class="small-text" style="line-height:1.65;"><strong>Divide &amp; conquer</strong> splits into <strong>several</strong> sub-problems and combines all their answers (merge sort: 2 halves).<br><strong>Decrease &amp; conquer</strong> reduces to <strong>one</strong> sub-problem (binary search keeps only 1 half).</div>
</div>
</div>
<div class="flex-col" style="gap:8px;">
<div v-click class="section-label">Three Kinds of Decrease</div>
<div v-after class="card card-blue" style="padding:9px 12px;">
<div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3" style="font-size:.8rem;">By a Constant (usually 1)</div><span class="mono" style="font-size:.68rem;">n → n − 1</span></div>
<div class="small-text">Insertion sort, topological sort, DFS / BFS, generating permutations, aⁿ = aⁿ⁻¹ · a</div>
</div>
<div v-click class="card card-blue" style="padding:9px 12px;">
<div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3" style="font-size:.8rem;">By a Constant Factor (usually 2)</div><span class="mono" style="font-size:.68rem;">n → n / 2</span></div>
<div class="small-text">Binary search, fake-coin problem, exponentiation by squaring, Russian peasant multiplication</div>
</div>
<div v-click class="card card-blue" style="padding:9px 12px;">
<div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3" style="font-size:.8rem;">Variable Size</div><span class="mono" style="font-size:.68rem;">n → depends</span></div>
<div class="small-text">Euclid's GCD: gcd(m, n) = gcd(n, m mod n) · Quickselect (k-th smallest) · Interpolation search</div>
</div>
<div v-click class="callout callout-info" style="font-size:.68rem;">
<div><strong>Recurrences:</strong> decrease by 1 → T(n) = T(n−1) + f(n). Decrease by half → T(n) = T(n/2) + f(n), often O(log n).</div>
</div>
</div>
</div>

  </template>
</Slide2>
