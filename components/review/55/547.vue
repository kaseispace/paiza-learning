<script setup lang="ts">
const lines = [
  '3',
  '1 3',
  '3 2',

]
const N = Number(lines[0])
const graph: number[][] = Array.from({ length: N + 1 }, () => [])

for (let i = 1; i < N; i++) {
  const [a, b] = lines[i].split(' ').map(Number)

  graph[a].push(b)
  graph[b].push(a)
}

const parent: number[] = Array(N + 1).fill(0)
const order = [1]

parent[1] = -1

for (let i = 0; i < order.length; i++) {
  const current = order[i]

  for (const next of graph[current]) {
    if (parent[next] !== 0) {
      continue
    }

    parent[next] = current
    order.push(next)
  }
}

const size: number[] = Array(N + 1).fill(1)

for (let i = order.length - 1; i > 0; i--) {
  const current = order[i]

  size[parent[current]] += size[current]
}

console.log(size.slice(1).join('\n'))
</script>
