<script setup lang="ts">
const lines = ['B',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - W W B - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -']
const p = lines[0]
const board = lines.slice(1).map(line => line.split(' '))

const opponent = p === 'B' ? 'W' : 'B'

const directions = [[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 1], [1, -1], [1, 0], [1, 1]]

const countFlipped = (row: number, col: number) => {
  if (board[row][col] !== '-') {
    return 0
  }

  let total = 0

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
      total += count
    }
  }

  return total
}

let maxFlipped = 0
const answer: string[] = []

for (let r = 0; r < 8; r++) {
  for (let c = 0; c < 8; c++) {
    const count = countFlipped(r, c)

    if (count === 0) {
      continue
    }

    if (count > maxFlipped) {
      maxFlipped = count
      answer.length = 0
      answer.push(`${r + 1} ${c + 1}`)
    }
    else if (count === maxFlipped) {
      answer.push(`${r + 1} ${c + 1}`)
    }
  }
}

console.log(answer.length > 0 ? answer.join('\n') : '0')
</script>
