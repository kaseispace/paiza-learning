<script setup lang="ts">
const lines = [
  '5',
  '1 2',
  '2 3',
  '2 4',
  '1 5',
]
const N = Number(lines[0])
const graph: number[][] = Array.from({ length: N + 1 }, () => [])

for (let i = 1; i < N; i++) {
  const [a, b] = lines[i].split(' ').map(Number)

  graph[a].push(b)
  graph[b].push(a)
}

const depth: number[] = Array(N + 1).fill(-1)

const queue: number[] = [1]
depth[1] = 0

let head = 0

while (head < queue.length) {
  const current = queue[head++]

  for (const next of graph[current]) {
    if (depth[next] !== -1) {
      continue
    }

    depth[next] = depth[current] + 1
    queue.push(next)
  }
}

console.log(depth.slice(1).join('\n'))
</script>
