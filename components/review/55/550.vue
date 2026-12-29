<script setup lang="ts">
const lines = [
  '6 5',
  '1 2',
  '2 4',
  '4 3',
  '3 5',
  '5 1',
]
const [N, M] = lines[0].split(' ').map(Number)
const graph: number[][] = Array.from({ length: N + 1 }, () => [])

for (let i = 1; i <= M; i++) {
  const [a, b] = lines[i].split(' ').map(Number)

  graph[a].push(b)
  graph[b].push(a)
}

const visited: boolean[] = Array(N + 1).fill(false)

const dfs = (start: number) => {
  const stack = [start]
  visited[start] = true

  while (stack.length > 0) {
    const current = stack.pop()!

    for (const next of graph[current]) {
      if (visited[next]) {
        continue
      }

      visited[next] = true
      stack.push(next)
    }
  }
}

let count = 0

for (let i = 1; i <= N; i++) {
  if (!visited[i]) {
    dfs(i)
    count++
  }
}

console.log(count)
</script>
