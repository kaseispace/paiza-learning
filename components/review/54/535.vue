<script setup lang="ts">
const lines = [
  '4 3 0 1 B',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - W B - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
  '- - - - - - - -',
]
const [r, c, dr, dc, p] = lines[0].split(' ')
const board = lines.slice(1).map(line => line.split(' '))

const row = Number(r) - 1
const col = Number(c) - 1
const dRow = Number(dr)
const dCol = Number(dc)

const opponent = p === 'B' ? 'W' : 'B'

let nr = row + dRow
let nc = col + dCol

const flipped: [number, number][] = []

while (0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === opponent) {
  flipped.push([nr + 1, nc + 1])
  nr += dRow
  nc += dCol
}

if (flipped.length > 0 && 0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === p) {
  console.log(flipped.map(([r, c]) => `${r} ${c}`).join('\n'))
}
else {
  console.log('0')
}
</script>
