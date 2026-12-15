<!--
  TopoSortViz.vue — step-by-step Topological Sort for Slidev.
  Two methods: Source removal (Kahn's algorithm, decrease-and-conquer) and DFS (reverse finishing order).
  Put this file in your project's components/ folder, then use <TopoSortViz /> in a slide.
  Edit the edges in the toolbar as  A>B, B>C  and press Apply, or pick a preset.
-->
<template>
  <div class="tp">
    <!-- toolbar -->
    <div class="tp-toolbar">
      <select class="tp-select" v-model="preset" @change="loadPreset">
        <option v-for="(p, k) in PRESETS" :key="k" :value="k">{{ p.name }}</option>
      </select>
      <input class="tp-input" v-model="edgeText" @keydown="onKey" placeholder="A>B, B>C" title="Edges as A>B, separated by commas" />
      <button class="tp-btn tp-btn-red" @click="build">Apply</button>
      <span v-if="error" class="tp-error">{{ error }}</span>
      <div class="tp-spacer"></div>
      <button class="tp-btn" @click="go(0)" :disabled="idx === 0" title="First step">«</button>
      <button class="tp-btn" @click="go(idx - 1)" :disabled="idx === 0">‹ Prev</button>
      <button class="tp-btn tp-btn-play" @click="togglePlay">{{ playing ? '❚❚ Pause' : '▶ Play' }}</button>
      <button class="tp-btn" @click="go(idx + 1)" :disabled="idx === total - 1">Next ›</button>
      <button class="tp-btn" @click="go(total - 1)" :disabled="idx === total - 1" title="Last step">»</button>
      <select class="tp-select" v-model.number="speed" title="Speed">
        <option :value="1600">0.5×</option>
        <option :value="900">1×</option>
        <option :value="450">2×</option>
      </select>
    </div>

    <div class="tp-main">
      <!-- LEFT -->
      <div class="tp-left">
        <div class="tp-methods">
          <button class="tp-mtab" :class="{ on: method === 'kahn' }" @click="setMethod('kahn')">Source removal (Kahn)</button>
          <button class="tp-mtab" :class="{ on: method === 'dfs' }" @click="setMethod('dfs')">DFS</button>
        </div>

        <svg class="tp-graph" :viewBox="`0 0 ${W} ${H}`">
          <defs>
            <marker v-for="c in ['n', 'a', 'r', 'b']" :key="c" :id="'tp-ar-' + c + uid" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
              <path d="M0,0 L10,5 L0,10 z" :fill="{ n: '#3A3A3A', a: '#F05136', r: '#D9D9D9', b: '#C93E27' }[c]" />
            </marker>
          </defs>
          <path v-for="(e, k) in G.edges" :key="'e' + k" :d="edgePath(e)" fill="none"
            :stroke="{ normal: '#3A3A3A', active: '#F05136', removed: '#E4E4E4', back: '#C93E27' }[step.edges[k] || 'normal']"
            :stroke-width="step.edges[k] === 'active' || step.edges[k] === 'back' ? 3 : 1.8"
            :stroke-dasharray="step.edges[k] === 'back' ? '5 4' : ''"
            :marker-end="`url(#tp-ar-${{ normal: 'n', active: 'a', removed: 'r', back: 'b' }[step.edges[k] || 'normal']}${uid})`" />
          <g v-for="(name, k) in G.nodes" :key="'n' + k">
            <rect :x="pos[k].x - NW / 2" :y="pos[k].y - NH / 2" :width="NW" :height="NH" rx="8"
              :fill="nodeFill(k)" :stroke="nodeStroke(k)" stroke-width="2" />
            <text :x="pos[k].x" :y="pos[k].y + 4" text-anchor="middle"
              :style="{ fontFamily: 'Nunito Sans, sans-serif', fontSize: name.length > 5 ? '10px' : '11.5px', fontWeight: 800, fill: nodeText(k) }">{{ name }}</text>
            <g v-if="method === 'kahn' && step.indeg">
              <circle :cx="pos[k].x + NW / 2" :cy="pos[k].y - NH / 2" r="8" :fill="step.indeg[k] === 0 ? '#1E7A4B' : '#FFFFFF'" :stroke="step.indeg[k] === 0 ? '#1E7A4B' : '#3A3A3A'" stroke-width="1.5" />
              <text :x="pos[k].x + NW / 2" :y="pos[k].y - NH / 2 + 3.5" text-anchor="middle"
                :style="{ fontFamily: 'Fira Code, monospace', fontSize: '9.5px', fontWeight: 800, fill: step.indeg[k] === 0 ? '#FFFFFF' : '#141414' }">{{ step.indeg[k] }}</text>
            </g>
          </g>
        </svg>

        <div class="tp-lists">
          <div class="tp-list">
            <span class="tp-lname">{{ method === 'kahn' ? 'Queue (in-degree 0)' : 'DFS call stack' }}</span>
            <span v-for="k in step.box" :key="'q' + k" class="tp-tok">{{ G.nodes[k] }}</span>
            <span v-if="!step.box.length" class="tp-empty">empty</span>
          </div>
          <div class="tp-list">
            <span class="tp-lname">{{ method === 'kahn' ? 'Topological order' : 'Finished (push order)' }}</span>
            <span v-for="k in step.out" :key="'o' + k" class="tp-tok tp-tok-out">{{ G.nodes[k] }}</span>
            <span v-if="!step.out.length" class="tp-empty">—</span>
          </div>
        </div>

        <div class="tp-msg" :class="{ done: step.done && !step.cycle, bad: step.cycle }">
          <span class="tp-stepno">Step {{ idx + 1 }} / {{ total }}</span>
          <span v-html="step.msg"></span>
        </div>
      </div>

      <!-- RIGHT -->
      <div class="tp-right">
        <div class="tp-tabs">
          <button v-for="t in ['Code', 'Pseudocode', 'Complexity']" :key="t" class="tp-tab" :class="{ on: tab === t }" @click="tab = t">{{ t }}</button>
          <div class="tp-spacer"></div>
          <select v-if="tab === 'Code'" class="tp-select" v-model="lang">
            <option v-for="l in Object.keys(CODE[method])" :key="l">{{ l }}</option>
          </select>
        </div>
        <div v-if="tab !== 'Complexity'" class="tp-code" ref="codeBox">
          <div v-for="(ln, k) in (tab === 'Code' ? CODE[method][lang] : PSEUDO[method])" :key="method + tab + lang + k"
            class="tp-line" :class="{ hl: ln[1] && ln[1].split(' ').includes(step.key) }">{{ ln[0] || ' ' }}</div>
        </div>
        <div v-else class="tp-cx">
          <table><tbody>
            <tr><th>Method</th><th>Idea</th><th>Time</th></tr>
            <tr><td>Source removal</td><td>Repeatedly take a vertex with in-degree 0</td><td class="mono">O(V + E)</td></tr>
            <tr><td>DFS</td><td>Reverse of finishing order</td><td class="mono">O(V + E)</td></tr>
          </tbody></table>
          <div class="tp-note">Every vertex is handled once and every edge is looked at once → <b>O(V + E)</b> with an adjacency list. This graph: V = {{ G.nodes.length }}, E = {{ G.edges.length }}.</div>
          <div class="tp-note">Both methods detect cycles: Kahn ends with vertices left over; DFS meets an edge back to a vertex still on the stack. Try the <b>"Has a cycle"</b> preset.</div>
          <div class="tp-note">Source removal is <b>decrease and conquer</b>: removing one source leaves a smaller DAG with the same problem.</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, nextTick, onBeforeUnmount } from 'vue'

const props = defineProps({
  initialMethod: { type: String, default: 'kahn' },   // 'kahn' or 'dfs'
  initialPreset: { type: Number, default: 0 },
})
const uid = Math.random().toString(36).slice(2, 7)   // unique marker ids per slide

const PRESETS = [
  { name: 'Courses (5)', edges: 'C1>C3, C2>C3, C3>C4, C3>C5, C4>C5' },
  { name: 'Getting dressed (9)', edges: 'Shorts>Pants, Shorts>Shoes, Pants>Belt, Pants>Shoes, Belt>Jacket, Shirt>Belt, Shirt>Tie, Tie>Jacket, Socks>Shoes, Watch' },
  { name: 'Build order (6)', edges: 'Utils>Model, Utils>DB, Model>API, DB>API, API>UI, Config>DB' },
  { name: 'Has a cycle', edges: 'A>B, B>C, C>A, C>D' },
]

/* ── code: Kahn ── */
const KAHN = {
  Java: [
    ['List<Integer> topoSort(List<List<Integer>> adj, int n) {'],
    ['    int[] indeg = new int[n];', 'init'],
    ['    for (int u = 0; u < n; u++)', 'init'],
    ['        for (int v : adj.get(u)) indeg[v]++;', 'init'],
    ['    Queue<Integer> q = new LinkedList<>();', 'queue'],
    ['    for (int u = 0; u < n; u++)', 'queue'],
    ['        if (indeg[u] == 0) q.add(u);', 'queue'],
    ['    List<Integer> order = new ArrayList<>();'],
    ['    while (!q.isEmpty()) {', 'loop'],
    ['        int u = q.poll();', 'pop'],
    ['        order.add(u);', 'pop'],
    ['        for (int v : adj.get(u))', 'edge'],
    ['            if (--indeg[v] == 0) q.add(v);', 'edge'],
    ['    }'],
    ['    if (order.size() < n)', 'cycle'],
    ['        throw new IllegalStateException("cycle");', 'cycle'],
    ['    return order;', 'done'],
    ['}'],
  ],
  'C++': [
    ['vector<int> topoSort(vector<vector<int>>& adj, int n) {'],
    ['    vector<int> indeg(n, 0);', 'init'],
    ['    for (int u = 0; u < n; u++)', 'init'],
    ['        for (int v : adj[u]) indeg[v]++;', 'init'],
    ['    queue<int> q;', 'queue'],
    ['    for (int u = 0; u < n; u++)', 'queue'],
    ['        if (indeg[u] == 0) q.push(u);', 'queue'],
    ['    vector<int> order;'],
    ['    while (!q.empty()) {', 'loop'],
    ['        int u = q.front(); q.pop();', 'pop'],
    ['        order.push_back(u);', 'pop'],
    ['        for (int v : adj[u])', 'edge'],
    ['            if (--indeg[v] == 0) q.push(v);', 'edge'],
    ['    }'],
    ['    if ((int)order.size() < n) return {};  // cycle', 'cycle'],
    ['    return order;', 'done'],
    ['}'],
  ],
  Python: [
    ['from collections import deque'],
    ['def topo_sort(adj, n):'],
    ['    indeg = [0] * n', 'init'],
    ['    for u in range(n):', 'init'],
    ['        for v in adj[u]: indeg[v] += 1', 'init'],
    ['    q = deque(u for u in range(n) if indeg[u] == 0)', 'queue'],
    ['    order = []'],
    ['    while q:', 'loop'],
    ['        u = q.popleft()', 'pop'],
    ['        order.append(u)', 'pop'],
    ['        for v in adj[u]:', 'edge'],
    ['            indeg[v] -= 1', 'edge'],
    ['            if indeg[v] == 0: q.append(v)', 'edge'],
    ['    if len(order) < n:', 'cycle'],
    ['        raise ValueError("cycle")', 'cycle'],
    ['    return order', 'done'],
  ],
  C: [
    ['int topoSort(int n, int adj[][MAXN], int deg[], int order[]) {'],
    ['    int indeg[MAXN] = {0}, q[MAXN], head = 0, tail = 0, cnt = 0;', 'init'],
    ['    for (int u = 0; u < n; u++)', 'init'],
    ['        for (int k = 0; k < deg[u]; k++) indeg[adj[u][k]]++;', 'init'],
    ['    for (int u = 0; u < n; u++)', 'queue'],
    ['        if (indeg[u] == 0) q[tail++] = u;', 'queue'],
    ['    while (head < tail) {', 'loop'],
    ['        int u = q[head++];', 'pop'],
    ['        order[cnt++] = u;', 'pop'],
    ['        for (int k = 0; k < deg[u]; k++)', 'edge'],
    ['            if (--indeg[adj[u][k]] == 0) q[tail++] = adj[u][k];', 'edge'],
    ['    }'],
    ['    return cnt == n;   /* 0 → the graph has a cycle */', 'cycle done'],
    ['}'],
  ],
}
/* ── code: DFS ── */
const DFS = {
  Java: [
    ['int[] state;               // 0 = new, 1 = on stack, 2 = done'],
    ['Deque<Integer> result = new ArrayDeque<>();'],
    [''],
    ['void dfs(int u) {', 'visit'],
    ['    state[u] = 1;', 'visit'],
    ['    for (int v : adj.get(u)) {', 'edge'],
    ['        if (state[v] == 1) throw new IllegalStateException("cycle");', 'cycle'],
    ['        if (state[v] == 0) dfs(v);', 'edge'],
    ['    }'],
    ['    state[u] = 2;', 'finish'],
    ['    result.push(u);         // finished → push on front', 'finish'],
    ['}'],
    ['List<Integer> topoSort() {'],
    ['    for (int u = 0; u < n; u++)', 'outer'],
    ['        if (state[u] == 0) dfs(u);', 'outer'],
    ['    return new ArrayList<>(result);   // reverse finish order', 'done'],
    ['}'],
  ],
  'C++': [
    ['vector<int> state;          // 0 = new, 1 = on stack, 2 = done'],
    ['vector<int> order;'],
    ['void dfs(int u) {', 'visit'],
    ['    state[u] = 1;', 'visit'],
    ['    for (int v : adj[u]) {', 'edge'],
    ['        if (state[v] == 1) throw runtime_error("cycle");', 'cycle'],
    ['        if (state[v] == 0) dfs(v);', 'edge'],
    ['    }'],
    ['    state[u] = 2;', 'finish'],
    ['    order.push_back(u);     // finish order', 'finish'],
    ['}'],
    ['vector<int> topoSort() {'],
    ['    for (int u = 0; u < n; u++)', 'outer'],
    ['        if (state[u] == 0) dfs(u);', 'outer'],
    ['    reverse(order.begin(), order.end());', 'done'],
    ['    return order;', 'done'],
    ['}'],
  ],
  Python: [
    ['def topo_sort(adj, n):'],
    ['    state, order = [0] * n, []    # 0 new, 1 on stack, 2 done'],
    ['    def dfs(u):', 'visit'],
    ['        state[u] = 1', 'visit'],
    ['        for v in adj[u]:', 'edge'],
    ['            if state[v] == 1: raise ValueError("cycle")', 'cycle'],
    ['            if state[v] == 0: dfs(v)', 'edge'],
    ['        state[u] = 2', 'finish'],
    ['        order.append(u)          # finish order', 'finish'],
    ['    for u in range(n):', 'outer'],
    ['        if state[u] == 0: dfs(u)', 'outer'],
    ['    return order[::-1]           # reverse it', 'done'],
  ],
  C: [
    ['int state[MAXN], order[MAXN], cnt = 0, hasCycle = 0;'],
    ['void dfs(int u) {', 'visit'],
    ['    state[u] = 1;', 'visit'],
    ['    for (int k = 0; k < deg[u]; k++) {', 'edge'],
    ['        int v = adj[u][k];', 'edge'],
    ['        if (state[v] == 1) { hasCycle = 1; return; }', 'cycle'],
    ['        if (state[v] == 0) dfs(v);', 'edge'],
    ['    }'],
    ['    state[u] = 2;', 'finish'],
    ['    order[cnt++] = u;          /* finish order */', 'finish'],
    ['}'],
    ['/* call dfs(u) for every new u, then read order[] backwards */', 'outer done'],
  ],
}
const CODE = { kahn: KAHN, dfs: DFS }
const PSEUDO = {
  kahn: [
    ['TopoSort-SourceRemoval(G)'],
    ['  compute in-degree of every vertex', 'init'],
    ['  Q ← all vertices with in-degree 0', 'queue'],
    ['  while Q is not empty', 'loop'],
    ['    u ← remove from Q; append u to order', 'pop'],
    ['    for each edge u → v', 'edge'],
    ['      in-degree[v] ← in-degree[v] − 1', 'edge'],
    ['      if it becomes 0: add v to Q', 'edge'],
    ['  if order has fewer than V vertices: cycle!', 'cycle'],
    ['  return order', 'done'],
  ],
  dfs: [
    ['TopoSort-DFS(G)'],
    ['  for each vertex u not yet visited', 'outer'],
    ['    DFS(u)', 'outer'],
    ['  return vertices in REVERSE finishing order', 'done'],
    [''],
    ['DFS(u)', 'visit'],
    ['  mark u "on stack"', 'visit'],
    ['  for each edge u → v', 'edge'],
    ['    if v is on stack: cycle!', 'cycle'],
    ['    if v is new: DFS(v)', 'edge'],
    ['  mark u finished; record it', 'finish'],
  ],
}

/* ── graph parsing + layout ── */
const W = 470, H = 196, NW = 58, NH = 26
const preset = ref(props.initialPreset)
const edgeText = ref(PRESETS[props.initialPreset].edges)
const method = ref(props.initialMethod)
const error = ref('')
const G = ref({ nodes: [], edges: [], adj: [] })
const pos = ref([])
const steps = ref([])
const idx = ref(0)
const playing = ref(false)
const speed = ref(900)
const tab = ref('Code')
const lang = ref('Java')
const codeBox = ref(null)
let timer = null

function parse(text) {
  const nodes = [], edges = []
  const id = (s) => { let k = nodes.indexOf(s); if (k < 0) { nodes.push(s); k = nodes.length - 1 } return k }
  for (const part of text.split(',').map(s => s.trim()).filter(Boolean)) {
    const m = part.split('>').map(s => s.trim())
    if (m.length === 1 && m[0]) { id(m[0]); continue }
    if (m.length !== 2 || !m[0] || !m[1]) throw new Error(`Can't read "${part}" — use A>B`)
    const a = id(m[0]), b = id(m[1])
    if (a === b) throw new Error(`Self-loop ${m[0]}>${m[0]} is a cycle`)
    if (!edges.some(([x, y]) => x === a && y === b)) edges.push([a, b])
  }
  if (nodes.length < 2) throw new Error('Need at least 2 vertices')
  if (nodes.length > 10) throw new Error('Use at most 10 vertices')
  const adj = nodes.map(() => [])
  edges.forEach(([a, b]) => adj[a].push(b))
  return { nodes, edges, adj }
}

function layout(g) {
  const n = g.nodes.length, layer = Array(n).fill(0), indeg = Array(n).fill(0)
  g.edges.forEach(([, b]) => indeg[b]++)
  const q = [], seen = Array(n).fill(false)
  for (let u = 0; u < n; u++) if (!indeg[u]) q.push(u)
  while (q.length) {
    const u = q.shift(); seen[u] = true
    for (const v of g.adj[u]) { layer[v] = Math.max(layer[v], layer[u] + 1); if (--indeg[v] === 0) q.push(v) }
  }
  // vertices on a cycle never reach in-degree 0: put them one layer each after the rest
  let extra = Math.max(0, ...layer.filter((_, k) => seen[k])) + 1
  for (let u = 0; u < n; u++) if (!seen[u]) layer[u] = extra++
  const L = Math.max(...layer) + 1
  const cols = Array.from({ length: L }, () => [])
  layer.forEach((l, u) => cols[l].push(u))
  const p = Array(n)
  cols.forEach((c, l) => c.forEach((u, i) => {
    p[u] = { x: L === 1 ? W / 2 : 40 + (l * (W - 80)) / (L - 1), y: 22 + ((i + 1) * (H - 44)) / (c.length + 1) }
  }))
  return p
}

function edgePath([a, b]) {
  const A = pos.value[a], B = pos.value[b]
  // forward edges: straight line, cut at the box borders so the arrowhead shows
  if (B.x > A.x + 1) {
    const dx = B.x - A.x, dy = B.y - A.y, len = Math.hypot(dx, dy) || 1
    const ux = dx / len, uy = dy / len
    const c = Math.min(Math.abs((NW / 2 + 3) / (ux || 1e-9)), Math.abs((NH / 2 + 3) / (uy || 1e-9)))
    return `M${A.x + ux * c},${A.y + uy * c} L${B.x - ux * c},${B.y - uy * c}`
  }
  // backward / same-column edges (only in graphs with a cycle): curve underneath
  const sx = A.x, sy = A.y + NH / 2, ex = B.x, ey = B.y + NH / 2 + 3
  const depth = 34 + Math.abs(A.x - B.x) * 0.15
  return `M${sx},${sy} C${sx},${sy + depth} ${ex},${ey + depth} ${ex},${ey}`
}

/* ── step generators ── */
function genKahn(g) {
  const n = g.nodes.length, nm = (k) => g.nodes[k]
  const indeg = Array(n).fill(0); g.edges.forEach(([, b]) => indeg[b]++)
  const nodeSt = Array(n).fill('idle'), edgeSt = g.edges.map(() => 'normal')
  const q = [], out = [], list = []
  const push = (o) => list.push({ indeg: [...indeg], nodes: [...nodeSt], edges: [...edgeSt], box: [...q], out: [...out], ...o })
  push({ key: 'init', msg: `Count incoming arrows for each vertex — the <b>in-degree</b> (small badge).` })
  for (let u = 0; u < n; u++) if (!indeg[u]) { q.push(u); nodeSt[u] = 'queue' }
  push({ key: 'queue', msg: `Sources (in-degree 0): <b>${q.map(nm).join(', ') || 'none'}</b> → put them in the queue.` })
  while (q.length) {
    const u = q.shift()
    nodeSt[u] = 'current'
    out.push(u)
    push({ key: 'pop', msg: `Take <b>${nm(u)}</b> from the queue and append it to the order.` })
    for (const v of g.adj[u]) {
      const e = g.edges.findIndex(([a, b]) => a === u && b === v)
      edgeSt[e] = 'active'
      indeg[v]--
      const zero = indeg[v] === 0
      if (zero) { q.push(v); nodeSt[v] = 'queue' }
      push({ key: 'edge', msg: `Remove ${nm(u)} → ${nm(v)}: in-degree of ${nm(v)} becomes <b>${indeg[v]}</b>${zero ? ` → <b>${nm(v)} joins the queue</b>` : ''}.` })
      edgeSt[e] = 'removed'
    }
    nodeSt[u] = 'done'
  }
  if (out.length < n) {
    const left = g.nodes.map((_, k) => k).filter(k => !out.includes(k))
    left.forEach(k => { nodeSt[k] = 'cycle' })
    push({ key: 'cycle', cycle: true, done: true, msg: `Queue is empty but <b>${left.map(nm).join(', ')}</b> remain, each still waiting on another → <b>the graph has a cycle, no topological order exists.</b>` })
  } else {
    push({ key: 'done', done: true, msg: `Topological order: <b>${out.map(nm).join(' → ')}</b>. Every arrow points forward in this list.` })
  }
  return list
}

function genDfs(g) {
  const n = g.nodes.length, nm = (k) => g.nodes[k]
  const state = Array(n).fill(0), edgeSt = g.edges.map(() => 'normal')
  const stack = [], fin = [], list = []
  let cycle = false
  const nodeView = () => state.map((s, k) => (s === 1 ? (stack[stack.length - 1] === k ? 'current' : 'onstack') : s === 2 ? 'done' : 'idle'))
  const push = (o) => list.push({ indeg: null, nodes: nodeView(), edges: [...edgeSt], box: [...stack], out: [...fin], ...o })
  push({ key: 'outer', msg: 'Start DFS from each vertex that is still new, in order. Record a vertex when it <b>finishes</b>.' })
  function dfs(u) {
    if (cycle) return
    state[u] = 1; stack.push(u)
    push({ key: 'visit', msg: `Visit <b>${nm(u)}</b> — it is now on the stack.` })
    for (const v of g.adj[u]) {
      if (cycle) return
      const e = g.edges.findIndex(([a, b]) => a === u && b === v)
      if (state[v] === 1) {
        edgeSt[e] = 'back'; cycle = true
        push({ key: 'cycle', cycle: true, done: true, msg: `Edge ${nm(u)} → ${nm(v)} points back to <b>${nm(v)}</b>, which is still on the stack → <b>cycle! No topological order exists.</b>` })
        return
      }
      if (state[v] === 2) {
        push({ key: 'edge', msg: `${nm(u)} → ${nm(v)}: ${nm(v)} is already finished, skip it.` })
        continue
      }
      edgeSt[e] = 'active'
      push({ key: 'edge', msg: `${nm(u)} → ${nm(v)}: ${nm(v)} is new → go deeper.` })
      dfs(v)
      if (cycle) return
      edgeSt[e] = 'removed'
    }
    state[u] = 2; stack.pop(); fin.push(u)
    push({ key: 'finish', msg: `<b>${nm(u)}</b> has no unfinished neighbours → it <b>finishes</b> (#${fin.length}).` })
  }
  for (let u = 0; u < n && !cycle; u++) if (state[u] === 0) {
    if (u > 0 && fin.length) push({ key: 'outer', msg: `Back at the top level: <b>${nm(u)}</b> is still new → start a new DFS.` })
    dfs(u)
  }
  if (!cycle) {
    const order = [...fin].reverse()
    list.push({ indeg: null, nodes: state.map(() => 'done'), edges: edgeSt.map(() => 'normal'), box: [], out: order, key: 'done', done: true,
      msg: `Finish order: ${fin.map(nm).join(', ')}. <b>Reverse it</b> → topological order: <b>${order.map(nm).join(' → ')}</b>.` })
  }
  return list
}

function build() {
  stop()
  try { G.value = parse(edgeText.value); error.value = '' } catch (e) { error.value = e.message; return }
  pos.value = layout(G.value)
  steps.value = method.value === 'kahn' ? genKahn(G.value) : genDfs(G.value)
  idx.value = 0
}
function loadPreset() { edgeText.value = PRESETS[preset.value].edges; build() }
function setMethod(m) { method.value = m; build() }
function onKey(e) { e.stopPropagation(); if (e.key === 'Enter') build() }

/* ── view helpers ── */
const blank = { indeg: null, nodes: [], edges: [], box: [], out: [], key: '', msg: '', done: false, cycle: false }
const step = computed(() => steps.value[idx.value] || blank)
const total = computed(() => Math.max(steps.value.length, 1))
const ST = {
  idle: ['#FFFFFF', '#141414', '#141414'], queue: ['#E9F4EE', '#1E7A4B', '#1E7A4B'], current: ['#F05136', '#F05136', '#FFFFFF'],
  onstack: ['#141414', '#141414', '#FFFFFF'], done: ['#F5F5F5', '#BFBFBF', '#9A9A9A'], cycle: ['#FDEDE9', '#C93E27', '#C93E27'],
}
const st = (k) => ST[step.value.nodes[k] || 'idle']
const nodeFill = (k) => (step.value.done && !step.value.cycle ? '#1E7A4B' : st(k)[0])
const nodeStroke = (k) => (step.value.done && !step.value.cycle ? '#1E7A4B' : st(k)[1])
const nodeText = (k) => (step.value.done && !step.value.cycle ? '#FFFFFF' : st(k)[2])

/* ── playback ── */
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
watch([idx, tab, lang, method], async () => {
  await nextTick()
  const box = codeBox.value
  const line = box && box.querySelector('.tp-line.hl')
  if (!line) return
  const top = line.offsetTop - box.offsetTop
  if (top < box.scrollTop + 10 || top > box.scrollTop + box.clientHeight - 30)
    box.scrollTo({ top: Math.max(0, top - box.clientHeight / 3), behavior: 'smooth' })
})

build()
</script>

<style scoped>
.tp {
  --red: #F05136; --red-dark: #C93E27; --red-soft: #FDEDE9; --ink: #141414; --char: #3A3A3A;
  --mute: #7A7A7A; --grey: #F5F5F5; --line: #E4E4E4; --green: #1E7A4B; --green-soft: #E9F4EE;
  font-family: 'Nunito Sans', sans-serif; color: var(--char);
  display: flex; flex-direction: column; gap: 8px; height: 412px; box-sizing: border-box;
}
.tp *, .tp *::before, .tp *::after { box-sizing: border-box; }
.mono, .tp-code, .tp-input, .tp-tok { font-family: 'Fira Code', Consolas, monospace; }

.tp-toolbar { display: flex; align-items: center; gap: 6px; background: var(--grey); border-radius: 10px; padding: 6px 10px; }
.tp-input { width: 210px; font-size: 11.5px; padding: 5px 8px; border: 1px solid var(--line); border-radius: 6px; background: #fff; color: var(--ink); }
.tp-btn { font-family: inherit; font-size: 12px; font-weight: 700; padding: 5px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--ink); cursor: pointer; }
.tp-btn:disabled { opacity: .4; cursor: default; }
.tp-btn-red { background: var(--red); border-color: var(--red); color: #fff; }
.tp-btn-play { border-color: var(--ink); background: var(--ink); color: #fff; min-width: 76px; }
.tp-select { font-family: inherit; font-size: 12px; padding: 4px 6px; border: 1px solid var(--line); border-radius: 6px; background: #fff; color: var(--ink); }
.tp-error { font-size: 11px; color: var(--red-dark); font-weight: 700; }
.tp-spacer { flex: 1; }

.tp-main { flex: 1; display: grid; grid-template-columns: 1.15fr 1fr; gap: 10px; min-height: 0; }
.tp-left { display: flex; flex-direction: column; gap: 6px; min-height: 0; }
.tp-methods { display: flex; gap: 4px; }
.tp-mtab { font-family: inherit; font-size: 11.5px; font-weight: 800; padding: 4px 12px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--char); cursor: pointer; }
.tp-mtab.on { background: var(--ink); border-color: var(--ink); color: #fff; }
.tp-graph { width: 100%; height: auto; display: block; background: #FAFAFA; border-radius: 8px; }
.tp-graph rect, .tp-graph line { transition: fill .25s, stroke .25s; }

.tp-lists { display: flex; flex-direction: column; gap: 4px; }
.tp-list { display: flex; align-items: center; flex-wrap: wrap; gap: 4px; background: var(--grey); border-radius: 8px; padding: 4px 8px; min-height: 28px; }
.tp-lname { font-size: 10px; font-weight: 800; letter-spacing: .06em; text-transform: uppercase; color: var(--red); margin-right: 4px; }
.tp-tok { font-size: 10.5px; font-weight: 700; background: #fff; border: 1.5px solid var(--ink); border-radius: 5px; padding: 1px 6px; color: var(--ink); }
.tp-tok-out { border-color: var(--green); color: var(--green); background: var(--green-soft); }
.tp-empty { font-size: 10.5px; color: var(--mute); font-style: italic; }

.tp-msg { font-size: 12px; line-height: 1.45; background: var(--red-soft); color: var(--ink); border-radius: 8px; padding: 6px 10px; flex: 1; min-height: 0; overflow: auto; }
.tp-msg.done { background: var(--green-soft); }
.tp-msg.bad { background: var(--red-soft); border: 1.5px solid var(--red); }
.tp-stepno { display: block; font-size: 10px; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; color: var(--red); margin-bottom: 2px; }
.tp-msg.done .tp-stepno { color: var(--green); }

.tp-right { display: flex; flex-direction: column; border: 1px solid var(--line); border-radius: 10px; overflow: hidden; min-height: 0; }
.tp-tabs { display: flex; gap: 4px; align-items: center; padding: 6px 8px; border-bottom: 1px solid var(--line); background: #fff; }
.tp-tab { font-family: inherit; font-size: 12px; font-weight: 700; padding: 4px 10px; border-radius: 6px; border: 1px solid var(--line); background: #fff; color: var(--char); cursor: pointer; }
.tp-tab.on { background: var(--red); border-color: var(--red); color: #fff; }
.tp-code { flex: 1; overflow: auto; padding: 6px 0; font-size: 10.5px; line-height: 1.5; background: #fff; position: relative; }
.tp-line { white-space: pre; padding: 0 10px; color: var(--char); }
.tp-line.hl { background: var(--red-soft); color: var(--red-dark); font-weight: 700; }
.tp-cx { padding: 10px; font-size: 11.5px; overflow: auto; }
.tp-cx table { width: 100%; border-collapse: collapse; font-size: inherit; }
.tp-cx th { background: var(--red); color: #fff; text-align: left; padding: 5px 8px; }
.tp-cx td { padding: 5px 8px; border-bottom: 1px solid var(--line); }
.tp-note { margin-top: 8px; background: var(--grey); border-radius: 8px; padding: 7px 10px; line-height: 1.5; }
</style>