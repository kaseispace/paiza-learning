<script setup lang="ts">
const lines = [
  '2 1',
  '2 1',
]
const [N, M] = lines[0].split(' ').map(Number)
const matrix: number[][] = Array.from({ length: N }, () => Array(N).fill(0))
const graph: number[][] = Array.from({ length: N }, () => [])

for (let i = 1; i <= M; i++) {
  const [a, b] = lines[i].split(' ').map(Number)

  matrix[a - 1][b - 1] = 1
  graph[a - 1].push(b)
}

const answer: string[] = []

for (let i = 0; i < N; i++) {
  answer.push(matrix[i].join(''))
}

for (let i = 0; i < N; i++) {
  graph[i].sort((a, b) => a - b)
  answer.push(graph[i].map(v => v - 1).join(''))
}

console.log(answer.join('\n'))
</script>
