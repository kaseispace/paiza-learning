<script setup lang="ts">
const lines = [
  '2',
  '0 0 0',
  '1 1 1',
]
const n = Number(lines[0])
const points = lines.slice(1).map(line => line.split(' ').map(Number))

const graph: number[][] = Array.from({ length: n }, () => [])
const reverseGraph: number[][] = Array.from({ length: n }, () => [])

for (let i = 0; i < n; i++) {
  const [x1, y1, a] = points[i]

  for (let j = 0; j < n; j++) {
    if (i === j) {
      continue
    }

    const [x2, y2] = points[j]

    const dist = Math.max(Math.abs(x1 - x2), Math.abs(y1 - y2))

    if (dist <= a) {
      graph[i].push(j)
      reverseGraph[j].push(i)
    }
  }
}

const dfs = (start: number, g: number[][]) => {
  const visited: boolean[] = Array(n).fill(false)
  const stack = [start]

  visited[start] = true

  while (stack.length > 0) {
    const v = stack.pop()!

    for (const to of g[v]) {
      if (visited[to]) {
        continue
      }

      visited[to] = true
      stack.push(to)
    }
  }

  return visited
}

const visited1 = dfs(0, graph)

if (visited1.some(v => !v)) {
  console.log('No')
  process.exit(0)
}

const visited2 = dfs(0, reverseGraph)

if (visited2.some(v => !v)) {
  console.log('No')
}
else {
  console.log('Yes')
}
</script>
