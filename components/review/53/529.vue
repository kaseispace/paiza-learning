<script setup lang="ts">
const lines = [
  '4 5 1 4',
  '1 2 20',
  '1 3 15',
  '2 3 10',
  '2 4 20',
  '3 4 15',
]
const [n, m, s, t] = lines[0].split(' ').map(Number)
const capacity: number[][] = Array.from({ length: n + 1 }, () => Array(n + 1).fill(0))

for (let i = 1; i <= m; i++) {
  const [a, b, c] = lines[i].split(' ').map(Number)

  capacity[a][b] = c
}

let visited: boolean[]

const pushFlow = (v: number, flow: number): number => {
  if (v === t) {
    return flow
  }

  visited[v] = true

  for (let to = 1; to <= n; to++) {
    if (visited[to]) {
      continue
    }

    if (capacity[v][to] === 0) {
      continue
    }

    const pushed = pushFlow(to, Math.min(flow, capacity[v][to]))

    if (pushed > 0) {
      capacity[v][to] -= pushed
      return pushed
    }
  }

  return 0
}

let maxFlow = 0

while (true) {
  visited = Array(n + 1).fill(false)

  const pushed = pushFlow(s, Infinity)

  if (pushed === 0) {
    break
  }

  maxFlow += pushed
}

const answer = [String(maxFlow)]

for (let i = 1; i <= n; i++) {
  answer.push(capacity[i].slice(1).join(' '))
}

console.log(answer.join('\n'))
</script>
