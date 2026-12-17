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

const opponent = p === 'B' ? 'W' : 'B'

if (hasLegalMove(p)) {
  console.log(p)
}
else if (hasLegalMove(opponent)) {
  console.log(opponent)
}
else {
  console.log('end')
}
</script>
