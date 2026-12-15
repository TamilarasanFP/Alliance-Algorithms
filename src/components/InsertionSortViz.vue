<!--
  InsertionSortViz.vue — standalone step-by-step Insertion Sort visualiser for Slidev.
  Put this file in your project's components/ folder, then use <InsertionSortViz /> in a slide.
  Optional prop: :initial="[45, 12, 89, 34, 23, 70, 10, 58]"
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
  initial: { type: Array, default: () => [45, 12, 89, 34, 23, 70, 10, 58] },
})

/* ───────── Insertion sort: code, pseudocode and step generator ───────── */
const code = {
  Java: [
    ['class InsertionSort {'],
    ['    void insertionSort(int[] arr) {'],
    ['        int n = arr.length;', 'n'],
    ['        for (int i = 1; i < n; i++) {', 'outer'],
    ['            int key = arr[i];', 'key'],
    ['            int j = i - 1;', 'jinit'],
    ['            while (j >= 0 && arr[j] > key) {', 'while'],
    ['                arr[j + 1] = arr[j];', 'shift'],
    ['                j--;', 'shift'],
    ['            }'],
    ['            arr[j + 1] = key;', 'place'],
    ['        }'],
    ['    }', 'end'],
    ['}'],
  ],
  'C++': [
    ['void insertionSort(vector<int>& arr) {'],
    ['    int n = arr.size();', 'n'],
    ['    for (int i = 1; i < n; i++) {', 'outer'],
    ['        int key = arr[i];', 'key'],
    ['        int j = i - 1;', 'jinit'],
    ['        while (j >= 0 && arr[j] > key) {', 'while'],
    ['            arr[j + 1] = arr[j];', 'shift'],
    ['            j--;', 'shift'],
    ['        }'],
    ['        arr[j + 1] = key;', 'place'],
    ['    }'],
    ['}', 'end'],
  ],
  Python: [
    ['def insertion_sort(arr):'],
    ['    n = len(arr)', 'n'],
    ['    for i in range(1, n):', 'outer'],
    ['        key = arr[i]', 'key'],
    ['        j = i - 1', 'jinit'],
    ['        while j >= 0 and arr[j] > key:', 'while'],
    ['            arr[j + 1] = arr[j]', 'shift'],
    ['            j -= 1', 'shift'],
    ['        arr[j + 1] = key', 'place'],
    ['    return arr', 'end'],
  ],
  C: [
    ['void insertionSort(int arr[], int n) {', 'n'],
    ['    for (int i = 1; i < n; i++) {', 'outer'],
    ['        int key = arr[i];', 'key'],
    ['        int j = i - 1;', 'jinit'],
    ['        while (j >= 0 && arr[j] > key) {', 'while'],
    ['            arr[j + 1] = arr[j];', 'shift'],
    ['            j--;', 'shift'],
    ['        }'],
    ['        arr[j + 1] = key;', 'place'],
    ['    }'],
    ['}', 'end'],
  ],
}

const pseudo = [
  ['InsertionSort(A[0 … n−1])', 'n'],
  ['  for i ← 1 to n−1', 'outer'],
  ['    key ← A[i]', 'key'],
  ['    j ← i − 1', 'jinit'],
  ['    while j ≥ 0 and A[j] > key', 'while'],
  ['      A[j+1] ← A[j]   // shift right', 'shift'],
  ['      j ← j − 1', 'shift'],
  ['    A[j+1] ← key       // drop key in the gap', 'place'],
  ['  return A', 'end'],
]

function generate(vals) {
  // items keep an id so the same box slides when it moves
  const items = vals.map((val, id) => ({ id, val }))
  const pos = items.map((_, k) => k)          // pos[id] = current position
  const N = vals.length
  const out = []
  let comps = 0, shifts = 0
  const show = () => '[' + items.slice().sort((a, b) => pos[a.id] - pos[b.id]).map(x => x.val).join(', ') + ']'

  // st(id) decides colour; lifted = id of the key box floating above the row
  const snap = ({ i = null, j = null, key = null, keys, msg, st = () => null, lifted = null, sortedUpTo = -1, marks = {}, done = false }) => out.push({
    cells: items.map(x => ({
      id: x.id, val: x.val, pos: pos[x.id], lift: x.id === lifted,
      st: st(x.id) || (x.id === lifted ? 'key' : (pos[x.id] <= sortedUpTo ? 'sorted' : null)),
    })),
    vars: [['i', i, true], ['j', j, true], ['key', key, true], ['Comparisons', comps], ['Shifts', shifts]],
    keys, marks, msg, done,
  })
  const at = (p) => items.find(x => pos[x.id] === p)

  snap({ keys: ['n'], sortedUpTo: 0, msg: `n = ${N}. arr[0] alone counts as a sorted part. Start: <b>${show()}</b>` })
  for (let i = 1; i < N; i++) {
    snap({ i, keys: ['outer'], sortedUpTo: i - 1, marks: { [i]: ['i'] }, msg: `<b>Pass ${i}</b>: insert arr[${i}] into the sorted part [0 … ${i - 1}].` })
    const k = at(i)
    snap({ i, key: k.val, keys: ['key'], lifted: k.id, sortedUpTo: i - 1, marks: { [i]: ['i'] }, msg: `Lift out <b>key = ${k.val}</b>. Its old place is now a gap.` })
    let j = i - 1
    snap({ i, j, key: k.val, keys: ['jinit'], lifted: k.id, sortedUpTo: i - 1, marks: { [j]: ['j'] }, msg: `Start comparing from <b>j = ${j}</b>, the end of the sorted part.` })
    while (true) {
      if (j < 0) {
        snap({ i, j, key: k.val, keys: ['while'], lifted: k.id, sortedUpTo: i - 1, msg: `j = −1: reached the start. <b>Stop.</b>` })
        break
      }
      comps++
      const y = at(j)
      const bigger = y.val > k.val
      snap({ i, j, key: k.val, keys: ['while'], lifted: k.id, sortedUpTo: i - 1, marks: { [j]: ['j'] },
        st: id => (id === y.id ? 'compare' : null),
        msg: `arr[${j}] = <b>${y.val}</b> &gt; key ${k.val}? <b>${bigger ? 'Yes → shift it right' : 'No → stop, the gap is the spot'}</b>` })
      if (!bigger) break
      pos[y.id] = j + 1
      pos[k.id] = j
      shifts++
      snap({ i, j: j - 1, key: k.val, keys: ['shift'], lifted: k.id, sortedUpTo: i - 1, marks: { [j - 1]: ['j'] },
        st: id => (id === y.id ? 'shift' : null),
        msg: `Shift <b>${y.val}</b> from [${j}] to [${j + 1}], then j-- → <b>j = ${j - 1}</b>.` })
      j--
    }
    pos[k.id] = j + 1
    snap({ i, j, key: k.val, keys: ['place'], sortedUpTo: i, marks: { [j + 1]: ['j+1'] }, msg: `Drop <b>key = ${k.val}</b> into the gap at [${j + 1}] → <b>${show()}</b>` })
  }
  snap({ keys: ['end'], sortedUpTo: N - 1, done: true, msg: `Sorted: <b>${show()}</b> — ${comps} comparisons, ${shifts} shifts.` })
  return out
}

const algo = {
  code, pseudo, generate,
  legend: [['Unsorted', 'none'], ['Sorted part', 'sorted'], ['Key (lifted)', 'key'], ['Comparing', 'compare'], ['Shifted right', 'shift']],
  complexity: [
    ['Best', 'Already sorted — 1 comparison per element, no shifts', 'O(n)'],
    ['Average', 'Random order', 'O(n²)'],
    ['Worst', 'Reverse sorted — every element shifts all the way', 'O(n²)'],
    ['Space', 'Only key, i, j', 'O(1)'],
  ],
  notes: (n, last) => [
    `Worst case comparisons: 1 + 2 + … + (n−1) = <b>n(n−1)/2</b>. For n = ${n}: at most <b>${n * (n - 1) / 2}</b>; this run used <b>${last.vars.find(v => v[0] === 'Comparisons')?.[1] ?? 0}</b>.`,
    'Stable, in-place, and fast on nearly-sorted data. Many library sorts switch to insertion sort for small pieces.',
  ],
}
/* ─────────────────────── visualiser engine ─────────────────────── */

const inputText = ref(props.initial.join(' '))
const keyText = ref('')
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