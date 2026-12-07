<script setup lang="ts">
const lines = [
  '5',
  '10000 100 1 1000 10',
  '1 2',
  '2 3',
  '3 4',
  '4 5',
  '3 5',
]
const n = Number(lines[0])
const a = lines[1].split(' ').map(Number)

const edges: [number, number][] = []

const graph: number[][] = Array.from({ length: n }, () => [])

for (let i = 0; i < n; i++) {
  const [u, v] = lines[i + 2].split(' ').map(Number)

  edges.push([u - 1, v - 1])

  graph[u - 1].push(v - 1)
  graph[v - 1].push(u - 1)
}

let root = 0

for (let i = 1; i < n; i++) {
  if (a[i] > a[root]) {
    root = i
  }
}

const degree = graph.map(v => v.length)
const removed: boolean[] = Array(n).fill(false)
const queue: number[] = []

for (let i = 0; i < n; i++) {
  if (degree[i] === 1) {
    queue.push(i)
  }
}

let head = 0

while (head < queue.length) {
  const v = queue[head++]

  removed[v] = true

  for (const to of graph[v]) {
    if (removed[to]) {
      continue
    }

    degree[to]--

    if (degree[to] === 1) {
      queue.push(to)
    }
  }
}

const onCycle = removed.map(v => !v)

const cycleEdges: [number, number][] = []

for (const [u, v] of edges) {
  if (onCycle[u] && onCycle[v]) {
    cycleEdges.push([u, v])
  }
}

let best: number[] = []

for (const [cutU, cutV] of cycleEdges) {
  const tree: number[][] = Array.from({ length: n }, () => [])

  for (const [u, v] of edges) {
    if ((u === cutU && v === cutV) || (u === cutV && v === cutU)) {
      continue
    }

    tree[u].push(v)
    tree[v].push(u)
  }

  const parent: number[] = Array(n).fill(-1)
  const order = [root]

  parent[root] = root

  for (let i = 0; i < order.length; i++) {
    const v = order[i]

    for (const to of tree[v]) {
      if (parent[to] !== -1) {
        continue
      }

      parent[to] = v
      order.push(to)
    }
  }

  const dp: number[][] = Array(n)

  for (let i = order.length - 1; i >= 0; i--) {
    const v = order[i]

    let cur = [-Infinity, a[v]]
    let size = 1

    for (const to of tree[v]) {
      if (to !== parent[v]) {
        const child = dp[to]

        const next: number[] = Array(size + child.length).fill(-Infinity)

        for (let s1 = 1; s1 <= size; s1++) {
          next[s1] = Math.max(next[s1], cur[s1])

          for (let s2 = 1; s2 < child.length; s2++) {
            next[s1 + s2] = Math.max(next[s1 + s2], cur[s1] + child[s2])
          }
        }

        size += child.length - 1
        cur = next
      }
    }

    dp[v] = cur
  }

  const now: number[] = []

  for (let k = 1; k <= n; k++) {
    now.push(dp[root][k])
  }

  let better = false

  if (best === null) {
    better = true
  }
  else {
    for (let i = 0; i < n; i++) {
      if (now[i] > best[i]) {
        better = true
        break
      }

      if (now[i] < best[i]) {
        break
      }
    }
  }

  if (better) {
    best = now
  }
}

console.log(best.join('\n'))
</script>
