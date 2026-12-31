<script setup lang="ts">
const lines = [
  '1 5 3 2',
  'natto',
  'nana',
  'atto',
]
const [N, M, K] = lines[0].split(' ').map(Number)
const grid = lines.slice(1, N + 1)
const queries = lines.slice(N + 1)

const directions = [[-1, 0], [1, 0], [0, -1], [0, 1]]
const visited: boolean[][] = Array.from({ length: N }, () => Array(M).fill(false))

const words: Set<string> = new Set()

const dfs = (row: number, col: number, word: string, depth: number) => {
  if (depth === K) {
    words.add(word)
    return
  }

  for (const [dr, dc] of directions) {
    const nr = row + dr
    const nc = col + dc

    if (nr < 0 || nr >= N || nc < 0 || nc >= M) {
      continue
    }

    if (visited[nr][nc]) {
      continue
    }

    visited[nr][nc] = true

    dfs(nr, nc, word + grid[nr][nc], depth + 1)

    visited[nr][nc] = false
  }
}

for (let r = 0; r < N; r++) {
  for (let c = 0; c < M; c++) {
    visited[r][c] = true

    dfs(r, c, grid[r][c], 0)

    visited[r][c] = false
  }
}

const answer: string[] = []

for (const query of queries) {
  answer.push(words.has(query) ? 'Yes' : 'No')
}

console.log(answer.join('\n'))
</script>
