<!--
  BubbleSortViz.vue — step-by-step Bubble Sort visualiser for Slidev
  Put this file in your project's components/ folder, then use <BubbleSortViz /> in a slide.
  Optional prop: :initial="[45, 12, 89, 34, 23, 70, 10, 58]"
-->
<template>
  <div class="bsv">
    <!-- ── toolbar ─────────────────────────────────────────── -->
    <div class="bsv-toolbar">
      <label class="bsv-lbl">Elements</label>
      <input class="bsv-input" v-model="inputText" @keydown="onKey" placeholder="e.g. 45 12 89 34" />
      <button class="bsv-btn bsv-btn-red" @click="build">▶ Visualize</button>
      <span v-if="error" class="bsv-error">{{ error }}</span>
      <div class="bsv-spacer"></div>
      <button class="bsv-btn" @click="go(0)" :disabled="idx === 0" title="First step">«</button>
      <button class="bsv-btn" @click="go(idx - 1)" :disabled="idx === 0">‹ Prev</button>
      <button class="bsv-btn bsv-btn-play" @click="togglePlay">{{ playing ? '❚❚ Pause' : '▶ Play' }}</button>
      <button class="bsv-btn" @click="go(idx + 1)" :disabled="idx === steps.length - 1">Next ›</button>
      <button class="bsv-btn" @click="go(steps.length - 1)" :disabled="idx === steps.length - 1" title="Last step">»</button>
      <select class="bsv-speed" v-model.number="speed" title="Speed">
        <option :value="1400">0.5×</option>
        <option :value="800">1×</option>
        <option :value="400">2×</option>
      </select>
    </div>

    <div class="bsv-main">
      <!-- ── LEFT: array + state ───────────────────────────── -->
      <div class="bsv-left">
        <div class="bsv-chips">
          <span class="bsv-chip">Pass i = <b class="v-red">{{ step.i ?? 'N/A' }}</b></span>
          <span class="bsv-chip">j = <b class="v-red">{{ step.j ?? 'N/A' }}</b></span>
          <span class="bsv-chip">Comparisons = <b>{{ step.comps }}</b></span>
          <span class="bsv-chip">Swaps = <b>{{ step.swaps }}</b></span>
          <span class="bsv-chip">temp = <b>{{ step.temp ?? 'N/A' }}</b></span>
          <span class="bsv-chip">swapped = <b>{{ step.swapped ?? 'N/A' }}</b></span>
        </div>

        <div class="bsv-stage" :style="{ width: stageW + 'px' }">
          <div
            v-for="(item, pos) in step.arr"
            :key="item.id"
            class="bsv-cell"
            :class="cellClass(pos)"
            :style="{ left: pos * (cellW + gap) + 'px', width: cellW + 'px', height: cellW + 'px', fontSize: cellW * 0.36 + 'px' }"
          >{{ item.val }}</div>
          <div class="bsv-idx" :style="{ top: cellW + 22 + 'px' }">
            <span v-for="(_, k) in step.arr" :key="'i' + k" :style="{ left: k * (cellW + gap) + 'px', width: cellW + 'px' }">
              [{{ k }}]
              <em v-if="step.j === k">j</em>
              <em v-if="step.j !== null && step.j + 1 === k">j+1</em>
            </span>
          </div>
        </div>

        <div class="bsv-legend">
          <span><i class="lg lg-unsorted"></i>Unsorted</span>
          <span><i class="lg lg-compare"></i>Comparing (j, j+1)</span>
          <span><i class="lg lg-swap"></i>Swapping</span>
          <span><i class="lg lg-sorted"></i>Sorted</span>
        </div>

        <div class="bsv-msg" :class="{ 'bsv-msg-done': step.done }">
          <span class="bsv-stepno">Step {{ idx + 1 }} / {{ steps.length }}</span>
          <span v-html="step.msg"></span>
        </div>
      </div>

      <!-- ── RIGHT: code / pseudocode / complexity ─────────── -->
      <div class="bsv-right">
        <div class="bsv-tabs">
          <button v-for="t in ['Code', 'Pseudocode', 'Complexity']" :key="t" class="bsv-tab" :class="{ on: tab === t }" @click="tab = t">{{ t }}</button>
          <div class="bsv-spacer"></div>
          <select v-if="tab === 'Code'" class="bsv-speed" v-model="lang">
            <option>Java</option><option>C++</option><option>Python</option><option>C</option>
          </select>
        </div>

        <div v-if="tab !== 'Complexity'" class="bsv-code">
          <div v-for="(ln, k) in shownCode" :key="tab + lang + k" class="bsv-line" :class="{ hl: ln.keys && ln.keys.some(k => step.keys.includes(k)) }">{{ ln.text || ' ' }}</div>
        </div>

        <div v-else class="bsv-cx">
          <table><tbody>
            <tr><th>Case</th><th>When</th><th>Time</th></tr>
            <tr><td>Best</td><td>Already sorted — 1 pass, no swaps, early exit</td><td class="mono">O(n)</td></tr>
            <tr><td>Average</td><td>Random order</td><td class="mono">O(n²)</td></tr>
            <tr><td>Worst</td><td>Reverse sorted — swap on every compare</td><td class="mono">O(n²)</td></tr>
            <tr><td>Space</td><td>Only temp, i, j, swapped</td><td class="mono">O(1)</td></tr>
          </tbody></table>
          <div class="bsv-note">
            Comparisons without early exit: (n−1) + (n−2) + … + 1 = <b>n(n−1)/2</b>.
            For this input (n = {{ n }}): at most <b>{{ n * (n - 1) / 2 }}</b>; this run used <b>{{ last.comps }}</b>.
          </div>
          <div class="bsv-note">Stable: equal elements keep their order (it swaps only on &gt;, never on =).</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onBeforeUnmount } from 'vue'

const props = defineProps({
  initial: { type: Array, default: () => [45, 12, 89, 34, 23, 70, 10, 58] },
})

/* ── source code, each line tagged with the step key it belongs to ── */
const CODE = {
  Java: [
    ['class BubbleSort {'],
    ['    void bubbleSort(int[] arr) {'],
    ['        int n = arr.length;', 'n'],
    ['        for (int i = 0; i < n - 1; i++) {', 'outer'],
    ['            boolean swapped = false;', 'init'],
    ['            for (int j = 0; j < n - i - 1; j++) {', 'inner'],
    ['                if (arr[j] > arr[j + 1]) {', 'if'],
    ['                    int temp = arr[j];', 'temp'],
    ['                    arr[j] = arr[j + 1];', 'a1'],
    ['                    arr[j + 1] = temp;', 'a2'],
    ['                    swapped = true;', 'set'],
    ['                }'],
    ['            }'],
    ['            if (!swapped) break;', 'check'],
    ['        }'],
    ['    }', 'end'],
    ['}'],
  ],
  Python: [
    ['def bubble_sort(arr):'],
    ['    n = len(arr)', 'n'],
    ['    for i in range(n - 1):', 'outer'],
    ['        swapped = False', 'init'],
    ['        for j in range(n - i - 1):', 'inner'],
    ['            if arr[j] > arr[j + 1]:', 'if'],
    ['                temp = arr[j]', 'temp'],
    ['                arr[j] = arr[j + 1]', 'a1'],
    ['                arr[j + 1] = temp', 'a2'],
    ['                swapped = True', 'set'],
    ['        if not swapped:', 'check'],
    ['            break', 'check'],
    ['    return arr', 'end'],
  ],
  C: [
    ['void bubbleSort(int arr[], int n) {', 'n'],
    ['    for (int i = 0; i < n - 1; i++) {', 'outer'],
    ['        int swapped = 0;', 'init'],
    ['        for (int j = 0; j < n - i - 1; j++) {', 'inner'],
    ['            if (arr[j] > arr[j + 1]) {', 'if'],
    ['                int temp = arr[j];', 'temp'],
    ['                arr[j] = arr[j + 1];', 'a1'],
    ['                arr[j + 1] = temp;', 'a2'],
    ['                swapped = 1;', 'set'],
    ['            }'],
    ['        }'],
    ['        if (!swapped) break;', 'check'],
    ['    }'],
    ['}', 'end'],
  ],
  'C++': [
    ['#include <vector>'],
    ['using namespace std;'],
    [''],
    ['void bubbleSort(vector<int>& arr) {'],
    ['    int n = arr.size();', 'n'],
    ['    for (int i = 0; i < n - 1; i++) {', 'outer'],
    ['        bool swapped = false;', 'init'],
    ['        for (int j = 0; j < n - i - 1; j++) {', 'inner'],
    ['            if (arr[j] > arr[j + 1]) {', 'if'],
    ['                int temp = arr[j];', 'temp'],
    ['                arr[j] = arr[j + 1];', 'a1'],
    ['                arr[j + 1] = temp;', 'a2'],
    ['                swapped = true;', 'set'],
    ['            }'],
    ['        }'],
    ['        if (!swapped) break;', 'check'],
    ['    }'],
    ['}', 'end'],
  ],
}
const PSEUDO = [
  ['BubbleSort(A[0 … n−1])', 'n'],
  ['  for i ← 0 to n−2', 'outer'],
  ['    swapped ← false', 'init'],
  ['    for j ← 0 to n−i−2', 'inner'],
  ['      if A[j] > A[j+1]', 'if'],
  ['        swap A[j] and A[j+1]', 'temp a1 a2'],
  ['        swapped ← true', 'set'],
  ['    if swapped = false', 'check'],
  ['      stop  // already sorted', 'check'],
  ['  return A', 'end'],
]

/* ── state ── */
const inputText = ref(props.initial.join(' '))
const error = ref('')
const steps = ref([])
const idx = ref(0)
const playing = ref(false)
const speed = ref(800)
const tab = ref('Code')
const lang = ref('Java')
let timer = null

const step = computed(() => steps.value[idx.value] || blank())
const last = computed(() => steps.value[steps.value.length - 1] || blank())
const n = computed(() => step.value.arr.length)
const gap = 8
const cellW = computed(() => Math.max(36, Math.min(58, Math.floor((470 - gap * (n.value - 1)) / Math.max(n.value, 1)))))
const stageW = computed(() => n.value * cellW.value + (n.value - 1) * gap)

const shownCode = computed(() =>
  (tab.value === 'Pseudocode' ? PSEUDO : CODE[lang.value]).map(([text, key]) => ({ text, keys: key ? key.split(' ') : null })),
)

// typing in the box must not trigger Slidev's slide shortcuts
function onKey(e) {
  e.stopPropagation()
  if (e.key === 'Enter') build()
}

function blank() {
  return { arr: [], i: null, j: null, comps: 0, swaps: 0, temp: null, swapped: null, cmp: [], swp: [], sorted: [], keys: [], msg: '', done: false }
}

/* ── build every step up front so Prev / Next are exact ── */
function build() {
  stop()
  const vals = inputText.value.split(/[\s,]+/).filter(Boolean).map(Number)
  if (!vals.length || vals.some(v => !Number.isInteger(v))) { error.value = 'Enter whole numbers separated by spaces'; return }
  if (vals.length < 2 || vals.length > 10) { error.value = 'Use 2 to 10 numbers'; return }
  error.value = ''

  let arr = vals.map((val, id) => ({ id, val }))
  const out = []
  let comps = 0, swaps = 0
  const sorted = new Set()
  const snap = (o) => out.push({
    arr: arr.map(x => ({ ...x })), i: null, j: null, comps, swaps, temp: null, swapped: null,
    cmp: [], swp: [], sorted: [...sorted], keys: [], done: false, ...o,
  })
  const N = arr.length
  const show = (a) => '[' + a.map(x => x.val).join(', ') + ']'

  snap({ keys: ['n'], msg: `n = ${N}. Start: <b>${show(arr)}</b>` })
  for (let i = 0; i < N - 1; i++) {
    snap({ i, keys: ['outer'], msg: `<b>Pass ${i + 1}</b> (i = ${i}): the largest unsorted value will bubble to index ${N - i - 1}.` })
    let swapped = false
    snap({ i, swapped: 'false', keys: ['init'], msg: 'Reset <b>swapped = false</b> for this pass.' })
    for (let j = 0; j < N - i - 1; j++) {
      comps++
      const a = arr[j].val, b = arr[j + 1].val
      const big = a > b
      snap({ i, j, swapped: String(swapped), cmp: [j, j + 1], keys: ['inner', 'if'],
        msg: `Compare arr[${j}] = <b>${a}</b> and arr[${j + 1}] = <b>${b}</b> → ${a} &gt; ${b}? <b>${big ? 'Yes, swap' : 'No, move on'}</b>` })
      if (big) {
        snap({ i, j, swapped: String(swapped), temp: a, swp: [j, j + 1], keys: ['temp'], msg: `Save <b>temp = ${a}</b>` })
        ;[arr[j], arr[j + 1]] = [arr[j + 1], arr[j]]
        swaps++
        snap({ i, j, swapped: String(swapped), temp: a, swp: [j, j + 1], keys: ['a1', 'a2'], msg: `Swap → <b>${show(arr)}</b>` })
        swapped = true
        snap({ i, j, swapped: 'true', temp: a, keys: ['set'], msg: 'Mark <b>swapped = true</b>' })
      }
    }
    sorted.add(N - i - 1)
    if (!swapped) {
      for (let k = 0; k < N; k++) sorted.add(k)
      snap({ i, swapped: 'false', keys: ['check'], msg: `No swaps in pass ${i + 1} → already sorted. <b>Stop early.</b>` })
      break
    }
    snap({ i, swapped: 'true', keys: ['check'], msg: `End of pass ${i + 1}: <b>${arr[N - i - 1].val}</b> is in its final place.` })
  }
  for (let k = 0; k < N; k++) sorted.add(k)
  snap({ keys: ['end'], done: true, msg: `Sorted: <b>${show(arr)}</b> — ${comps} comparisons, ${swaps} swaps.` })

  steps.value = out
  idx.value = 0
}

function go(k) { idx.value = Math.max(0, Math.min(steps.value.length - 1, k)) }
function stop() { playing.value = false; clearInterval(timer); timer = null }
function togglePlay() {
  if (playing.value) return stop()
  if (idx.value === steps.value.length - 1) idx.value = 0
  playing.value = true
  timer = setInterval(() => {
    if (idx.value >= steps.value.length - 1) return stop()
    idx.value++
  }, speed.value)
}
watch(speed, () => { if (playing.value) { stop(); togglePlay() } })
onBeforeUnmount(stop)

function cellClass(pos) {
  const s = step.value
  if (s.swp.includes(pos)) return 'is-swap'
  if (s.cmp.includes(pos)) return 'is-compare'
  if (s.sorted.includes(pos)) return 'is-sorted'
  return ''
}

build()
</script>

<style scoped>
.bsv {
  --red: #F05136; --red-dark: #C93E27; --red-soft: #FDEDE9; --ink: #141414; --char: #3A3A3A;
  --mute: #7A7A7A; --grey: #F5F5F5; --line: #E4E4E4; --green: #1E7A4B; --green-soft: #E9F4EE;
  font-family: 'Nunito Sans', sans-serif; color: var(--char);
  display: flex; flex-direction: column; gap: 8px; height: 412px; box-sizing: border-box;
}
.bsv *, .bsv *::before, .bsv *::after { box-sizing: border-box; }
.mono, .bsv-input, .bsv-chip, .bsv-code, .bsv-idx { font-family: 'Fira Code', Consolas, monospace; }

/* toolbar */
.bsv-toolbar { display: flex; align-items: center; gap: 6px; background: var(--grey); border-radius: 10px; padding: 6px 10px; }
.bsv-lbl { font-size: 12px; font-weight: 700; color: var(--mute); }
.bsv-input { width: 225px; font-size: 13px; padding: 5px 8px; border: 1px solid var(--line); border-radius: 6px; background: #fff; color: var(--ink); }
.bsv-btn { font-family: inherit; font-size: 12px; font-weight: 700; padding: 5px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--ink); cursor: pointer; }
.bsv-btn:disabled { opacity: .4; cursor: default; }
.bsv-btn-red { background: var(--red); border-color: var(--red); color: #fff; }
.bsv-btn-play { border-color: var(--ink); background: var(--ink); color: #fff; min-width: 76px; }
.bsv-speed { font-family: inherit; font-size: 12px; padding: 4px 6px; border: 1px solid var(--line); border-radius: 6px; background: #fff; color: var(--ink); }
.bsv-error { font-size: 11px; color: var(--red-dark); font-weight: 700; }
.bsv-spacer { flex: 1; }

.bsv-main { flex: 1; display: grid; grid-template-columns: 1.15fr 1fr; gap: 10px; min-height: 0; }

/* left panel */
.bsv-left { display: flex; flex-direction: column; gap: 8px; min-height: 0; }
.bsv-chips { display: flex; flex-wrap: wrap; gap: 5px; }
.bsv-chip { font-size: 11px; background: var(--grey); border-radius: 6px; padding: 3px 8px; color: var(--char); }
.bsv-chip b { color: var(--ink); }
.bsv-chip b.v-red { color: var(--red-dark); }

.bsv-stage { position: relative; height: 118px; margin: 20px auto 0; }
.bsv-cell {
  position: absolute; top: 0; display: flex; align-items: center; justify-content: center;
  border-radius: 10px; border: 2px solid var(--char); background: #fff; color: var(--ink);
  font-weight: 800; font-family: 'Fira Code', Consolas, monospace;
  transition: left .45s ease, transform .3s ease, background .25s, border-color .25s, color .25s;
}
.bsv-cell.is-compare { background: var(--ink); border-color: var(--ink); color: #fff; transform: translateY(-6px); }
.bsv-cell.is-swap { background: var(--red); border-color: var(--red); color: #fff; transform: translateY(-16px); box-shadow: 0 8px 16px rgba(240,81,54,.3); }
.bsv-cell.is-sorted { background: var(--green-soft); border-color: var(--green); color: var(--green); }

.bsv-idx { position: absolute; left: 0; right: 0; height: 30px; font-size: 11px; color: var(--mute); }
.bsv-idx span { position: absolute; text-align: center; font-weight: 700; }
.bsv-idx em { display: block; font-style: normal; color: var(--red-dark); font-size: 10px; }

.bsv-legend { display: flex; flex-wrap: wrap; gap: 12px; font-size: 11px; background: var(--grey); border-radius: 8px; padding: 6px 10px; }
.bsv-legend span { display: flex; align-items: center; gap: 5px; }
.lg { width: 12px; height: 12px; border-radius: 3px; display: inline-block; border: 2px solid var(--char); }
.lg-compare { background: var(--ink); border-color: var(--ink); }
.lg-swap { background: var(--red); border-color: var(--red); }
.lg-sorted { background: var(--green-soft); border-color: var(--green); }

.bsv-msg { font-size: 12px; line-height: 1.45; background: var(--red-soft); color: var(--ink); border-radius: 8px; padding: 8px 10px; min-height: 52px; }
.bsv-msg-done { background: var(--green-soft); }
.bsv-stepno { display: block; font-size: 10px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: var(--red); margin-bottom: 2px; }
.bsv-msg-done .bsv-stepno { color: var(--green); }

/* right panel */
.bsv-right { display: flex; flex-direction: column; border: 1px solid var(--line); border-radius: 10px; overflow: hidden; min-height: 0; }
.bsv-tabs { display: flex; gap: 4px; align-items: center; padding: 6px 8px; border-bottom: 1px solid var(--line); background: #fff; }
.bsv-tab { font-family: inherit; font-size: 12px; font-weight: 700; padding: 4px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--char); cursor: pointer; }
.bsv-tab.on { background: var(--red); border-color: var(--red); color: #fff; }
.bsv-code { flex: 1; overflow: auto; padding: 6px 0; font-size: 11px; line-height: 1.55; background: #fff; }
.bsv-line { white-space: pre; padding: 0 10px; color: var(--char); }
.bsv-line.hl { background: var(--red-soft); color: var(--red-dark); font-weight: 700; }

.bsv-cx { padding: 10px; font-size: 11.5px; overflow: auto; }
.bsv-cx table { width: 100%; border-collapse: collapse; font-size: inherit; }
.bsv-cx th { background: var(--red); color: #fff; text-align: left; padding: 5px 8px; }
.bsv-cx td { padding: 5px 8px; border-bottom: 1px solid var(--line); }
.bsv-note { margin-top: 8px; background: var(--grey); border-radius: 8px; padding: 7px 10px; line-height: 1.5; }
</style>