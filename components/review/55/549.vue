<script setup lang="ts">
const lines = [
  '5 5',
  '##...',
  '#.#..',
  '.##.#',
  '.....',
  '##.##',
]
const [N, M] = lines[0].split(' ').map(Number)
const grid = lines.slice(1).map(line => line.split(''))

const visited: boolean[][] = Array.from({ length: N }, () => Array(M).fill(false))

const directions = [[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 1], [1, -1], [1, 0], [1, 1]]

const dfs = (row: number, col: number) => {
  const stack = [[row, col]]
  visited[row][col] = true

  while (stack.length > 0) {
    const [r, c] = stack.pop()!

    for (const [dr, dc] of directions) {
      const nr = r + dr
      const nc = c + dc

      if (nr < 0 || nr >= N || nc < 0 || nc >= M) {
        continue
      }

      if (visited[nr][nc] || grid[nr][nc] !== '#') {
        continue
      }

      visited[nr][nc] = true
      stack.push([nr, nc])
    }
  }
}

let count = 0

for (let r = 0; r < N; r++) {
  for (let c = 0; c < M; c++) {
    if (grid[r][c] === '#' && !visited[r][c]) {
      dfs(r, c)
      count++
    }
  }
}

console.log(count)
</script>
