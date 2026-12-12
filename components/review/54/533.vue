<script setup lang="ts">
const lines = [
  'B',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - W B - - -',
  '- - - B W - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
]
const p = lines[0]
const board = lines.slice(1).map(line => line.split(' '))

const opponent = p === 'B' ? 'W' : 'B'

const directions = [[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 1], [1, -1], [1, 0], [1, 1]]

const isLegal = (row: number, col: number) => {
  if (board[row][col] !== '-') {
    return false
  }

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
      return true
    }
  }

  return false
}

const answer: string[] = []

for (let r = 0; r < 8; r++) {
  for (let c = 0; c < 8; c++) {
    if (isLegal(r, c)) {
      answer.push(`${r + 1} ${c + 1}`)
    }
  }
}

if (answer.length === 0) {
  console.log('0')
}
else {
  console.log(answer.join('\n'))
}
</script>
