<script setup lang="ts">
const lines = [
  'B B B B B B B B',
  'B B B B B B B B',
  'B B B B B B B B',
  'B B B B B B B B',
  'B B B B B B B B',
  'B B B B B B B B',
  'B B B B B B B B',
  'B B B B B B B B',
]
const board = lines.map(line => line.split(' '))
const directions = [[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 1], [1, -1], [1, 0], [1, 1]]

const hasLegalMove = (player: string) => {
  const opponent = player === 'B' ? 'W' : 'B'

  for (let row = 0; row < 8; row++) {
    for (let col = 0; col < 8; col++) {
      if (board[row][col] !== '-') {
        continue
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

        if (count > 0 && 0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === player) {
          return true
        }
      }
    }
  }

  return false
}

if (hasLegalMove('B') || hasLegalMove('W')) {
  console.log('not end')
}
else {
  let black = 0
  let white = 0

  for (let row = 0; row < 8; row++) {
    for (let col = 0; col < 8; col++) {
      if (board[row][col] === 'B') {
        black++
      }
      else if (board[row][col] === 'W') {
        white++
      }
    }
  }

  if (black > white) {
    console.log('B')
  }
  else if (white > black) {
    console.log('W')
  }
  else {
    console.log('draw')
  }
}
</script>
