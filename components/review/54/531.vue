<script setup lang="ts">
const lines = [
  '1',
  'd4 B',
]
const N = Number(lines[0])
const board: string[][] = Array.from({ length: 8 }, () => Array(8).fill('-'))

for (let i = 1; i <= N; i++) {
  const [position, color] = lines[i].split(' ')

  const col = position.charCodeAt(0) - 'a'.charCodeAt(0)
  const row = Number(position[1]) - 1

  board[row][col] = color
}

console.log(board.map(row => row.join(' ')).join('\n'))
</script>
