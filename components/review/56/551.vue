<script setup lang="ts">
const lines = [
  '5 3 1',
  '1 2',
  '2 3',
  '2 4',
  '1 5',
]
const [N, S, T] = lines[0].split(' ').map(Number)

const graph: number[][] = Array.from({ length: N + 1 }, () => [])

for (let i = 1; i < N; i++) {
  const [a, b] = lines[i].split(' ').map(Number)

  graph[a].push(b)
  graph[b].push(a)
}

const parent: number[] = Array(N + 1).fill(-1)

const queue = [S]
parent[S] = 0

let head = 0

while (head < queue.length) {
  const current = queue[head++]

  if (current === T) {
    break
  }

  for (const next of graph[current]) {
    if (parent[next] !== -1) {
      continue
    }

    parent[next] = current
    queue.push(next)
  }
}

const answer: number[] = []

let current = T

while (current !== 0) {
  answer.push(current)
  current = parent[current]
}

answer.reverse()

console.log(answer.join('\n'))
</script>
