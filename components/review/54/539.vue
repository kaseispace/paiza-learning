<script setup lang="ts">
const lines = [
  '1',
  '4 3',
]
const N = Number(lines[0])
const board: string[][] = Array.from({ length: 8 }, () => Array(8).fill('-'))

board[3][3] = 'W'
board[3][4] = 'B'
board[4][3] = 'B'
board[4][4] = 'W'

const directions = [[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 1], [1, -1], [1, 0], [1, 1]]

const getFlipped = (row: number, col: number, player: string) => {
  if (board[row][col] !== '-') {
    return []
  }

  const opponent = player === 'B' ? 'W' : 'B'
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

    if (current.length > 0 && 0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === player) {
      flipped.push(...current)
    }
  }

  return flipped
}

const hasLegalMove = (player: string) => {
  for (let row = 0; row < 8; row++) {
    for (let col = 0; col < 8; col++) {
      if (getFlipped(row, col, player).length > 0) {
        return true
      }
    }
  }

  return false
}

const getWinner = () => {
  let black = 0
  let white = 0

  for (const row of board) {
    for (const cell of row) {
      if (cell === 'B') {
        black++
      }
      else if (cell === 'W') {
        white++
      }
    }
  }

  if (black > white) {
    return 'B'
  }

  if (white > black) {
    return 'W'
  }

  return 'draw'
}

let player = 'B'
let result = null

for (let i = 1; i <= N; i++) {
  const [r, c] = lines[i].split(' ').map(Number)

  const row = r - 1
  const col = c - 1

  const opponent = player === 'B' ? 'W' : 'B'

  if (!hasLegalMove(player)) {
    if (!hasLegalMove(opponent)) {
      result = getWinner()
      break
    }

    player = opponent
  }

  const flipped = getFlipped(row, col, player)

  if (flipped.length === 0) {
    result = 'Error'
    break
  }

  board[row][col] = player

  for (const [fr, fc] of flipped) {
    board[fr][fc] = player
  }

  const nextPlayer = player === 'B' ? 'W' : 'B'

  if (hasLegalMove(nextPlayer)) {
    player = nextPlayer
  }
  else if (!hasLegalMove(player)) {
    result = getWinner()
    break
  }
}

if (result !== null) {
  console.log(result)
}
else {
  console.log(board.map(row => row.join(' ')).join('\n'))
}
</script>
