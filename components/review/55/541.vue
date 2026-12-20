<script setup lang="ts">
const lines = [
  'B',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - W W B - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
]
const p = lines[0]
const board = lines.slice(1).map(line => line.split(' '))

const opponent = p === 'B' ? 'W' : 'B'

const directions = [[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 1], [1, -1], [1, 0], [1, 1]]

const getFlipped = (row: number, col: number) => {
  if (board[row][col] !== '-') {
    return []
  }

  const flipped: [number, number][] = []

  for (const [dr, dc] of directions) {
    let nr = row + dr
    let nc = col + dc

    const current: [number, number][] = []

    while (0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === opponent) {
      current.push([nr, nc])

      nr += dr
      nc += dc
    }

    if (current.length > 0 && 0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === p) {
      flipped.push(...current)
    }
  }

  return flipped
}

const countLegalMoves = () => {
  let count = 0

  for (let r = 0; r < 8; r++) {
    for (let c = 0; c < 8; c++) {
      if (getFlipped(r, c).length > 0) {
        count++
      }
    }
  }

  return count
}

let maxMoves = -1
const answer: string[] = []

for (let r = 0; r < 8; r++) {
  for (let c = 0; c < 8; c++) {
    const flipped = getFlipped(r, c)

    if (flipped.length === 0) {
      continue
    }

    board[r][c] = p

    for (const [fr, fc] of flipped) {
      board[fr][fc] = p
    }

    const count = countLegalMoves()

    board[r][c] = '-'

    for (const [fr, fc] of flipped) {
      board[fr][fc] = opponent
    }

    if (count > maxMoves) {
      maxMoves = count
      answer.length = 0
      answer.push(`${r + 1} ${c + 1}`)
    }
    else if (count === maxMoves) {
      answer.push(`${r + 1} ${c + 1}`)
    }
  }
}

console.log(answer.length > 0 ? answer.join('\n') : '0')
</script>
