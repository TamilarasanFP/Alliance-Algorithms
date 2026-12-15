<!-- ============ The Convex Hull Problem ============ -->
<Slide2 topic="Convex Hull Problem">
  <template #content>

<div class="slide-h1" style="margin-bottom:12px;">The Convex Hull <span class="highlight">Problem</span></div>

<div class="g2" style="gap:14px;align-items:start;">
<div class="flex-col" style="gap:10px;">
<div v-click class="card-navy">
<div class="body-text">The <strong style="color:var(--red);">convex hull</strong> of a set of points is the <strong>smallest convex polygon</strong> that contains all of them. Picture nails on a board and a <strong>rubber band</strong> snapped around them.</div>
</div>
<div v-click class="card card-blue">
<div class="slide-h3">Where It's Used</div>
<div class="small-text">Collision detection in games, robot path planning, image boundaries, GIS map regions, and as a first step for farthest-pair problems.</div>
</div>
<div v-click class="card card-red">
<div class="flex-row" style="justify-content:space-between;align-items:center;"><div class="slide-h3">Brute Force</div><span class="pill pill-red" style="text-transform:none;">O(n³)</span></div>
<div class="small-text" style="margin-top:4px;">For every pair (p, q), check if <strong>all other points</strong> lie on one side of line pq. If yes, pq is a hull edge. n² pairs × n checks each.</div>
</div>
<div v-click class="card card-blue">
<div class="slide-h3">Which Side? One Formula</div>
<div class="mono" style="font-size:.7rem;margin-top:4px;">(q.x − p.x)(r.y − p.y) − (q.y − p.y)(r.x − p.x)</div>
<div class="small-text">&gt; 0 → r is left of p→q &nbsp;·&nbsp; &lt; 0 → right &nbsp;·&nbsp; 0 → on the line</div>
</div>
</div>
<div class="flex-col" style="gap:10px;">
<div v-click class="section-label">Example — 8 Points</div>
<div v-after class="card card-blue" style="padding:10px;">
<svg viewBox="0 0 300 225" style="width:100%;height:auto;max-height:180px;display:block;" xmlns="http://www.w3.org/2000/svg">
<polygon points="40,205 196,160 248,25 40,70" fill="#FDEDE9" stroke="#F05136" stroke-width="2.5" stroke-linejoin="round"/>
<circle cx="40" cy="70" r="5.5" fill="#F05136"/>
<text x="32" y="64" text-anchor="end" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#C93E27;">(0,3)</text>
<circle cx="92" cy="160" r="4.5" fill="#141414"/>
<text x="100" y="164" text-anchor="start" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#3A3A3A;">(1,1)</text>
<circle cx="144" cy="115" r="4.5" fill="#141414"/>
<text x="152" y="119" text-anchor="start" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#3A3A3A;">(2,2)</text>
<circle cx="248" cy="25" r="5.5" fill="#F05136"/>
<text x="244" y="15" text-anchor="end" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#C93E27;">(4,4)</text>
<circle cx="40" cy="205" r="5.5" fill="#F05136"/>
<text x="32" y="219" text-anchor="end" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#C93E27;">(0,0)</text>
<circle cx="92" cy="115" r="4.5" fill="#141414"/>
<text x="100" y="119" text-anchor="start" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#3A3A3A;">(1,2)</text>
<circle cx="196" cy="160" r="5.5" fill="#F05136"/>
<text x="206" y="170" text-anchor="start" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#C93E27;">(3,1)</text>
<circle cx="196" cy="70" r="4.5" fill="#141414"/>
<text x="204" y="74" text-anchor="start" style="font-family:Nunito Sans,sans-serif;font-size:10px;font-weight:700;fill:#3A3A3A;">(3,3)</text>
</svg>
</div>
<div v-click class="callout callout-info" style="font-size:.7rem;">
<div><strong>Hull:</strong> (0,0) → (3,1) → (4,4) → (0,3). The other 4 points are inside — (1,1), (2,2), (3,3) sit on the diagonal, not on the boundary.</div>
</div>
</div>
</div>

  </template>
</Slide2>
