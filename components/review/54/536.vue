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

const opponent = p === 'B' ? 'W' : 'B'

const directions = [[-1, -1], [-1, 0], [-1, 1], [0, -1], [0, 1], [1, -1], [1, 0], [1, 1]]

const flipped: [number, number][] = []

for (const [dr, dc] of directions) {
  let nr = row + dr
  let nc = col + dc

  const current: [number, number][] = []

  while (0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === opponent) {
    current.push([nr + 1, nc + 1])

    nr += dr
    nc += dc
  }

  if (current.length > 0 && 0 <= nr && nr < 8 && 0 <= nc && nc < 8 && board[nr][nc] === p) {
    flipped.push(...current)
  }
}

flipped.sort((a, b) => {
  if (a[0] !== b[0]) {
    return a[0] - b[0]
  }

  return a[1] - b[1]
})

if (flipped.length === 0) {
  console.log('0')
}
else {
  console.log(flipped.map(([r, c]) => `${r} ${c}`).join('\n'))
}
</script>
