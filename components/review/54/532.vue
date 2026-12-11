<script setup lang="ts">
const lines = [
  '4 3 B',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - W B - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
]
const [r, c, p] = lines[0].split(' ')
const board = lines.slice(1).map(line => line.split(' '))

const row = Number(r) - 1
const col = Number(c) - 1

if (board[row][col] !== '-') {
  console.log('NO')
  process.exit(0)
}

const opponent = p === 'B' ? 'W' : 'B'

const directions = [[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 1], [1, -1], [1, 0], [1, 1]]

let legal = false

for (const [dr, dc] of directions) {
  let nr = row + dr
  let nc = col + dc

  let count = 0

  while (0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === opponent) {
    count++
    nr += dr
    nc += dc
  }

  if (count > 0 && 0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === p) {
    legal = true
    break
  }
}

console.log(legal ? 'YES' : 'NO')
</script>
