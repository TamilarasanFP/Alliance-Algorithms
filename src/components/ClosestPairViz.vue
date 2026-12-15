<!--
  ClosestPairViz.vue — step-by-step divide-and-conquer Closest Pair of Points for Slidev.
  Put this file in your project's components/ folder, then use <ClosestPairViz /> in a slide.
  Click the plot to add points (max 16). Random / Reset / Clear in the toolbar.
  Optional prop: :points="[[6,60],[14,22],[24,80],[31,38],[40,50],[45,54],[55,18],[63,70],[74,40],[88,75]]"  (x, y in 0–100)
-->
<template>
  <div class="cp">
    <!-- toolbar -->
    <div class="cp-toolbar">
      <span class="cp-lbl">Click the plot to add points, or</span>
      <button class="cp-btn" @click="randomize">🎲 Random</button>
      <button class="cp-btn" @click="reset">Reset</button>
      <button class="cp-btn" @click="clearAll">Clear</button>
      <span v-if="error" class="cp-error">{{ error }}</span>
      <div class="cp-spacer"></div>
      <button class="cp-btn" @click="go(0)" :disabled="idx === 0" title="First step">«</button>
      <button class="cp-btn" @click="go(idx - 1)" :disabled="idx === 0">‹ Prev</button>
      <button class="cp-btn cp-btn-play" @click="togglePlay">{{ playing ? '❚❚ Pause' : '▶ Play' }}</button>
      <button class="cp-btn" @click="go(idx + 1)" :disabled="idx === total - 1">Next ›</button>
      <button class="cp-btn" @click="go(total - 1)" :disabled="idx === total - 1" title="Last step">»</button>
      <select class="cp-select" v-model.number="speed" title="Speed">
        <option :value="1600">0.5×</option>
        <option :value="900">1×</option>
        <option :value="450">2×</option>
      </select>
    </div>

    <div class="cp-main">
      <!-- LEFT -->
      <div class="cp-left">
        <div class="cp-chips">
          <span v-for="[k, v, hot] in step.vars" :key="k" class="cp-chip">{{ k }} = <b :class="{ hot }">{{ v ?? 'N/A' }}</b></span>
        </div>

        <svg class="cp-plot" :viewBox="`0 0 ${W} ${H}`" @click="addPoint" ref="svg">
          <!-- frame + grid -->
          <rect x="0" y="0" :width="W" :height="H" fill="#FAFAFA" rx="8" />
          <line v-for="g in [25, 50, 75]" :key="'gx' + g" :x1="sx(g)" :x2="sx(g)" :y1="sy(0)" :y2="sy(100)" stroke="#EFEFEF" />
          <line v-for="g in [25, 50, 75]" :key="'gy' + g" :y1="sy(g)" :y2="sy(g)" :x1="sx(0)" :x2="sx(100)" stroke="#EFEFEF" />
          <!-- out-of-range shading -->
          <rect v-if="step.range" :x="sx(0)" :y="sy(100)" :width="Math.max(0, sx(step.range[0]) - sx(0))" :height="sy(0) - sy(100)" fill="#F0F0F0" />
          <rect v-if="step.range" :x="sx(step.range[1])" :y="sy(100)" :width="Math.max(0, sx(100) - sx(step.range[1]))" :height="sy(0) - sy(100)" fill="#F0F0F0" />
          <!-- strip band -->
          <rect v-if="step.band" :x="sx(step.band.x - step.band.d)" :y="sy(100)" :width="sx(step.band.x + step.band.d) - sx(step.band.x - step.band.d)" :height="sy(0) - sy(100)" fill="#FDEDE9" />
          <!-- ancestor dividing lines (faded) and current one -->
          <line v-for="(x, k) in step.oldLines" :key="'ol' + k" :x1="sx(x)" :x2="sx(x)" :y1="sy(0)" :y2="sy(100)" stroke="#D9D9D9" stroke-dasharray="4 4" />
          <line v-if="step.midX !== null" :x1="sx(step.midX)" :x2="sx(step.midX)" :y1="sy(0)" :y2="sy(100)" stroke="#F05136" stroke-width="2" stroke-dasharray="6 4" />
          <!-- segments -->
          <g v-for="(s, k) in step.segs" :key="'s' + k">
            <line :x1="sx(P[s.a].x)" :y1="sy(P[s.a].y)" :x2="sx(P[s.b].x)" :y2="sy(P[s.b].y)"
              :stroke="s.kind === 'best' ? '#F05136' : s.kind === 'half' ? '#1E7A4B' : '#141414'"
              :stroke-width="s.kind === 'check' ? 1.5 : 3" :stroke-dasharray="s.kind === 'check' ? '5 4' : ''" />
            <text :x="(sx(P[s.a].x) + sx(P[s.b].x)) / 2 + 4" :y="(sy(P[s.a].y) + sy(P[s.b].y)) / 2 + 15"
              :style="{ fontFamily: 'Fira Code, monospace', fontSize: '10px', fontWeight: 700, fill: s.kind === 'best' ? '#C93E27' : s.kind === 'half' ? '#1E7A4B' : '#3A3A3A' }">{{ s.d.toFixed(2) }}</text>
          </g>
          <!-- points -->
          <g v-for="(p, k) in P" :key="'p' + k">
            <circle :cx="sx(p.x)" :cy="sy(p.y)" :r="pointR(k)" :fill="pointFill(k)" :stroke="pointStroke(k)" stroke-width="2" />
            <text :x="sx(p.x) + 8" :y="sy(p.y) - 6" :style="{ fontFamily: 'Nunito Sans, sans-serif', fontSize: '11px', fontWeight: 800, fill: inRange(k) ? '#141414' : '#BFBFBF' }">{{ p.name }}</text>
          </g>
          <text v-if="step.midX !== null" :x="sx(step.midX) + 4" :y="sy(100) + 12" :style="{ fontFamily: 'Fira Code, monospace', fontSize: '10px', fontWeight: 700, fill: '#C93E27' }">x = {{ step.midX }}</text>
        </svg>

        <div class="cp-legend">
          <span><i class="lg" style="background:#141414"></i>In range</span>
          <span><i class="lg lg-dash"></i>Checking</span>
          <span><i class="lg" style="background:#1E7A4B"></i>Best of a half</span>
          <span><i class="lg" style="background:#F05136"></i>Best so far</span>
          <span><i class="lg" style="background:#FDEDE9;border:1px solid #F05136"></i>Strip (±d)</span>
        </div>

        <div class="cp-msg" :class="{ done: step.done }">
          <span class="cp-stepno">Step {{ idx + 1 }} / {{ total }}</span>
          <span v-html="step.msg"></span>
        </div>
      </div>

      <!-- RIGHT -->
      <div class="cp-right">
        <div class="cp-tabs">
          <button v-for="t in ['Code', 'Pseudocode', 'Complexity']" :key="t" class="cp-tab" :class="{ on: tab === t }" @click="tab = t">{{ t }}</button>
          <div class="cp-spacer"></div>
          <select v-if="tab === 'Code'" class="cp-select" v-model="lang">
            <option v-for="l in Object.keys(CODE)" :key="l">{{ l }}</option>
          </select>
        </div>
        <div v-if="tab !== 'Complexity'" class="cp-code" ref="codeBox">
          <div v-for="(ln, k) in (tab === 'Code' ? CODE[lang] : PSEUDO)" :key="tab + lang + k" class="cp-line" :class="{ hl: ln[1] && ln[1].split(' ').includes(step.key) }">{{ ln[0] || ' ' }}</div>
        </div>
        <div v-else class="cp-cx">
          <table><tbody>
            <tr><th>Method</th><th>Recurrence</th><th>Time</th></tr>
            <tr><td>Brute force</td><td>all pairs</td><td class="mono">O(n²)</td></tr>
            <tr><td>D&amp;C, sort strip each call (this code)</td><td class="mono">2T(n/2) + n log n</td><td class="mono">O(n log² n)</td></tr>
            <tr><td>D&amp;C, points pre-sorted by y</td><td class="mono">2T(n/2) + n</td><td class="mono">O(n log n)</td></tr>
          </tbody></table>
          <div class="cp-note">This run: <b>{{ last.comps }}</b> distance checks for n = {{ P.length }}. Brute force always needs n(n−1)/2 = <b>{{ P.length * (P.length - 1) / 2 }}</b>.</div>
          <div class="cp-note">Why the strip is cheap: inside a d × 2d box there's room for only a few points that are all ≥ d apart, so each strip point is compared with a <b>constant</b> number of neighbours (at most 5 in Levitin, 7 in CLRS).</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick, onBeforeUnmount } from 'vue'

const props = defineProps({
  points: { type: Array, default: () => [[6, 60], [14, 22], [24, 80], [31, 38], [40, 50], [45, 54], [55, 18], [63, 70], [74, 40], [88, 75]] },
})

/* ── code ── */
const CODE = {
  Java: [
    ['// P is sorted by x before the first call'],
    ['double closest(Point[] P, int lo, int hi) {', 'call'],
    ['    if (hi - lo + 1 <= 3) return bruteForce(P, lo, hi);', 'base brute'],
    ['    int mid = (lo + hi) / 2;', 'mid'],
    ['    double midX = P[mid].x;', 'mid'],
    ['    double dL = closest(P, lo, mid);', 'recl'],
    ['    double dR = closest(P, mid + 1, hi);', 'recr'],
    ['    double d = Math.min(dL, dR);', 'min'],
    ['    List<Point> strip = new ArrayList<>();', 'strip'],
    ['    for (int i = lo; i <= hi; i++)', 'strip'],
    ['        if (Math.abs(P[i].x - midX) < d) strip.add(P[i]);', 'strip'],
    ['    strip.sort((a, b) -> Double.compare(a.y, b.y));', 'strip'],
    ['    for (int i = 0; i < strip.size(); i++)', 'scan'],
    ['        for (int j = i + 1; j < strip.size()', 'scan'],
    ['                && strip.get(j).y - strip.get(i).y < d; j++)', 'scan'],
    ['            d = Math.min(d, dist(strip.get(i), strip.get(j)));', 'scan'],
    ['    return d;', 'ret'],
    ['}'],
    ['double bruteForce(Point[] P, int lo, int hi) {'],
    ['    double best = Double.MAX_VALUE;'],
    ['    for (int i = lo; i <= hi; i++)', 'brute'],
    ['        for (int j = i + 1; j <= hi; j++)', 'brute'],
    ['            best = Math.min(best, dist(P[i], P[j]));', 'brute'],
    ['    return best;'],
    ['}'],
  ],
  'C++': [
    ['// P is sorted by x before the first call'],
    ['double closest(vector<Pt>& P, int lo, int hi) {', 'call'],
    ['    if (hi - lo + 1 <= 3) {', 'base brute'],
    ['        double best = DBL_MAX;', 'brute'],
    ['        for (int i = lo; i <= hi; i++)', 'brute'],
    ['            for (int j = i + 1; j <= hi; j++)', 'brute'],
    ['                best = min(best, dist(P[i], P[j]));', 'brute'],
    ['        return best;', 'brute'],
    ['    }'],
    ['    int mid = (lo + hi) / 2;', 'mid'],
    ['    double midX = P[mid].x;', 'mid'],
    ['    double dL = closest(P, lo, mid);', 'recl'],
    ['    double dR = closest(P, mid + 1, hi);', 'recr'],
    ['    double d = min(dL, dR);', 'min'],
    ['    vector<Pt> strip;', 'strip'],
    ['    for (int i = lo; i <= hi; i++)', 'strip'],
    ['        if (fabs(P[i].x - midX) < d) strip.push_back(P[i]);', 'strip'],
    ['    sort(strip.begin(), strip.end(), byY);', 'strip'],
    ['    for (int i = 0; i < (int)strip.size(); i++)', 'scan'],
    ['        for (int j = i + 1; j < (int)strip.size()', 'scan'],
    ['                 && strip[j].y - strip[i].y < d; j++)', 'scan'],
    ['            d = min(d, dist(strip[i], strip[j]));', 'scan'],
    ['    return d;', 'ret'],
    ['}'],
  ],
  Python: [
    ['# P is sorted by x before the first call'],
    ['def closest(P, lo, hi):', 'call'],
    ['    if hi - lo + 1 <= 3:', 'base brute'],
    ['        return min(dist(P[i], P[j])', 'brute'],
    ['                   for i in range(lo, hi + 1)', 'brute'],
    ['                   for j in range(i + 1, hi + 1))', 'brute'],
    ['    mid = (lo + hi) // 2', 'mid'],
    ['    mid_x = P[mid][0]', 'mid'],
    ['    dL = closest(P, lo, mid)', 'recl'],
    ['    dR = closest(P, mid + 1, hi)', 'recr'],
    ['    d = min(dL, dR)', 'min'],
    ['    strip = [p for p in P[lo:hi + 1]', 'strip'],
    ['             if abs(p[0] - mid_x) < d]', 'strip'],
    ['    strip.sort(key=lambda p: p[1])', 'strip'],
    ['    for i in range(len(strip)):', 'scan'],
    ['        j = i + 1', 'scan'],
    ['        while j < len(strip) and strip[j][1] - strip[i][1] < d:', 'scan'],
    ['            d = min(d, dist(strip[i], strip[j]))', 'scan'],
    ['            j += 1', 'scan'],
    ['    return d', 'ret'],
  ],
  C: [
    ['/* P is sorted by x before the first call */'],
    ['double closest(Pt P[], int lo, int hi) {', 'call'],
    ['    if (hi - lo + 1 <= 3) return brute(P, lo, hi);', 'base brute'],
    ['    int mid = (lo + hi) / 2;', 'mid'],
    ['    double midX = P[mid].x;', 'mid'],
    ['    double dL = closest(P, lo, mid);', 'recl'],
    ['    double dR = closest(P, mid + 1, hi);', 'recr'],
    ['    double d = dL < dR ? dL : dR;', 'min'],
    ['    Pt strip[MAXN]; int m = 0;', 'strip'],
    ['    for (int i = lo; i <= hi; i++)', 'strip'],
    ['        if (fabs(P[i].x - midX) < d) strip[m++] = P[i];', 'strip'],
    ['    qsort(strip, m, sizeof(Pt), cmpY);', 'strip'],
    ['    for (int i = 0; i < m; i++)', 'scan'],
    ['        for (int j = i + 1; j < m && strip[j].y - strip[i].y < d; j++) {', 'scan'],
    ['            double t = dist(strip[i], strip[j]);', 'scan'],
    ['            if (t < d) d = t;', 'scan'],
    ['        }'],
    ['    return d;', 'ret'],
    ['}'],
  ],
}
const PSEUDO = [
  ['Closest(P sorted by x, lo, hi)', 'call'],
  ['  if ≤ 3 points: brute force all pairs', 'base brute'],
  ['  mid ← (lo + hi) / 2; draw line x = P[mid].x', 'mid'],
  ['  dL ← Closest(left half)', 'recl'],
  ['  dR ← Closest(right half)', 'recr'],
  ['  d ← min(dL, dR)', 'min'],
  ['  strip ← points with |x − line| < d', 'strip'],
  ['  sort strip by y', 'strip'],
  ['  for each strip point: compare with the', 'scan'],
  ['      next points while their y-gap < d', 'scan'],
  ['  return d', 'ret'],
]

/* ── plot geometry ── */
const W = 470, H = 210, PAD = 14
const sx = (x) => PAD + (x / 100) * (W - 2 * PAD)
const sy = (y) => H - PAD - (y / 100) * (H - 2 * PAD)

/* ── state ── */
const raw = ref(props.points.map(p => [...p]))
const error = ref('')
const steps = ref([])
const idx = ref(0)
const playing = ref(false)
const speed = ref(900)
const tab = ref('Code')
const lang = ref('Java')
const svg = ref(null)
const codeBox = ref(null)
let timer = null

const P = computed(() => steps.value.P || [])
const blank = { range: null, midX: null, oldLines: [], band: null, segs: [], strip: [], bestPair: [], vars: [], key: '', msg: '', done: false, comps: 0 }
const step = computed(() => (steps.value.list && steps.value.list[idx.value]) || blank)
const last = computed(() => (steps.value.list && steps.value.list[steps.value.list.length - 1]) || blank)

const inRange = (k) => !step.value.range || (P.value[k].x >= step.value.range[0] && P.value[k].x <= step.value.range[1] && step.value.ids.includes(k))
const pointR = (k) => (step.value.bestPair.includes(k) ? 7 : 5.5)
const pointFill = (k) => (step.value.bestPair.includes(k) ? '#F05136' : inRange(k) ? '#141414' : '#D9D9D9')
const pointStroke = (k) => (step.value.strip.includes(k) ? '#F05136' : step.value.bestPair.includes(k) ? '#F05136' : 'transparent')

/* ── algorithm → steps ── */
const dist = (a, b) => Math.hypot(a.x - b.x, a.y - b.y)
const r2 = (v) => Math.round(v * 100) / 100

function build() {
  stop()
  const pts = raw.value.map(([x, y]) => ({ x, y })).sort((a, b) => a.x - b.x || a.y - b.y)
  pts.forEach((p, k) => { p.name = String.fromCharCode(65 + k) })
  const list = []
  let comps = 0
  let globalBest = null                         // {a, b, d}
  const show = (o) => {
    const ids = o.ids || []
    list.push({
      range: o.range || null, ids, midX: o.midX ?? null, oldLines: o.oldLines || [], band: o.band || null,
      segs: o.segs || [], strip: o.strip || [], bestPair: o.bestPair || [], key: o.key, msg: o.msg, done: !!o.done, comps,
      vars: [['range', o.rangeTxt ?? null, true], ['dL', o.dL != null ? r2(o.dL) : null, true], ['dR', o.dR != null ? r2(o.dR) : null, true],
             ['d', o.d != null ? r2(o.d) : null, true], ['distance checks', comps], ['depth', o.depth ?? 0]],
    })
  }
  const nm = (k) => pts[k].name
  const fmt = (d) => d.toFixed(2)

  function rec(lo, hi, depth, oldLines) {
    const ids = []; for (let k = lo; k <= hi; k++) ids.push(k)
    const range = [pts[lo].x, pts[hi].x]
    const base = { ids, range, oldLines, depth, rangeTxt: `${nm(lo)}…${nm(hi)}` }
    show({ ...base, key: 'call', msg: `Call <b>closest(${nm(lo)} … ${nm(hi)})</b> — ${hi - lo + 1} points.` })
    if (hi - lo + 1 <= 3) {
      let best = null
      for (let i = lo; i <= hi; i++) for (let j = i + 1; j <= hi; j++) {
        comps++
        const d = dist(pts[i], pts[j])
        const better = !best || d < best.d
        if (better) best = { a: i, b: j, d }
        show({ ...base, key: 'brute', d: best.d,
          segs: [{ a: i, b: j, d, kind: 'check' }, ...(best && !(best.a === i && best.b === j) ? [{ ...best, kind: 'best' }] : [])],
          bestPair: [best.a, best.b],
          msg: `≤ 3 points → brute force. dist(${nm(i)}, ${nm(j)}) = <b>${fmt(d)}</b>${better ? ' → new best' : ''}.` })
      }
      show({ ...base, key: 'ret', d: best.d, segs: [{ ...best, kind: 'best' }], bestPair: [best.a, best.b],
        msg: `Return <b>${fmt(best.d)}</b> (${nm(best.a)}–${nm(best.b)}).` })
      return best
    }
    const mid = Math.floor((lo + hi) / 2)
    const midX = pts[mid].x
    show({ ...base, midX, key: 'mid', msg: `Divide at <b>x = ${midX}</b>: left ${nm(lo)} … ${nm(mid)}, right ${nm(mid + 1)} … ${nm(hi)}.` })
    const L = rec(lo, mid, depth + 1, [...oldLines, midX])
    const R = rec(mid + 1, hi, depth + 1, [...oldLines, midX])
    let best = L.d <= R.d ? { ...L } : { ...R }
    const d0 = best.d
    show({ ...base, midX, dL: L.d, dR: R.d, d: d0, key: 'min',
      segs: [{ ...L, kind: L.d <= R.d ? 'best' : 'half' }, { ...R, kind: L.d <= R.d ? 'half' : 'best' }], bestPair: [best.a, best.b],
      msg: `Back at ${nm(lo)} … ${nm(hi)}: dL = <b>${fmt(L.d)}</b>, dR = <b>${fmt(R.d)}</b> → <b>d = ${fmt(d0)}</b>. But a closer pair might cross the line.` })
    const strip = ids.filter(k => Math.abs(pts[k].x - midX) < d0).sort((a, b) => pts[a].y - pts[b].y)
    show({ ...base, midX, dL: L.d, dR: R.d, d: d0, key: 'strip', band: { x: midX, d: d0 }, strip, segs: [{ ...best, kind: 'best' }], bestPair: [best.a, best.b],
      msg: strip.length > 1
        ? `Strip = points within d of the line: <b>${strip.map(nm).join(', ')}</b> (sorted by y).`
        : `Strip has ${strip.length} point${strip.length === 1 ? '' : 's'} — nothing can cross the line closer than d.` })
    for (let s = 0; s < strip.length; s++) {
      for (let t = s + 1; t < strip.length; t++) {
        const dy = pts[strip[t]].y - pts[strip[s]].y
        if (dy >= best.d) {
          show({ ...base, midX, dL: L.d, dR: R.d, d: best.d, key: 'scan', band: { x: midX, d: d0 }, strip, segs: [{ ...best, kind: 'best' }], bestPair: [best.a, best.b],
            msg: `${nm(strip[t])} is ${r2(dy)} above ${nm(strip[s])} — that's ≥ d, so <b>stop</b> checking ${nm(strip[s])}.` })
          break
        }
        comps++
        const d = dist(pts[strip[s]], pts[strip[t]])
        const better = d < best.d
        if (better) best = { a: strip[s], b: strip[t], d }
        show({ ...base, midX, dL: L.d, dR: R.d, d: best.d, key: 'scan', band: { x: midX, d: d0 }, strip,
          segs: [{ a: strip[s], b: strip[t], d, kind: 'check' }, ...(better ? [] : [{ ...best, kind: 'best' }])], bestPair: [best.a, best.b],
          msg: `Strip: dist(${nm(strip[s])}, ${nm(strip[t])}) = <b>${fmt(d)}</b>${better ? ` → <b>new best across the line!</b>` : ''}` })
      }
    }
    show({ ...base, midX, d: best.d, key: 'ret', segs: [{ ...best, kind: 'best' }], bestPair: [best.a, best.b],
      msg: `Return <b>${fmt(best.d)}</b> (${nm(best.a)}–${nm(best.b)}) from ${nm(lo)} … ${nm(hi)}.` })
    return best
  }

  if (pts.length < 2) { steps.value = { P: pts, list: [{ ...blank, ids: [], vars: [], msg: 'Add at least 2 points.' }] }; idx.value = 0; return }
  show({ key: 'call', msg: `${pts.length} points, labelled <b>A, B, C …</b> in order of x (sorted first). Brute force would check ${pts.length * (pts.length - 1) / 2} pairs.` })
  const best = rec(0, pts.length - 1, 0, [])
  list.push({ ...list[list.length - 1], range: null, ids: [], midX: null, oldLines: [], band: null, strip: [], done: true, key: 'ret',
    segs: [{ ...best, kind: 'best' }], bestPair: [best.a, best.b],
    msg: `<b>Closest pair: ${nm(best.a)} (${pts[best.a].x}, ${pts[best.a].y}) and ${nm(best.b)} (${pts[best.b].x}, ${pts[best.b].y}), distance ${fmt(best.d)}</b> — ${comps} distance checks vs ${pts.length * (pts.length - 1) / 2} for brute force.` })
  steps.value = { P: pts, list }
  idx.value = 0
}

/* ── input ── */
function addPoint(e) {
  const el = svg.value; if (!el) return
  const r = el.getBoundingClientRect()
  const vx = ((e.clientX - r.left) / r.width) * W, vy = ((e.clientY - r.top) / r.height) * H
  const x = Math.round(((vx - PAD) / (W - 2 * PAD)) * 100), y = Math.round(((H - PAD - vy) / (H - 2 * PAD)) * 100)
  if (x < 0 || x > 100 || y < 0 || y > 100) return
  if (raw.value.length >= 16) { error.value = 'Max 16 points'; return }
  if (raw.value.some(([px, py]) => px === x && py === y)) return
  error.value = ''
  raw.value.push([x, y]); build()
}
function randomize() {
  const n = 8 + Math.floor(Math.random() * 5), seen = new Set(), out = []
  while (out.length < n) {
    const x = 4 + Math.floor(Math.random() * 92), y = 4 + Math.floor(Math.random() * 92)
    if (!seen.has(x + ',' + y)) { seen.add(x + ',' + y); out.push([x, y]) }
  }
  raw.value = out; error.value = ''; build()
}
function reset() { raw.value = props.points.map(p => [...p]); error.value = ''; build() }
function clearAll() { raw.value = []; error.value = ''; build() }

/* ── playback ── */
const total = computed(() => (steps.value.list ? steps.value.list.length : 1))
function go(k) { idx.value = Math.max(0, Math.min(total.value - 1, k)) }
function stop() { playing.value = false; clearInterval(timer); timer = null }
function togglePlay() {
  if (playing.value) return stop()
  if (idx.value === total.value - 1) idx.value = 0
  playing.value = true
  timer = setInterval(() => { if (idx.value >= total.value - 1) return stop(); idx.value++ }, speed.value)
}
watch(speed, () => { if (playing.value) { stop(); togglePlay() } })
onBeforeUnmount(stop)

/* keep the highlighted code line in view */
watch([idx, tab, lang, steps], async () => {
  await nextTick()
  const box = codeBox.value
  const line = box && box.querySelector('.cp-line.hl')
  if (!line) return
  const top = line.offsetTop - box.offsetTop
  if (top < box.scrollTop + 10 || top > box.scrollTop + box.clientHeight - 30)
    box.scrollTo({ top: Math.max(0, top - box.clientHeight / 3), behavior: 'smooth' })
})

build()
</script>

<style scoped>
.cp {
  --red: #F05136; --red-dark: #C93E27; --red-soft: #FDEDE9; --ink: #141414; --char: #3A3A3A;
  --mute: #7A7A7A; --grey: #F5F5F5; --line: #E4E4E4; --green: #1E7A4B; --green-soft: #E9F4EE;
  font-family: 'Nunito Sans', sans-serif; color: var(--char);
  display: flex; flex-direction: column; gap: 8px; height: 412px; box-sizing: border-box;
}
.cp *, .cp *::before, .cp *::after { box-sizing: border-box; }
.mono, .cp-code, .cp-chip { font-family: 'Fira Code', Consolas, monospace; }

.cp-toolbar { display: flex; align-items: center; gap: 6px; background: var(--grey); border-radius: 10px; padding: 6px 10px; }
.cp-lbl { font-size: 12px; font-weight: 700; color: var(--mute); }
.cp-btn { font-family: inherit; font-size: 12px; font-weight: 700; padding: 5px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--ink); cursor: pointer; }
.cp-btn:disabled { opacity: .4; cursor: default; }
.cp-btn-play { border-color: var(--ink); background: var(--ink); color: #fff; min-width: 76px; }
.cp-select { font-family: inherit; font-size: 12px; padding: 4px 6px; border: 1px solid var(--line); border-radius: 6px; background: #fff; color: var(--ink); }
.cp-error { font-size: 11px; color: var(--red-dark); font-weight: 700; }
.cp-spacer { flex: 1; }

.cp-main { flex: 1; display: grid; grid-template-columns: 1.15fr 1fr; gap: 10px; min-height: 0; }
.cp-left { display: flex; flex-direction: column; gap: 6px; min-height: 0; }
.cp-chips { display: flex; flex-wrap: wrap; gap: 5px; }
.cp-chip { font-size: 11px; background: var(--grey); border-radius: 6px; padding: 3px 8px; }
.cp-chip b { color: var(--ink); }
.cp-chip b.hot { color: var(--red-dark); }
.cp-plot { width: 100%; height: auto; display: block; cursor: crosshair; }
.cp-plot circle { transition: r .2s, fill .2s; }

.cp-legend { display: flex; flex-wrap: wrap; gap: 10px; font-size: 10.5px; background: var(--grey); border-radius: 8px; padding: 4px 10px; }
.cp-legend span { display: flex; align-items: center; gap: 5px; }
.lg { width: 12px; height: 12px; border-radius: 3px; display: inline-block; }
.lg-dash { border-top: 2px dashed var(--ink); height: 0; border-radius: 0; }

.cp-msg { font-size: 12px; line-height: 1.45; background: var(--red-soft); color: var(--ink); border-radius: 8px; padding: 6px 10px; flex: 1; min-height: 0; overflow: auto; }
.cp-msg.done { background: var(--green-soft); }
.cp-stepno { display: block; font-size: 10px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: var(--red); margin-bottom: 2px; }
.cp-msg.done .cp-stepno { color: var(--green); }

.cp-right { display: flex; flex-direction: column; border: 1px solid var(--line); border-radius: 10px; overflow: hidden; min-height: 0; }
.cp-tabs { display: flex; gap: 4px; align-items: center; padding: 6px 8px; border-bottom: 1px solid var(--line); background: #fff; }
.cp-tab { font-family: inherit; font-size: 12px; font-weight: 700; padding: 4px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--char); cursor: pointer; }
.cp-tab.on { background: var(--red); border-color: var(--red); color: #fff; }
.cp-code { flex: 1; overflow: auto; padding: 6px 0; font-size: 10.5px; line-height: 1.5; background: #fff; position: relative; }
.cp-line { white-space: pre; padding: 0 10px; color: var(--char); }
.cp-line.hl { background: var(--red-soft); color: var(--red-dark); font-weight: 700; }
.cp-cx { padding: 10px; font-size: 11.5px; overflow: auto; }
.cp-cx table { width: 100%; border-collapse: collapse; font-size: inherit; }
.cp-cx th { background: var(--red); color: #fff; text-align: left; padding: 5px 8px; }
.cp-cx td { padding: 5px 8px; border-bottom: 1px solid var(--line); }
.cp-note { margin-top: 8px; background: var(--grey); border-radius: 8px; padding: 7px 10px; line-height: 1.5; }
</style>