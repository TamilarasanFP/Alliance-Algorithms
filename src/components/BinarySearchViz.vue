<!--
  BinarySearchViz.vue — standalone step-by-step Binary Search visualiser for Slidev.
  Put this file in your project's components/ folder, then use <BinarySearchViz /> in a slide.
  Optional props: :initial="[3, 9, 14, 21, 27, 35, 42, 56, 68, 77]"  :search-key="42"
  Unsorted input is sorted automatically (binary search needs sorted data).
-->
<template>
  <div class="av">
    <!-- toolbar -->
    <div class="av-toolbar">
      <label class="av-lbl">Elements</label>
      <input class="av-input" v-model="inputText" @keydown="onKey" placeholder="e.g. 45 12 89 34" />
      <template v-if="algo.keyInput">
        <label class="av-lbl">{{ algo.keyInput.label }}</label>
        <input class="av-input av-input-key" v-model="keyText" @keydown="onKey" />
      </template>
      <button class="av-btn av-btn-red" @click="build">▶ Visualize</button>
      <span v-if="error" class="av-error">{{ error }}</span>
      <div class="av-spacer"></div>
      <button class="av-btn" @click="go(0)" :disabled="idx === 0" title="First step">«</button>
      <button class="av-btn" @click="go(idx - 1)" :disabled="idx === 0">‹ Prev</button>
      <button class="av-btn av-btn-play" @click="togglePlay">{{ playing ? '❚❚ Pause' : '▶ Play' }}</button>
      <button class="av-btn" @click="go(idx + 1)" :disabled="idx === steps.length - 1">Next ›</button>
      <button class="av-btn" @click="go(steps.length - 1)" :disabled="idx === steps.length - 1" title="Last step">»</button>
      <select class="av-select" v-model.number="speed" title="Speed">
        <option :value="1400">0.5×</option>
        <option :value="800">1×</option>
        <option :value="400">2×</option>
      </select>
    </div>

    <div class="av-main">
      <!-- left: array + state -->
      <div class="av-left">
        <div class="av-chips">
          <span v-for="[name, val, hot] in step.vars" :key="name" class="av-chip">{{ name }} = <b :class="{ hot }">{{ val ?? 'N/A' }}</b></span>
        </div>

        <div class="av-stage" :style="{ width: stageW + 'px' }">
          <div
            v-for="c in step.cells" :key="c.id"
            class="av-cell" :class="['st-' + (c.st || 'none'), { lift: c.lift }]"
            :style="{ left: c.pos * (cellW + gap) + 'px', width: cellW + 'px', height: cellW + 'px', fontSize: cellW * 0.36 + 'px' }"
          >{{ c.val }}</div>
          <div class="av-idx" :style="{ top: cellW + 8 + 'px' }">
            <span v-for="k in n" :key="'i' + k" :style="{ left: (k - 1) * (cellW + gap) + 'px', width: cellW + 'px' }">
              [{{ k - 1 }}]
              <em v-for="m in (step.marks[k - 1] || [])" :key="m">{{ m }}</em>
            </span>
          </div>
        </div>

        <div class="av-legend">
          <span v-for="[label, st] in algo.legend" :key="label"><i class="lg" :class="'st-' + st"></i>{{ label }}</span>
        </div>

        <div class="av-msg" :class="{ done: step.done }">
          <span class="av-stepno">Step {{ idx + 1 }} / {{ steps.length }}</span>
          <span v-html="step.msg"></span>
        </div>
      </div>

      <!-- right: code / pseudocode / complexity -->
      <div class="av-right">
        <div class="av-tabs">
          <button v-for="t in ['Code', 'Pseudocode', 'Complexity']" :key="t" class="av-tab" :class="{ on: tab === t }" @click="tab = t">{{ t }}</button>
          <div class="av-spacer"></div>
          <select v-if="tab === 'Code'" class="av-select" v-model="lang">
            <option v-for="l in Object.keys(algo.code)" :key="l">{{ l }}</option>
          </select>
        </div>

        <div v-if="tab !== 'Complexity'" class="av-code">
          <div v-for="(ln, k) in shownCode" :key="tab + lang + k" class="av-line" :class="{ hl: ln.keys && ln.keys.some(x => step.keys.includes(x)) }">{{ ln.text || ' ' }}</div>
        </div>

        <div v-else class="av-cx">
          <table><tbody>
            <tr><th>Case</th><th>When</th><th>Time</th></tr>
            <tr v-for="r in algo.complexity" :key="r[0]"><td>{{ r[0] }}</td><td>{{ r[1] }}</td><td class="mono">{{ r[2] }}</td></tr>
          </tbody></table>
          <div v-for="(note, k) in algo.notes(n, last)" :key="k" class="av-note" v-html="note"></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onBeforeUnmount } from 'vue'

const props = defineProps({
  initial: { type: Array, default: () => [3, 9, 14, 21, 27, 35, 42, 56, 68, 77] },
  searchKey: { type: Number, default: 42 },
})

/* ───────── Binary search: code, pseudocode and step generator ───────── */
const code = {
  Java: [
    ['class BinarySearch {'],
    ['    int binarySearch(int[] arr, int key) {', 'start'],
    ['        int lo = 0, hi = arr.length - 1;', 'init'],
    ['        while (lo <= hi) {', 'while'],
    ['            int mid = lo + (hi - lo) / 2;', 'mid'],
    ['            if (arr[mid] == key) return mid;', 'eq found'],
    ['            else if (arr[mid] < key) lo = mid + 1;', 'right'],
    ['            else hi = mid - 1;', 'left'],
    ['        }'],
    ['        return -1;', 'notfound'],
    ['    }'],
    ['}'],
  ],
  'C++': [
    ['int binarySearch(const vector<int>& arr, int key) {', 'start'],
    ['    int lo = 0, hi = (int)arr.size() - 1;', 'init'],
    ['    while (lo <= hi) {', 'while'],
    ['        int mid = lo + (hi - lo) / 2;', 'mid'],
    ['        if (arr[mid] == key) return mid;', 'eq found'],
    ['        else if (arr[mid] < key) lo = mid + 1;', 'right'],
    ['        else hi = mid - 1;', 'left'],
    ['    }'],
    ['    return -1;', 'notfound'],
    ['}'],
  ],
  Python: [
    ['def binary_search(arr, key):', 'start'],
    ['    lo, hi = 0, len(arr) - 1', 'init'],
    ['    while lo <= hi:', 'while'],
    ['        mid = lo + (hi - lo) // 2', 'mid'],
    ['        if arr[mid] == key:', 'eq'],
    ['            return mid', 'found'],
    ['        elif arr[mid] < key:', 'right'],
    ['            lo = mid + 1', 'right'],
    ['        else:', 'left'],
    ['            hi = mid - 1', 'left'],
    ['    return -1', 'notfound'],
  ],
  C: [
    ['int binarySearch(int arr[], int n, int key) {', 'start'],
    ['    int lo = 0, hi = n - 1;', 'init'],
    ['    while (lo <= hi) {', 'while'],
    ['        int mid = lo + (hi - lo) / 2;', 'mid'],
    ['        if (arr[mid] == key) return mid;', 'eq found'],
    ['        else if (arr[mid] < key) lo = mid + 1;', 'right'],
    ['        else hi = mid - 1;', 'left'],
    ['    }'],
    ['    return -1;', 'notfound'],
    ['}'],
  ],
}

const pseudo = [
  ['BinarySearch(A[0 … n−1] sorted, key)', 'start'],
  ['  lo ← 0, hi ← n − 1', 'init'],
  ['  while lo ≤ hi', 'while'],
  ['    mid ← lo + (hi − lo) / 2', 'mid'],
  ['    if A[mid] = key: return mid', 'eq found'],
  ['    if A[mid] < key: lo ← mid + 1   // go right', 'right'],
  ['    else:            hi ← mid − 1   // go left', 'left'],
  ['  return −1                         // not found', 'notfound'],
]

function generate(input, key) {
  const vals = [...input].sort((a, b) => a - b)
  const wasSorted = input.every((v, k) => v === vals[k])
  const N = vals.length
  const out = []
  let comps = 0
  const snap = ({ lo = null, hi = null, mid = null, keys, msg, st = null, result = null, done = false }) => {
    const marks = {}
    const add = (p, l) => { if (p !== null && p >= 0 && p < N) (marks[p] ||= []).push(l) }
    add(lo, 'lo'); add(mid, 'mid'); add(hi, 'hi')
    out.push({
      cells: vals.map((val, p) => {
        let s = (lo !== null && (p < lo || p > hi)) ? 'checked' : null
        if (st && st[p]) s = st[p]
        return { id: p, val, pos: p, st: s, lift: s === 'found' }
      }),
      vars: [['key', key, true], ['lo', lo, true], ['hi', hi, true], ['mid', mid, true],
             ['arr[mid]', mid !== null ? vals[mid] : null], ['Comparisons', comps], ['result', result]],
      keys, marks, msg, done,
    })
  }

  snap({ keys: ['start'], msg: wasSorted
    ? `Search for <b>key = ${key}</b>. The array is sorted, so binary search can be used.`
    : `Binary search needs <b>sorted</b> data, so the input was sorted first. Search for <b>key = ${key}</b>.` })
  let lo = 0, hi = N - 1
  snap({ lo, hi, keys: ['init'], msg: `Search range is the whole array: <b>lo = 0, hi = ${hi}</b>.` })
  while (true) {
    if (lo > hi) {
      snap({ lo, hi, keys: ['while'], st: Object.fromEntries(vals.map((_, p) => [p, 'checked'])),
        msg: `lo = ${lo} &gt; hi = ${hi}: the range is empty.` })
      snap({ keys: ['notfound'], result: -1, done: true, st: Object.fromEntries(vals.map((_, p) => [p, 'checked'])),
        msg: `<b>${key} is not in the array.</b> Return −1 after ${comps} comparisons (log₂${N} ≈ ${Math.log2(N).toFixed(1)}).` })
      return out
    }
    snap({ lo, hi, keys: ['while'], msg: `lo = ${lo} ≤ hi = ${hi}: <b>${hi - lo + 1}</b> element${hi - lo ? 's' : ''} still possible. Keep going.` })
    const mid = lo + Math.floor((hi - lo) / 2)
    snap({ lo, hi, mid, keys: ['mid'], st: { [mid]: 'min' }, msg: `mid = ${lo} + (${hi} − ${lo}) / 2 = <b>${mid}</b>` })
    comps++
    const v = vals[mid]
    if (v === key) {
      snap({ lo, hi, mid, keys: ['eq'], st: { [mid]: 'compare' }, msg: `arr[${mid}] = <b>${v}</b> == ${key}? <b>Yes!</b>` })
      snap({ lo, hi, mid, keys: ['found'], result: mid, done: true, st: { [mid]: 'found' },
        msg: `<b>Found ${key} at index ${mid}</b> after ${comps} comparison${comps > 1 ? 's' : ''}. Linear search would need ${mid + 1}.` })
      return out
    }
    if (v < key) {
      snap({ lo, hi, mid, keys: ['eq', 'right'], st: { [mid]: 'compare' },
        msg: `arr[${mid}] = <b>${v}</b> &lt; ${key} → key must be on the <b>right</b>. Discard [${lo} … ${mid}].` })
      lo = mid + 1
      snap({ lo, hi, keys: ['right'], msg: `<b>lo = ${lo}</b>. Half the range is gone.` })
    } else {
      snap({ lo, hi, mid, keys: ['eq', 'left'], st: { [mid]: 'compare' },
        msg: `arr[${mid}] = <b>${v}</b> &gt; ${key} → key must be on the <b>left</b>. Discard [${mid} … ${hi}].` })
      hi = mid - 1
      snap({ lo, hi, keys: ['left'], msg: `<b>hi = ${hi}</b>. Half the range is gone.` })
    }
  }
}

const algo = {
  code, pseudo, generate,
  keyInput: { label: 'Key', default: 42 },
  legend: [['In range', 'none'], ['mid', 'min'], ['Comparing', 'compare'], ['Discarded', 'checked'], ['Found', 'found']],
  complexity: [
    ['Best', 'Key is at the first mid', 'O(1)'],
    ['Average', 'Range halves every step', 'O(log n)'],
    ['Worst', 'Key at the end of the halving, or absent', 'O(log n)'],
    ['Space', 'Iterative: lo, hi, mid only · Recursive: log n stack frames', 'O(1) / O(log n)'],
  ],
  notes: (n, last) => [
    `Worst case for n = ${n}: <b>⌊log₂${n}⌋ + 1 = ${Math.floor(Math.log2(Math.max(n, 1))) + 1}</b> comparisons. This run used <b>${last.vars.find(v => v[0] === 'Comparisons')?.[1] ?? 0}</b>. For 10 lakh elements it is only 20.`,
    'Only works on <b>sorted</b> data. <span class="mono">mid = lo + (hi − lo) / 2</span> avoids integer overflow that <span class="mono">(lo + hi) / 2</span> can cause.',
  ],
}

/* ─────────────────────── visualiser engine ─────────────────────── */

const inputText = ref(props.initial.join(' '))
const keyText = ref(String(props.searchKey))
const error = ref('')
const steps = ref([])
const idx = ref(0)
const playing = ref(false)
const speed = ref(800)
const tab = ref('Code')
const lang = ref(Object.keys(algo.code)[0])
let timer = null

const blank = { cells: [], vars: [], keys: [], marks: {}, msg: '', done: false }
const step = computed(() => steps.value[idx.value] || blank)
const last = computed(() => steps.value[steps.value.length - 1] || blank)
const n = computed(() => step.value.cells.length)
const gap = 8
const cellW = computed(() => Math.max(36, Math.min(58, Math.floor((470 - gap * (n.value - 1)) / Math.max(n.value, 1)))))
const stageW = computed(() => n.value * cellW.value + (n.value - 1) * gap)
const shownCode = computed(() =>
  (tab.value === 'Pseudocode' ? algo.pseudo : algo.code[lang.value])
    .map(([text, key]) => ({ text, keys: key ? key.split(' ') : null })),
)

function onKey(e) {            // typing must not trigger Slidev's slide shortcuts
  e.stopPropagation()
  if (e.key === 'Enter') build()
}

function build() {
  stop()
  const vals = inputText.value.split(/[\s,]+/).filter(Boolean).map(Number)
  if (!vals.length || vals.some(v => !Number.isInteger(v))) { error.value = 'Enter whole numbers separated by spaces'; return }
  if (vals.length < 2 || vals.length > 10) { error.value = 'Use 2 to 10 numbers'; return }
  let key = null
  if (algo.keyInput) {
    key = Number(String(keyText.value).trim())
    if (String(keyText.value).trim() === '' || !Number.isInteger(key)) { error.value = 'Enter a whole number to search for'; return }
  }
  error.value = ''
  steps.value = algo.generate(vals, key)
  idx.value = 0
}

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

build()
</script>

<style scoped>
.av {
  --red: #F05136; --red-dark: #C93E27; --red-soft: #FDEDE9; --ink: #141414; --char: #3A3A3A;
  --mute: #7A7A7A; --grey: #F5F5F5; --line: #E4E4E4; --green: #1E7A4B; --green-soft: #E9F4EE;
  font-family: 'Nunito Sans', sans-serif; color: var(--char);
  display: flex; flex-direction: column; gap: 8px; height: 412px; box-sizing: border-box;
}
.av *, .av *::before, .av *::after { box-sizing: border-box; }
.mono, .av-input, .av-chip, .av-code, .av-idx { font-family: 'Fira Code', Consolas, monospace; }

.av-toolbar { display: flex; align-items: center; gap: 6px; background: var(--grey); border-radius: 10px; padding: 6px 10px; }
.av-lbl { font-size: 12px; font-weight: 700; color: var(--mute); }
.av-input { width: 210px; font-size: 13px; padding: 5px 8px; border: 1px solid var(--line); border-radius: 6px; background: #fff; color: var(--ink); }
.av-input-key { width: 52px; text-align: center; }
.av-btn { font-family: inherit; font-size: 12px; font-weight: 700; padding: 5px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--ink); cursor: pointer; }
.av-btn:disabled { opacity: .4; cursor: default; }
.av-btn-red { background: var(--red); border-color: var(--red); color: #fff; }
.av-btn-play { border-color: var(--ink); background: var(--ink); color: #fff; min-width: 76px; }
.av-select { font-family: inherit; font-size: 12px; padding: 4px 6px; border: 1px solid var(--line); border-radius: 6px; background: #fff; color: var(--ink); }
.av-error { font-size: 11px; color: var(--red-dark); font-weight: 700; }
.av-spacer { flex: 1; }

.av-main { flex: 1; display: grid; grid-template-columns: 1.15fr 1fr; gap: 10px; min-height: 0; }
.av-left { display: flex; flex-direction: column; gap: 8px; min-height: 0; }
.av-chips { display: flex; flex-wrap: wrap; gap: 5px; }
.av-chip { font-size: 11px; background: var(--grey); border-radius: 6px; padding: 3px 8px; }
.av-chip b { color: var(--ink); }
.av-chip b.hot { color: var(--red-dark); }

.av-stage { position: relative; height: 128px; margin: 28px auto 0; }
.av-cell {
  position: absolute; top: 0; display: flex; align-items: center; justify-content: center;
  border-radius: 10px; border: 2px solid var(--char); background: #fff; color: var(--ink);
  font-weight: 800; font-family: 'Fira Code', Consolas, monospace;
  transition: left .45s ease, transform .3s ease, background .25s, border-color .25s, color .25s, opacity .25s;
}
.av-cell.lift { transform: translateY(-22px); box-shadow: 0 8px 16px rgba(0,0,0,.15); z-index: 2; }
.st-compare { background: var(--ink) !important; border-color: var(--ink) !important; color: #fff !important; }
.av-cell.st-compare:not(.lift) { transform: translateY(-6px); }
.st-swap, .st-key { background: var(--red) !important; border-color: var(--red) !important; color: #fff !important; }
.st-shift { background: var(--red-soft) !important; border-color: var(--red) !important; color: var(--red-dark) !important; }
.st-min { background: var(--red-soft) !important; border-color: var(--red-dark) !important; border-style: dashed !important; color: var(--red-dark) !important; }
.st-sorted { background: var(--green-soft) !important; border-color: var(--green) !important; color: var(--green) !important; }
.st-found { background: var(--green) !important; border-color: var(--green) !important; color: #fff !important; }
.st-checked { background: var(--grey) !important; border-color: var(--line) !important; color: var(--mute) !important; }

.av-idx { position: absolute; left: 0; right: 0; height: 40px; font-size: 11px; color: var(--mute); }
.av-idx span { position: absolute; text-align: center; font-weight: 700; }
.av-idx em { display: block; font-style: normal; color: var(--red-dark); font-size: 10px; line-height: 1.2; }

.av-legend { display: flex; flex-wrap: wrap; gap: 12px; font-size: 11px; background: var(--grey); border-radius: 8px; padding: 6px 10px; }
.av-legend span { display: flex; align-items: center; gap: 5px; }
.lg { width: 12px; height: 12px; border-radius: 3px; display: inline-block; border: 2px solid var(--char); background: #fff; }

.av-msg { font-size: 12px; line-height: 1.45; background: var(--red-soft); color: var(--ink); border-radius: 8px; padding: 8px 10px; min-height: 52px; }
.av-msg.done { background: var(--green-soft); }
.av-stepno { display: block; font-size: 10px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: var(--red); margin-bottom: 2px; }
.av-msg.done .av-stepno { color: var(--green); }

.av-right { display: flex; flex-direction: column; border: 1px solid var(--line); border-radius: 10px; overflow: hidden; min-height: 0; }
.av-tabs { display: flex; gap: 4px; align-items: center; padding: 6px 8px; border-bottom: 1px solid var(--line); background: #fff; }
.av-tab { font-family: inherit; font-size: 12px; font-weight: 700; padding: 4px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--char); cursor: pointer; }
.av-tab.on { background: var(--red); border-color: var(--red); color: #fff; }
.av-code { flex: 1; overflow: auto; padding: 6px 0; font-size: 11px; line-height: 1.55; background: #fff; }
.av-line { white-space: pre; padding: 0 10px; color: var(--char); }
.av-line.hl { background: var(--red-soft); color: var(--red-dark); font-weight: 700; }

.av-cx { padding: 10px; font-size: 11.5px; overflow: auto; }
.av-cx table { width: 100%; border-collapse: collapse; font-size: inherit; }
.av-cx th { background: var(--red); color: #fff; text-align: left; padding: 5px 8px; }
.av-cx td { padding: 5px 8px; border-bottom: 1px solid var(--line); }
.av-note { margin-top: 8px; background: var(--grey); border-radius: 8px; padding: 7px 10px; line-height: 1.5; }
</style>