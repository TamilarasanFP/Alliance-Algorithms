<!--
  QuickSortViz.vue — standalone step-by-step Quick Sort visualiser for Slidev (Lomuto partition, last element as pivot).
  Put this file in your project's components/ folder, then use <QuickSortViz /> in a slide.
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

        <div v-if="tab !== 'Complexity'" class="av-code" ref="codeBox">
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
import { ref, computed, watch, nextTick, onBeforeUnmount } from 'vue'

const props = defineProps({
  initial: { type: Array, default: () => [45, 12, 89, 34, 23, 70, 10, 58] },
})

/* ───────── Quick sort (Lomuto partition): code, pseudocode, step generator ───────── */
const code = {
  Java: [
    ['class QuickSort {'],
    ['    void quickSort(int[] arr, int lo, int hi) {', 'call'],
    ['        if (lo < hi) {', 'base'],
    ['            int p = partition(arr, lo, hi);', 'part'],
    ['            quickSort(arr, lo, p - 1);', 'recl'],
    ['            quickSort(arr, p + 1, hi);', 'recr'],
    ['        }'],
    ['    }'],
    ['    int partition(int[] arr, int lo, int hi) {'],
    ['        int pivot = arr[hi];', 'pivot'],
    ['        int i = lo - 1;', 'iinit'],
    ['        for (int j = lo; j < hi; j++) {', 'loop'],
    ['            if (arr[j] <= pivot) {', 'loop'],
    ['                i++;', 'swap'],
    ['                swap(arr, i, j);', 'swap'],
    ['            }'],
    ['        }'],
    ['        swap(arr, i + 1, hi);', 'place'],
    ['        return i + 1;', 'place'],
    ['    }'],
    ['}', 'end'],
  ],
  'C++': [
    ['void quickSort(vector<int>& arr, int lo, int hi) {', 'call'],
    ['    if (lo < hi) {', 'base'],
    ['        int p = partition(arr, lo, hi);', 'part'],
    ['        quickSort(arr, lo, p - 1);', 'recl'],
    ['        quickSort(arr, p + 1, hi);', 'recr'],
    ['    }'],
    ['}', 'end'],
    ['int partition(vector<int>& arr, int lo, int hi) {'],
    ['    int pivot = arr[hi];', 'pivot'],
    ['    int i = lo - 1;', 'iinit'],
    ['    for (int j = lo; j < hi; j++) {', 'loop'],
    ['        if (arr[j] <= pivot) {', 'loop'],
    ['            i++;', 'swap'],
    ['            swap(arr[i], arr[j]);', 'swap'],
    ['        }'],
    ['    }'],
    ['    swap(arr[i + 1], arr[hi]);', 'place'],
    ['    return i + 1;', 'place'],
    ['}'],
  ],
  Python: [
    ['def quick_sort(arr, lo, hi):', 'call'],
    ['    if lo < hi:', 'base'],
    ['        p = partition(arr, lo, hi)', 'part'],
    ['        quick_sort(arr, lo, p - 1)', 'recl'],
    ['        quick_sort(arr, p + 1, hi)', 'recr'],
    [''],
    ['def partition(arr, lo, hi):'],
    ['    pivot = arr[hi]', 'pivot'],
    ['    i = lo - 1', 'iinit'],
    ['    for j in range(lo, hi):', 'loop'],
    ['        if arr[j] <= pivot:', 'loop'],
    ['            i += 1', 'swap'],
    ['            arr[i], arr[j] = arr[j], arr[i]', 'swap'],
    ['    arr[i + 1], arr[hi] = arr[hi], arr[i + 1]', 'place'],
    ['    return i + 1', 'place'],
  ],
  C: [
    ['void swap(int *a, int *b) { int t = *a; *a = *b; *b = t; }'],
    [''],
    ['int partition(int arr[], int lo, int hi) {'],
    ['    int pivot = arr[hi];', 'pivot'],
    ['    int i = lo - 1;', 'iinit'],
    ['    for (int j = lo; j < hi; j++) {', 'loop'],
    ['        if (arr[j] <= pivot) {', 'loop'],
    ['            i++;', 'swap'],
    ['            swap(&arr[i], &arr[j]);', 'swap'],
    ['        }'],
    ['    }'],
    ['    swap(&arr[i + 1], &arr[hi]);', 'place'],
    ['    return i + 1;', 'place'],
    ['}'],
    ['void quickSort(int arr[], int lo, int hi) {', 'call'],
    ['    if (lo < hi) {', 'base'],
    ['        int p = partition(arr, lo, hi);', 'part'],
    ['        quickSort(arr, lo, p - 1);', 'recl'],
    ['        quickSort(arr, p + 1, hi);', 'recr'],
    ['    }'],
    ['}', 'end'],
  ],
}

const pseudo = [
  ['QuickSort(A, lo, hi)', 'call'],
  ['  if lo < hi', 'base'],
  ['    p ← Partition(A, lo, hi)', 'part'],
  ['    QuickSort(A, lo, p − 1)', 'recl'],
  ['    QuickSort(A, p + 1, hi)', 'recr'],
  [''],
  ['Partition(A, lo, hi)      // Lomuto', ''],
  ['  pivot ← A[hi]', 'pivot'],
  ['  i ← lo − 1', 'iinit'],
  ['  for j ← lo to hi − 1', 'loop'],
  ['    if A[j] ≤ pivot', 'loop'],
  ['      i ← i + 1; swap A[i], A[j]', 'swap'],
  ['  swap A[i+1], A[hi]   // pivot to final place', 'place'],
  ['  return i + 1', 'place'],
]

function generate(vals) {
  const arr = vals.map((val, id) => ({ id, val }))
  const N = arr.length
  const out = []
  const final = new Set()
  let comps = 0, swaps = 0
  const show = () => '[' + arr.map(x => x.val).join(', ') + ']'

  // ctx: { lo, hi, piv, i, j, depth } ; st: per-position overrides
  const snap = (ctx, keys, msg, st = {}, done = false) => {
    const { lo = null, hi = null, piv = null, i = null, j = null, depth = 0 } = ctx
    const marks = {}
    const add = (p, l) => { if (p !== null && p >= 0 && p < N) (marks[p] ||= []).push(l) }
    if (!done) { add(lo, 'lo'); add(hi, 'hi'); add(i, 'i'); add(j, 'j') }
    out.push({
      cells: arr.map((x, p) => {
        let s = null
        if (final.has(p)) s = 'sorted'
        else if (st[p]) s = st[p]
        else if (piv !== null && p === hi) s = 'key'
        else if (i !== null && lo !== null && p >= lo && p <= i) s = 'shift'
        else if (lo !== null && (p < lo || p > hi)) s = 'checked'
        if (st[p] === 'swap') s = 'swap'
        return { id: x.id, val: x.val, pos: p, st: s, lift: s === 'swap' }
      }),
      vars: [['range', lo !== null ? `[${lo}…${hi}]` : null, true], ['pivot', piv, true], ['i', i, true], ['j', j, true],
             ['Comparisons', comps], ['Swaps', swaps], ['depth', depth]],
      keys, marks, msg, done,
    })
  }
  const swap = (a, b) => { [arr[a], arr[b]] = [arr[b], arr[a]] }

  function qs(lo, hi, depth) {
    snap({ lo, hi, depth }, ['call'], `Call <b>quickSort(${lo}, ${hi})</b> — depth ${depth}.`)
    if (lo >= hi) {
      if (lo === hi) final.add(lo)
      snap({ lo, hi, depth }, ['base'], lo === hi
        ? `One element (${arr[lo].val}) — already in place. <b>Return.</b>`
        : `Empty range — nothing to do. <b>Return.</b>`)
      return
    }
    snap({ lo, hi, depth }, ['part'], `lo &lt; hi → <b>partition [${lo} … ${hi}]</b>.`)
    const piv = arr[hi].val
    snap({ lo, hi, piv, depth }, ['pivot'], `Pick the last element as <b>pivot = ${piv}</b>.`)
    let i = lo - 1
    snap({ lo, hi, piv, i, depth }, ['iinit'], `<b>i = ${i}</b> marks the end of the "≤ pivot" zone (empty for now).`)
    for (let j = lo; j < hi; j++) {
      comps++
      const small = arr[j].val <= piv
      snap({ lo, hi, piv, i, j, depth }, ['loop'], `arr[${j}] = <b>${arr[j].val}</b> ≤ ${piv}? <b>${small ? 'Yes → grow the zone' : 'No → leave it'}</b>`, { [j]: 'compare' })
      if (small) {
        i++
        if (i !== j) {
          snap({ lo, hi, piv, i, j, depth }, ['swap'], `i = ${i}. Swap arr[${i}] = ${arr[i].val} and arr[${j}] = ${arr[j].val}.`, { [i]: 'swap', [j]: 'swap' })
          swap(i, j); swaps++
          snap({ lo, hi, piv, i, j, depth }, ['swap'], `→ <b>${show()}</b>`)
        } else {
          snap({ lo, hi, piv, i, j, depth }, ['swap'], `i = ${i} = j, so ${arr[i].val} is already in the zone (no move needed).`)
        }
      }
    }
    const p = i + 1
    if (p !== hi) {
      snap({ lo, hi, piv, i, depth }, ['place'], `Put the pivot after the zone: swap arr[${p}] = ${arr[p].val} and pivot arr[${hi}] = ${piv}.`, { [p]: 'swap', [hi]: 'swap' })
      swap(p, hi); swaps++
    }
    final.add(p)
    snap({ lo, hi, depth }, ['place'], `<b>Pivot ${piv} is at its final index ${p}.</b> Smaller on the left, bigger on the right.`)
    snap({ lo, hi: p - 1, depth }, ['recl'], `Now sort the <b>left part [${lo} … ${p - 1}]</b>.`)
    qs(lo, p - 1, depth + 1)
    snap({ lo: p + 1, hi, depth }, ['recr'], `Now sort the <b>right part [${p + 1} … ${hi}]</b>.`)
    qs(p + 1, hi, depth + 1)
  }

  snap({}, ['call'], `n = ${N}. Start: <b>${show()}</b>`)
  qs(0, N - 1, 0)
  for (let k = 0; k < N; k++) final.add(k)
  snap({}, ['end'], `Sorted: <b>${show()}</b> — ${comps} comparisons, ${swaps} swaps.`, {}, true)
  return out
}

const algo = {
  code, pseudo, generate,
  legend: [['Pivot', 'key'], ['≤ pivot zone', 'shift'], ['Comparing (j)', 'compare'], ['Swapping', 'swap'], ['Final place', 'sorted'], ['Outside range', 'checked']],
  complexity: [
    ['Best', 'Pivot splits the range in half every time', 'O(n log n)'],
    ['Average', 'Random order', 'O(n log n)'],
    ['Worst', 'Already sorted with last-element pivot — splits n−1 : 0', 'O(n²)'],
    ['Space', 'Recursion stack: log n on average, n in the worst case', 'O(log n)'],
  ],
  notes: (n, last) => [
    `This run: <b>${last.vars.find(v => v[0] === 'Comparisons')?.[1] ?? 0}</b> comparisons. Worst case for n = ${n} would be n(n−1)/2 = <b>${n * (n - 1) / 2}</b> — try typing a sorted list.`,
    'Fixes for the worst case: pick a <b>random</b> pivot or the <b>median of three</b>. In-place, but <b>not stable</b>.',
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

// keep the highlighted line in view (the code is longer than the panel)
const codeBox = ref(null)
watch([idx, tab, lang, steps], async () => {
  await nextTick()
  const box = codeBox.value
  const line = box && box.querySelector('.av-line.hl')
  if (!line) return
  const top = line.offsetTop - box.offsetTop
  if (top < box.scrollTop + 10 || top > box.scrollTop + box.clientHeight - 30)
    box.scrollTo({ top: Math.max(0, top - box.clientHeight / 3), behavior: 'smooth' })
})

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

.av-stage { position: relative; height: 138px; margin: 26px auto 0; }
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
.av-idx em { display: inline-block; font-style: normal; color: var(--red-dark); font-size: 10px; line-height: 1.2; margin: 0 1px; }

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
.av-code { flex: 1; overflow: auto; padding: 6px 0; font-size: 11px; line-height: 1.45; background: #fff; position: relative; }
.av-line { white-space: pre; padding: 0 10px; color: var(--char); }
.av-line.hl { background: var(--red-soft); color: var(--red-dark); font-weight: 700; }

.av-cx { padding: 10px; font-size: 11.5px; overflow: auto; }
.av-cx table { width: 100%; border-collapse: collapse; font-size: inherit; }
.av-cx th { background: var(--red); color: #fff; text-align: left; padding: 5px 8px; }
.av-cx td { padding: 5px 8px; border-bottom: 1px solid var(--line); }
.av-note { margin-top: 8px; background: var(--grey); border-radius: 8px; padding: 7px 10px; line-height: 1.5; }
</style>