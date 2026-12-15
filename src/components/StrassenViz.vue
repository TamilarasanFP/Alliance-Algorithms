<!--
  StrassenViz.vue — step-by-step Strassen's matrix multiplication (2 × 2) for Slidev.
  Put this file in your project's components/ folder, then use <StrassenViz /> in a slide.
  Optional props: :a="[1, 3, 7, 5]"  :b="[6, 8, 4, 2]"   (row by row: [x11, x12, x21, x22])
  The numbers in A and B can be edited live on the slide.
-->
<template>
  <div class="sv">
    <!-- toolbar -->
    <div class="sv-toolbar">
      <span class="sv-lbl">Edit any number in A or B, or</span>
      <button class="sv-btn" @click="randomize">🎲 Random</button>
      <button class="sv-btn" @click="reset">Reset</button>
      <div class="sv-spacer"></div>
      <button class="sv-btn" @click="go(0)" :disabled="idx === 0" title="First step">«</button>
      <button class="sv-btn" @click="go(idx - 1)" :disabled="idx === 0">‹ Prev</button>
      <button class="sv-btn sv-btn-play" @click="togglePlay">{{ playing ? '❚❚ Pause' : '▶ Play' }}</button>
      <button class="sv-btn" @click="go(idx + 1)" :disabled="idx === steps.length - 1">Next ›</button>
      <button class="sv-btn" @click="go(steps.length - 1)" :disabled="idx === steps.length - 1" title="Last step">»</button>
      <select class="sv-select" v-model.number="speed" title="Speed">
        <option :value="2000">0.5×</option>
        <option :value="1200">1×</option>
        <option :value="600">2×</option>
      </select>
    </div>

    <div class="sv-main">
      <!-- LEFT -->
      <div class="sv-left">
        <div class="sv-chips">
          <span class="sv-chip">Multiplications = <b class="hot">{{ step.mults }}</b> / 7</span>
          <span class="sv-chip">Add / Sub = <b class="hot">{{ step.adds }}</b> / 18</span>
          <span class="sv-chip">School method needs <b>8</b> multiplications</span>
        </div>

        <!-- A × B = C -->
        <div class="sv-eq">
          <div class="sv-mat">
            <div class="sv-mname">A</div>
            <div class="sv-grid">
              <div v-for="k in 4" :key="'a' + k" class="sv-cell" :class="{ on: step.hlA.includes(k - 1) }">
                <input v-model.number="a[k - 1]" @keydown.stop @change="rebuild" />
                <span class="sv-sub">A{{ names[k - 1] }}</span>
              </div>
            </div>
          </div>
          <div class="sv-op">×</div>
          <div class="sv-mat">
            <div class="sv-mname">B</div>
            <div class="sv-grid">
              <div v-for="k in 4" :key="'b' + k" class="sv-cell" :class="{ on: step.hlB.includes(k - 1) }">
                <input v-model.number="b[k - 1]" @keydown.stop @change="rebuild" />
                <span class="sv-sub">B{{ names[k - 1] }}</span>
              </div>
            </div>
          </div>
          <div class="sv-op">=</div>
          <div class="sv-mat">
            <div class="sv-mname">C</div>
            <div class="sv-grid">
              <div v-for="k in 4" :key="'c' + k" class="sv-cell sv-c"
                :class="{ filled: step.c[k - 1] !== null, now: step.hlC === k - 1, ok: step.done }">
                <span class="sv-val">{{ step.c[k - 1] ?? '?' }}</span>
                <span class="sv-sub">C{{ names[k - 1] }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- M1..M7 -->
        <div class="sv-ms">
          <div v-for="(m, k) in step.m" :key="'m' + k" class="sv-m"
            :class="{ filled: m !== null, now: step.nowM === k, used: step.hlM.includes(k) }">
            <span class="sv-mlbl">M{{ k + 1 }}</span>
            <span class="sv-mval">{{ m ?? '·' }}</span>
          </div>
        </div>

        <div class="sv-msg" :class="{ done: step.done }">
          <span class="sv-stepno">Step {{ idx + 1 }} / {{ steps.length }} · {{ step.phase }}</span>
          <span class="sv-formula" v-html="step.msg"></span>
        </div>
      </div>

      <!-- RIGHT -->
      <div class="sv-right">
        <div class="sv-tabs">
          <button v-for="t in ['Code', 'Formulas', 'Complexity']" :key="t" class="sv-tab" :class="{ on: tab === t }" @click="tab = t">{{ t }}</button>
          <div class="sv-spacer"></div>
          <select v-if="tab === 'Code'" class="sv-select" v-model="lang">
            <option v-for="l in Object.keys(CODE)" :key="l">{{ l }}</option>
          </select>
        </div>

        <div v-if="tab === 'Code'" class="sv-code">
          <div v-for="(ln, k) in CODE[lang]" :key="lang + k" class="sv-line" :class="{ hl: ln[1] && ln[1] === step.key }">{{ ln[0] || ' ' }}</div>
          <div class="sv-codenote">For n × n matrices, each A[i][j] is an n/2 × n/2 <b>block</b> and every * is a <b>recursive</b> Strassen call.</div>
        </div>

        <div v-else-if="tab === 'Formulas'" class="sv-code">
          <div v-for="(f, k) in FORMULAS" :key="'f' + k" class="sv-line" :class="{ hl: f[1] === step.key }">{{ f[0] || ' ' }}</div>
        </div>

        <div v-else class="sv-cx">
          <table><tbody>
            <tr><th>Method</th><th>Recurrence</th><th>Time</th></tr>
            <tr><td>School method</td><td>—</td><td class="mono">Θ(n³)</td></tr>
            <tr><td>Plain divide &amp; conquer</td><td class="mono">8T(n/2) + n²</td><td class="mono">Θ(n³)</td></tr>
            <tr><td>Strassen</td><td class="mono">7T(n/2) + n²</td><td class="mono">Θ(n<sup>2.81</sup>)</td></tr>
          </tbody></table>
          <div class="sv-note">log₂7 ≈ 2.807. Saving one multiplication per level adds up: for n = 1,024, about <b>28 crore</b> multiplications instead of <b>107 crore</b>.</div>
          <div class="sv-note">Cost: 18 additions/subtractions instead of 4, extra memory for the M blocks, and slightly less numerical stability. Used only above a size cut-off.</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onBeforeUnmount } from 'vue'

const props = defineProps({
  a: { type: Array, default: () => [1, 3, 7, 5] },
  b: { type: Array, default: () => [6, 8, 4, 2] },
})

const names = ['11', '12', '21', '22']
const a = ref([...props.a])
const b = ref([...props.b])

const CODE = {
  Java: [
    ['int[][] strassen(int[][] A, int[][] B) {'],
    ['    int M1 = (A[0][0] + A[1][1]) * (B[0][0] + B[1][1]);', 'm1'],
    ['    int M2 = (A[1][0] + A[1][1]) * B[0][0];', 'm2'],
    ['    int M3 = A[0][0] * (B[0][1] - B[1][1]);', 'm3'],
    ['    int M4 = A[1][1] * (B[1][0] - B[0][0]);', 'm4'],
    ['    int M5 = (A[0][0] + A[0][1]) * B[1][1];', 'm5'],
    ['    int M6 = (A[1][0] - A[0][0]) * (B[0][0] + B[0][1]);', 'm6'],
    ['    int M7 = (A[0][1] - A[1][1]) * (B[1][0] + B[1][1]);', 'm7'],
    ['    int[][] C = new int[2][2];'],
    ['    C[0][0] = M1 + M4 - M5 + M7;', 'c0'],
    ['    C[0][1] = M3 + M5;', 'c1'],
    ['    C[1][0] = M2 + M4;', 'c2'],
    ['    C[1][1] = M1 - M2 + M3 + M6;', 'c3'],
    ['    return C;', 'check'],
    ['}'],
  ],
  'C++': [
    ['vector<vector<int>> strassen(const vector<vector<int>>& A,'],
    ['                             const vector<vector<int>>& B) {'],
    ['    int M1 = (A[0][0] + A[1][1]) * (B[0][0] + B[1][1]);', 'm1'],
    ['    int M2 = (A[1][0] + A[1][1]) * B[0][0];', 'm2'],
    ['    int M3 = A[0][0] * (B[0][1] - B[1][1]);', 'm3'],
    ['    int M4 = A[1][1] * (B[1][0] - B[0][0]);', 'm4'],
    ['    int M5 = (A[0][0] + A[0][1]) * B[1][1];', 'm5'],
    ['    int M6 = (A[1][0] - A[0][0]) * (B[0][0] + B[0][1]);', 'm6'],
    ['    int M7 = (A[0][1] - A[1][1]) * (B[1][0] + B[1][1]);', 'm7'],
    ['    return {{ M1 + M4 - M5 + M7,  M3 + M5 },', 'c0'],
    ['            { M2 + M4,  M1 - M2 + M3 + M6 }};', 'c3'],
    ['}'],
  ],
  Python: [
    ['def strassen(A, B):'],
    ['    M1 = (A[0][0] + A[1][1]) * (B[0][0] + B[1][1])', 'm1'],
    ['    M2 = (A[1][0] + A[1][1]) * B[0][0]', 'm2'],
    ['    M3 = A[0][0] * (B[0][1] - B[1][1])', 'm3'],
    ['    M4 = A[1][1] * (B[1][0] - B[0][0])', 'm4'],
    ['    M5 = (A[0][0] + A[0][1]) * B[1][1]', 'm5'],
    ['    M6 = (A[1][0] - A[0][0]) * (B[0][0] + B[0][1])', 'm6'],
    ['    M7 = (A[0][1] - A[1][1]) * (B[1][0] + B[1][1])', 'm7'],
    ['    C11 = M1 + M4 - M5 + M7', 'c0'],
    ['    C12 = M3 + M5', 'c1'],
    ['    C21 = M2 + M4', 'c2'],
    ['    C22 = M1 - M2 + M3 + M6', 'c3'],
    ['    return [[C11, C12], [C21, C22]]', 'check'],
  ],
  C: [
    ['void strassen(int A[2][2], int B[2][2], int C[2][2]) {'],
    ['    int M1 = (A[0][0] + A[1][1]) * (B[0][0] + B[1][1]);', 'm1'],
    ['    int M2 = (A[1][0] + A[1][1]) * B[0][0];', 'm2'],
    ['    int M3 = A[0][0] * (B[0][1] - B[1][1]);', 'm3'],
    ['    int M4 = A[1][1] * (B[1][0] - B[0][0]);', 'm4'],
    ['    int M5 = (A[0][0] + A[0][1]) * B[1][1];', 'm5'],
    ['    int M6 = (A[1][0] - A[0][0]) * (B[0][0] + B[0][1]);', 'm6'],
    ['    int M7 = (A[0][1] - A[1][1]) * (B[1][0] + B[1][1]);', 'm7'],
    ['    C[0][0] = M1 + M4 - M5 + M7;', 'c0'],
    ['    C[0][1] = M3 + M5;', 'c1'],
    ['    C[1][0] = M2 + M4;', 'c2'],
    ['    C[1][1] = M1 - M2 + M3 + M6;', 'c3'],
    ['}', 'check'],
  ],
}

const FORMULAS = [
  ['Split A, B into 2 × 2 blocks', 'split'],
  [''],
  ['M1 = (A11 + A22)(B11 + B22)', 'm1'],
  ['M2 = (A21 + A22) B11', 'm2'],
  ['M3 = A11 (B12 − B22)', 'm3'],
  ['M4 = A22 (B21 − B11)', 'm4'],
  ['M5 = (A11 + A12) B22', 'm5'],
  ['M6 = (A21 − A11)(B11 + B12)', 'm6'],
  ['M7 = (A12 − A22)(B21 + B22)', 'm7'],
  [''],
  ['C11 = M1 + M4 − M5 + M7', 'c0'],
  ['C12 = M3 + M5', 'c1'],
  ['C21 = M2 + M4', 'c2'],
  ['C22 = M1 − M2 + M3 + M6', 'c3'],
  [''],
  ['Check against the school method', 'check'],
]

/* number formatting: wrap negatives in brackets inside formulas */
const f = (x) => (x < 0 ? `(${x})` : `${x}`)
const minus = (s) => s.replace(/-/g, '−')

/* M definitions: [A cells, B cells, symbolic, (a,b) => [left factor, right factor, numeric text], add/sub count] */
const MDEF = [
  [[0, 3], [0, 3], '(A11 + A22) · (B11 + B22)', (A, B) => [A[0] + A[3], B[0] + B[3], `(${A[0]} + ${f(A[3])}) · (${B[0]} + ${f(B[3])})`], 2],
  [[2, 3], [0], '(A21 + A22) · B11', (A, B) => [A[2] + A[3], B[0], `(${A[2]} + ${f(A[3])}) · ${f(B[0])}`], 1],
  [[0], [1, 3], 'A11 · (B12 − B22)', (A, B) => [A[0], B[1] - B[3], `${f(A[0])} · (${B[1]} − ${f(B[3])})`], 1],
  [[3], [2, 0], 'A22 · (B21 − B11)', (A, B) => [A[3], B[2] - B[0], `${f(A[3])} · (${B[2]} − ${f(B[0])})`], 1],
  [[0, 1], [3], '(A11 + A12) · B22', (A, B) => [A[0] + A[1], B[3], `(${A[0]} + ${f(A[1])}) · ${f(B[3])}`], 1],
  [[2, 0], [0, 1], '(A21 − A11) · (B11 + B12)', (A, B) => [A[2] - A[0], B[0] + B[1], `(${A[2]} − ${f(A[0])}) · (${B[0]} + ${f(B[1])})`], 2],
  [[1, 3], [2, 3], '(A12 − A22) · (B21 + B22)', (A, B) => [A[1] - A[3], B[2] + B[3], `(${A[1]} − ${f(A[3])}) · (${B[2]} + ${f(B[3])})`], 2],
]
/* C definitions: [M terms with signs, symbolic, add/sub count] */
const CDEF = [
  [[[0, 1], [3, 1], [4, -1], [6, 1]], 'M1 + M4 − M5 + M7', 3],
  [[[2, 1], [4, 1]], 'M3 + M5', 1],
  [[[1, 1], [3, 1]], 'M2 + M4', 1],
  [[[0, 1], [1, -1], [2, 1], [5, 1]], 'M1 − M2 + M3 + M6', 3],
]

const steps = ref([])
const idx = ref(0)
const playing = ref(false)
const speed = ref(1200)
const tab = ref('Code')
const lang = ref('Java')
let timer = null

const blank = { m: Array(7).fill(null), c: Array(4).fill(null), hlA: [], hlB: [], hlM: [], hlC: null, nowM: null, mults: 0, adds: 0, key: '', msg: '', phase: '', done: false }
const step = computed(() => steps.value[idx.value] || blank)

function rebuild() {
  stop()
  const A = a.value.map(v => Number(v) || 0)
  const B = b.value.map(v => Number(v) || 0)
  a.value = [...A]; b.value = [...B]
  const out = []
  const m = Array(7).fill(null), c = Array(4).fill(null)
  let mults = 0, adds = 0
  const push = (o) => out.push({ ...blank, m: [...m], c: [...c], mults, adds, ...o })

  push({ key: 'split', phase: 'Divide', msg: 'Treat A and B as 2 × 2 grids of <b>blocks</b>. Strassen needs only <b>7</b> block multiplications, M1 … M7.' })
  MDEF.forEach(([ca, cb, sym, fn, nAdd], k) => {
    const [l, r, num] = fn(A, B)
    m[k] = l * r; mults++; adds += nAdd
    push({ key: 'm' + (k + 1), phase: `Multiply (${k + 1} of 7)`, hlA: ca, hlB: cb, nowM: k,
      msg: `<b>M${k + 1}</b> = ${sym}<br>= ${minus(num)} = ${f(l)} · ${f(r)} = <b>${m[k]}</b>` })
  })
  CDEF.forEach(([terms, sym, nAdd], k) => {
    const val = terms.reduce((s, [mi, sg]) => s + sg * m[mi], 0)
    const num = terms.map(([mi, sg], t) => (t === 0 ? '' : sg > 0 ? ' + ' : ' − ') + f(m[mi])).join('')
    c[k] = val; adds += nAdd
    push({ key: 'c' + k, phase: `Combine (${k + 1} of 4)`, hlM: terms.map(t => t[0]), hlC: k,
      msg: `<b>C${names[k]}</b> = ${sym}<br>= ${minus(num)} = <b>${val}</b>` })
  })
  const std = [A[0] * B[0] + A[1] * B[2], A[0] * B[1] + A[1] * B[3], A[2] * B[0] + A[3] * B[2], A[2] * B[1] + A[3] * B[3]]
  const okAll = std.every((v, k) => v === c[k])
  push({ key: 'check', phase: 'Check', done: true,
    msg: `School method: C11 = ${A[0]}·${f(B[0])} + ${f(A[1])}·${f(B[2])} = <b>${std[0]}</b>, C12 = <b>${std[1]}</b>, C21 = <b>${std[2]}</b>, C22 = <b>${std[3]}</b> → ${okAll ? '<b>same answer ✔</b>' : '<b>mismatch!</b>'} using 7 multiplications instead of 8.` })

  steps.value = out
  idx.value = 0
}

function randomize() {
  const r = () => Math.floor(Math.random() * 19) - 4   // −4 … 14
  a.value = [r(), r(), r(), r()]; b.value = [r(), r(), r(), r()]
  rebuild()
}
function reset() { a.value = [...props.a]; b.value = [...props.b]; rebuild() }

function go(k) { idx.value = Math.max(0, Math.min(steps.value.length - 1, k)) }
function stop() { playing.value = false; clearInterval(timer); timer = null }
function togglePlay() {
  if (playing.value) return stop()
  if (idx.value === steps.value.length - 1) idx.value = 0
  playing.value = true
  timer = setInterval(() => { if (idx.value >= steps.value.length - 1) return stop(); idx.value++ }, speed.value)
}
watch(speed, () => { if (playing.value) { stop(); togglePlay() } })
onBeforeUnmount(stop)

rebuild()
</script>

<style scoped>
.sv {
  --red: #F05136; --red-dark: #C93E27; --red-soft: #FDEDE9; --ink: #141414; --char: #3A3A3A;
  --mute: #7A7A7A; --grey: #F5F5F5; --line: #E4E4E4; --green: #1E7A4B; --green-soft: #E9F4EE;
  font-family: 'Nunito Sans', sans-serif; color: var(--char);
  display: flex; flex-direction: column; gap: 8px; height: 412px; box-sizing: border-box;
}
.sv *, .sv *::before, .sv *::after { box-sizing: border-box; }
.mono, .sv-code, .sv-chip, .sv-cell input, .sv-val, .sv-mval { font-family: 'Fira Code', Consolas, monospace; }

.sv-toolbar { display: flex; align-items: center; gap: 6px; background: var(--grey); border-radius: 10px; padding: 6px 10px; }
.sv-lbl { font-size: 12px; font-weight: 700; color: var(--mute); }
.sv-btn { font-family: inherit; font-size: 12px; font-weight: 700; padding: 5px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--ink); cursor: pointer; }
.sv-btn:disabled { opacity: .4; cursor: default; }
.sv-btn-play { border-color: var(--ink); background: var(--ink); color: #fff; min-width: 76px; }
.sv-select { font-family: inherit; font-size: 12px; padding: 4px 6px; border: 1px solid var(--line); border-radius: 6px; background: #fff; color: var(--ink); }
.sv-spacer { flex: 1; }

.sv-main { flex: 1; display: grid; grid-template-columns: 1.15fr 1fr; gap: 10px; min-height: 0; }
.sv-left { display: flex; flex-direction: column; gap: 8px; min-height: 0; }
.sv-chips { display: flex; flex-wrap: wrap; gap: 5px; }
.sv-chip { font-size: 11px; background: var(--grey); border-radius: 6px; padding: 3px 8px; }
.sv-chip b { color: var(--ink); }
.sv-chip b.hot { color: var(--red-dark); }

/* matrices */
.sv-eq { display: flex; align-items: center; justify-content: center; gap: 10px; }
.sv-mat { display: flex; flex-direction: column; align-items: center; gap: 3px; }
.sv-mname { font-size: 13px; font-weight: 900; color: var(--ink); }
.sv-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 5px; padding: 6px; border-left: 3px solid var(--ink); border-right: 3px solid var(--ink); border-radius: 6px; }
.sv-cell { position: relative; width: 52px; height: 46px; border: 2px solid var(--char); border-radius: 8px; background: #fff;
  display: flex; align-items: center; justify-content: center; transition: background .25s, border-color .25s, transform .25s; }
.sv-cell input { width: 100%; height: 100%; border: none; background: transparent; text-align: center; font-size: 16px; font-weight: 800; color: var(--ink); outline: none; padding: 0 0 8px; }
.sv-cell.on { background: var(--ink); border-color: var(--ink); transform: translateY(-3px); }
.sv-cell.on input { color: #fff; }
.sv-sub { position: absolute; bottom: 2px; font-size: 8px; font-weight: 700; color: var(--mute); pointer-events: none; }
.sv-cell.on .sv-sub { color: #BFBFBF; }
.sv-op { font-size: 22px; font-weight: 900; color: var(--mute); }
.sv-c { border-style: dashed; border-color: var(--line); }
.sv-val { font-size: 15px; font-weight: 800; color: var(--mute); padding-bottom: 8px; }
.sv-c.filled { border-style: solid; border-color: var(--green); background: var(--green-soft); }
.sv-c.filled .sv-val { color: var(--green); }
.sv-c.now { border-color: var(--red); background: var(--red); transform: translateY(-3px); }
.sv-c.now .sv-val, .sv-c.now .sv-sub { color: #fff; }
.sv-c.ok { background: var(--green); border-color: var(--green); }
.sv-c.ok .sv-val, .sv-c.ok .sv-sub { color: #fff; }

/* M row */
.sv-ms { display: grid; grid-template-columns: repeat(7, 1fr); gap: 5px; }
.sv-m { border: 2px dashed var(--line); border-radius: 8px; padding: 4px 2px; display: flex; flex-direction: column; align-items: center; transition: all .25s; }
.sv-mlbl { font-size: 10px; font-weight: 800; color: var(--mute); }
.sv-mval { font-size: 13px; font-weight: 800; color: var(--mute); }
.sv-m.filled { border-style: solid; border-color: var(--char); }
.sv-m.filled .sv-mval { color: var(--ink); }
.sv-m.now { background: var(--red); border-color: var(--red); transform: translateY(-3px); }
.sv-m.now .sv-mlbl, .sv-m.now .sv-mval { color: #fff; }
.sv-m.used { background: var(--ink); border-color: var(--ink); transform: translateY(-3px); }
.sv-m.used .sv-mlbl, .sv-m.used .sv-mval { color: #fff; }

.sv-msg { font-size: 12px; line-height: 1.5; background: var(--red-soft); color: var(--ink); border-radius: 8px; padding: 8px 10px; flex: 1; min-height: 0; overflow: auto; }
.sv-msg.done { background: var(--green-soft); }
.sv-stepno { display: block; font-size: 10px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: var(--red); margin-bottom: 2px; }
.sv-msg.done .sv-stepno { color: var(--green); }
.sv-formula { font-family: 'Fira Code', Consolas, monospace; font-size: 12px; }

/* right panel */
.sv-right { display: flex; flex-direction: column; border: 1px solid var(--line); border-radius: 10px; overflow: hidden; min-height: 0; }
.sv-tabs { display: flex; gap: 4px; align-items: center; padding: 6px 8px; border-bottom: 1px solid var(--line); background: #fff; }
.sv-tab { font-family: inherit; font-size: 12px; font-weight: 700; padding: 4px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--char); cursor: pointer; }
.sv-tab.on { background: var(--red); border-color: var(--red); color: #fff; }
.sv-code { flex: 1; overflow: auto; padding: 6px 0; font-size: 10.5px; line-height: 1.6; background: #fff; }
.sv-line { white-space: pre; padding: 0 10px; color: var(--char); }
.sv-line.hl { background: var(--red-soft); color: var(--red-dark); font-weight: 700; }
.sv-codenote { font-family: 'Nunito Sans', sans-serif; font-size: 11px; margin: 8px 10px 0; padding: 6px 8px; background: var(--grey); border-radius: 6px; }
.sv-cx { padding: 10px; font-size: 11.5px; overflow: auto; }
.sv-cx table { width: 100%; border-collapse: collapse; font-size: inherit; }
.sv-cx th { background: var(--red); color: #fff; text-align: left; padding: 5px 8px; }
.sv-cx td { padding: 5px 8px; border-bottom: 1px solid var(--line); }
.sv-note { margin-top: 8px; background: var(--grey); border-radius: 8px; padding: 7px 10px; line-height: 1.5; }
</style>