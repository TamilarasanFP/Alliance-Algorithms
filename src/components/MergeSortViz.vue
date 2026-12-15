<!--
  MergeSortViz.vue — standalone step-by-step Merge Sort visualiser for Slidev.
  Items drop into a temp row while merging, then move back up as one sorted run.
  Put this file in your project's components/ folder, then use <MergeSortViz /> in a slide.
  Optional prop: :initial="[38, 27, 43, 3, 9, 82, 10, 55]"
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

        <div class="av-stage" :style="{ width: stageW + 'px', height: rowTop + cellW + 4 + 'px' }">
          <div v-if="step.slots && step.slots.length" class="av-temp-lbl" :style="{ top: rowTop - 14 + 'px', left: step.slots[0] * (cellW + gap) + 'px' }">temp</div>
          <div v-for="p in (step.slots || [])" :key="'s' + p" class="av-slot"
            :style="{ left: p * (cellW + gap) + 'px', top: rowTop + 'px', width: cellW + 'px', height: cellW + 'px' }"></div>
          <div
            v-for="c in step.cells" :key="c.id"
            class="av-cell" :class="['st-' + (c.st || 'none'), { lift: c.lift }]"
            :style="{ left: c.pos * (cellW + gap) + 'px', top: (c.row ? rowTop : 0) + 'px', width: cellW + 'px', height: cellW + 'px', fontSize: cellW * 0.36 + 'px' }"
          >{{ c.val }}</div>
          <div class="av-idx" :style="{ top: cellW + 8 + 'px' }">
            <span v-for="k in n" :key="'i' + k" :style="{ left: (k - 1) * (cellW + gap) + 'px', width: cellW + 'px' }">
              <div>[{{ k - 1 }}]</div>
              <div class="av-mk">{{ (step.marks[k - 1] || []).join(' · ') }}</div>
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
  initial: { type: Array, default: () => [38, 27, 43, 3, 9, 82, 10, 55] },
})

/* ───────── Merge sort: code, pseudocode and step generator ───────── */
const code = {
  Java: [
    ['class MergeSort {'],
    ['    void mergeSort(int[] arr, int lo, int hi) {', 'call'],
    ['        if (lo >= hi) return;', 'base'],
    ['        int mid = lo + (hi - lo) / 2;', 'mid'],
    ['        mergeSort(arr, lo, mid);', 'recl'],
    ['        mergeSort(arr, mid + 1, hi);', 'recr'],
    ['        merge(arr, lo, mid, hi);', 'merge'],
    ['    }'],
    ['    void merge(int[] arr, int lo, int mid, int hi) {'],
    ['        int[] temp = new int[hi - lo + 1];', 'tmp'],
    ['        int i = lo, j = mid + 1, k = 0;', 'tmp'],
    ['        while (i <= mid && j <= hi) {', 'cmp'],
    ['            if (arr[i] <= arr[j]) temp[k++] = arr[i++];', 'takeL'],
    ['            else temp[k++] = arr[j++];', 'takeR'],
    ['        }'],
    ['        while (i <= mid) temp[k++] = arr[i++];', 'restL'],
    ['        while (j <= hi) temp[k++] = arr[j++];', 'restR'],
    ['        for (k = 0; k < temp.length; k++)', 'back'],
    ['            arr[lo + k] = temp[k];', 'back'],
    ['    }'],
    ['}', 'end'],
  ],
  'C++': [
    ['void merge(vector<int>& arr, int lo, int mid, int hi) {'],
    ['    vector<int> temp;', 'tmp'],
    ['    int i = lo, j = mid + 1;', 'tmp'],
    ['    while (i <= mid && j <= hi) {', 'cmp'],
    ['        if (arr[i] <= arr[j]) temp.push_back(arr[i++]);', 'takeL'],
    ['        else temp.push_back(arr[j++]);', 'takeR'],
    ['    }'],
    ['    while (i <= mid) temp.push_back(arr[i++]);', 'restL'],
    ['    while (j <= hi) temp.push_back(arr[j++]);', 'restR'],
    ['    for (int k = 0; k < (int)temp.size(); k++)', 'back'],
    ['        arr[lo + k] = temp[k];', 'back'],
    ['}'],
    ['void mergeSort(vector<int>& arr, int lo, int hi) {', 'call'],
    ['    if (lo >= hi) return;', 'base'],
    ['    int mid = lo + (hi - lo) / 2;', 'mid'],
    ['    mergeSort(arr, lo, mid);', 'recl'],
    ['    mergeSort(arr, mid + 1, hi);', 'recr'],
    ['    merge(arr, lo, mid, hi);', 'merge'],
    ['}', 'end'],
  ],
  Python: [
    ['def merge_sort(arr, lo, hi):', 'call'],
    ['    if lo >= hi: return', 'base'],
    ['    mid = lo + (hi - lo) // 2', 'mid'],
    ['    merge_sort(arr, lo, mid)', 'recl'],
    ['    merge_sort(arr, mid + 1, hi)', 'recr'],
    ['    merge(arr, lo, mid, hi)', 'merge'],
    [''],
    ['def merge(arr, lo, mid, hi):'],
    ['    temp, i, j = [], lo, mid + 1', 'tmp'],
    ['    while i <= mid and j <= hi:', 'cmp'],
    ['        if arr[i] <= arr[j]:', 'takeL'],
    ['            temp.append(arr[i]); i += 1', 'takeL'],
    ['        else:', 'takeR'],
    ['            temp.append(arr[j]); j += 1', 'takeR'],
    ['    temp.extend(arr[i:mid + 1])', 'restL'],
    ['    temp.extend(arr[j:hi + 1])', 'restR'],
    ['    arr[lo:hi + 1] = temp', 'back'],
  ],
  C: [
    ['void merge(int arr[], int lo, int mid, int hi) {'],
    ['    int temp[hi - lo + 1];', 'tmp'],
    ['    int i = lo, j = mid + 1, k = 0;', 'tmp'],
    ['    while (i <= mid && j <= hi) {', 'cmp'],
    ['        if (arr[i] <= arr[j]) temp[k++] = arr[i++];', 'takeL'],
    ['        else temp[k++] = arr[j++];', 'takeR'],
    ['    }'],
    ['    while (i <= mid) temp[k++] = arr[i++];', 'restL'],
    ['    while (j <= hi) temp[k++] = arr[j++];', 'restR'],
    ['    for (k = 0; k < hi - lo + 1; k++)', 'back'],
    ['        arr[lo + k] = temp[k];', 'back'],
    ['}'],
    ['void mergeSort(int arr[], int lo, int hi) {', 'call'],
    ['    if (lo >= hi) return;', 'base'],
    ['    int mid = lo + (hi - lo) / 2;', 'mid'],
    ['    mergeSort(arr, lo, mid);', 'recl'],
    ['    mergeSort(arr, mid + 1, hi);', 'recr'],
    ['    merge(arr, lo, mid, hi);', 'merge'],
    ['}', 'end'],
  ],
}

const pseudo = [
  ['MergeSort(A, lo, hi)', 'call'],
  ['  if lo ≥ hi: return          // 1 element is sorted', 'base'],
  ['  mid ← lo + (hi − lo) / 2', 'mid'],
  ['  MergeSort(A, lo, mid)        // divide: left half', 'recl'],
  ['  MergeSort(A, mid + 1, hi)    // divide: right half', 'recr'],
  ['  Merge(A, lo, mid, hi)        // combine', 'merge'],
  [''],
  ['Merge(A, lo, mid, hi)'],
  ['  i ← lo, j ← mid + 1, temp ← [ ]', 'tmp'],
  ['  while both halves have items', 'cmp'],
  ['    move the smaller of A[i], A[j] to temp', 'takeL takeR'],
  ['  move whatever is left to temp', 'restL restR'],
  ['  copy temp back into A[lo … hi]', 'back'],
]

function generate(vals) {
  const items = vals.map((val, id) => ({ id, val }))
  const N = items.length
  const pos = items.map((_, k) => k), row = items.map(() => 0)
  const run = new Set()            // positions inside an already-merged (sorted) run
  const out = []
  let comps = 0
  const at = (p) => items.find(x => pos[x.id] === p && row[x.id] === 0)
  const show = () => '[' + items.slice().sort((a, b) => pos[a.id] - pos[b.id]).map(x => x.val).join(', ') + ']'

  const snap = (ctx, keys, msg, st = {}, done = false) => {
    const { lo = null, hi = null, mid = null, i = null, j = null, k = null, depth = 0, slots = [] } = ctx
    const marks = {}
    const add = (p, l) => { if (p !== null && p >= 0 && p < N) (marks[p] ||= []).push(l) }
    if (!done) { add(lo, 'lo'); add(mid, 'mid'); add(hi, 'hi') }
    out.push({
      cells: items.map(x => {
        const p = pos[x.id], r = row[x.id]
        let s = null
        if (done) s = 'sorted'
        else if (st[x.id]) s = st[x.id]
        else if (r === 1) s = 'shift'
        else if (lo !== null && (p < lo || p > hi)) s = 'checked'
        else if (run.has(p)) s = 'sorted'
        return { id: x.id, val: x.val, pos: p, row: r, st: s, lift: false }
      }),
      vars: [['range', lo !== null ? `[${lo}…${hi}]` : null, true], ['mid', mid, true], ['i', i, true], ['j', j, true], ['k', k, true],
             ['Comparisons', comps], ['depth', depth]],
      keys, marks, msg, done, slots,
    })
  }

  function merge(lo, mid, hi, depth) {
    const L = [], R = []
    for (let p = lo; p <= mid; p++) L.push(at(p))
    for (let p = mid + 1; p <= hi; p++) R.push(at(p))
    const slots = Array.from({ length: hi - lo + 1 }, (_, t) => lo + t)
    let i = 0, j = 0, k = 0
    snap({ lo, hi, mid, i: lo, j: mid + 1, k: 0, depth, slots }, ['tmp'],
      `Merge the sorted halves [${lo} … ${mid}] and [${mid + 1} … ${hi}] into a <b>temp</b> array.`)
    const move = (x, keys, msg) => {
      row[x.id] = 1; pos[x.id] = lo + k; k++
      snap({ lo, hi, mid, i: i < L.length ? lo + i : null, j: j < R.length ? mid + 1 + j : null, k, depth, slots }, keys, msg)
    }
    while (i < L.length && j < R.length) {
      comps++
      const a = L[i], b = R[j], takeL = a.val <= b.val
      snap({ lo, hi, mid, i: lo + i, j: mid + 1 + j, k, depth, slots }, ['cmp'],
        `Compare <b>${a.val}</b> (left) and <b>${b.val}</b> (right) → ${takeL ? a.val : b.val} is smaller${a.val === b.val ? ' (tie: take left, keeps it stable)' : ''}.`,
        { [a.id]: 'compare', [b.id]: 'compare' })
      if (takeL) { i++; move(a, ['takeL'], `Move <b>${a.val}</b> down to temp[${k}]. i++`) }
      else { j++; move(b, ['takeR'], `Move <b>${b.val}</b> down to temp[${k}]. j++`) }
    }
    while (i < L.length) { const x = L[i]; i++; move(x, ['restL'], `Right half is empty → copy leftover <b>${x.val}</b> to temp[${k - 0}].`.replace(`temp[${k - 0}]`, `temp`)) }
    while (j < R.length) { const x = R[j]; j++; move(x, ['restR'], `Left half is empty → copy leftover <b>${x.val}</b> to temp.`) }
    for (const x of [...L, ...R]) row[x.id] = 0
    for (let p = lo; p <= hi; p++) run.add(p)
    snap({ lo, hi, mid, depth }, ['back'], `Copy temp back → [${lo} … ${hi}] is now one <b>sorted run</b>: ${show()}`)
  }

  function ms(lo, hi, depth) {
    snap({ lo, hi, depth }, ['call'], `Call <b>mergeSort(${lo}, ${hi})</b> — depth ${depth}.`)
    if (lo >= hi) {
      run.add(lo)
      snap({ lo, hi, depth }, ['base'], `One element (${at(lo).val}) is already sorted. <b>Return.</b>`)
      return
    }
    const mid = lo + Math.floor((hi - lo) / 2)
    snap({ lo, hi, mid, depth }, ['mid'], `Divide: mid = ${lo} + (${hi} − ${lo}) / 2 = <b>${mid}</b>.`)
    snap({ lo, hi: mid, depth }, ['recl'], `Sort the <b>left half [${lo} … ${mid}]</b>.`)
    ms(lo, mid, depth + 1)
    snap({ lo: mid + 1, hi, depth }, ['recr'], `Sort the <b>right half [${mid + 1} … ${hi}]</b>.`)
    ms(mid + 1, hi, depth + 1)
    snap({ lo, hi, mid, depth }, ['merge'], `Both halves are sorted. <b>Combine</b> them.`)
    merge(lo, mid, hi, depth)
  }

  snap({}, ['call'], `n = ${N}. Start: <b>${show()}</b>`)
  ms(0, N - 1, 0)
  snap({}, ['end'], `Sorted: <b>${show()}</b> — ${comps} comparisons.`, {}, true)
  return out
}

const algo = {
  code, pseudo, generate,
  legend: [['Current range', 'none'], ['Sorted run', 'sorted'], ['Comparing', 'compare'], ['In temp', 'shift'], ['Outside range', 'checked']],
  complexity: [
    ['Best', 'Any input — always splits in half', 'O(n log n)'],
    ['Average', 'Any input', 'O(n log n)'],
    ['Worst', 'Any input — no bad case', 'O(n log n)'],
    ['Space', 'temp array for merging + log n stack', 'O(n)'],
  ],
  notes: (n, last) => [
    `T(n) = 2T(n/2) + n → Θ(n log n). This run used <b>${last.vars.find(v => v[0] === 'Comparisons')?.[1] ?? 0}</b> comparisons for n = ${n} (n·log₂n ≈ ${Math.round(n * Math.log2(Math.max(n, 2)))}).`,
    '<b>Stable</b> (ties take the left item first) and predictable, but needs O(n) extra memory — the price for never hitting O(n²).',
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
const cellW = computed(() => Math.max(34, Math.min(46, Math.floor((470 - gap * (n.value - 1)) / Math.max(n.value, 1)))))
const rowTop = computed(() => cellW.value + 54)   // temp row sits under the index labels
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

.av-stage { position: relative; margin: 14px auto 0; }
.av-cell {
  position: absolute; top: 0; display: flex; align-items: center; justify-content: center;
  border-radius: 10px; border: 2px solid var(--char); background: #fff; color: var(--ink);
  font-weight: 800; font-family: 'Fira Code', Consolas, monospace;
  transition: left .45s ease, top .45s ease, transform .3s ease, background .25s, border-color .25s, color .25s, opacity .25s;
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
.av-idx span { position: absolute; text-align: center; font-weight: 700; line-height: 1.25; }
.av-mk { color: var(--red-dark); font-size: 10px; min-height: 12px; white-space: nowrap; }
.av-idx em { display: inline-block; font-style: normal; color: var(--red-dark); font-size: 10px; line-height: 1.2; margin: 0 1px; }
.av-slot { position: absolute; border: 2px dashed var(--line); border-radius: 10px; }
.av-temp-lbl { position: absolute; font-size: 10px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: var(--red); }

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