<script setup lang="ts">
const lines = [
  '7 100',
  '7',
  '7',
  '7',
  '7',
  '7',
  '7',
  '7',
]
const [N, M] = lines[0].split(' ').map(Number)
const C = lines.slice(1).map(Number)

let expected = C.reduce((sum, value) => sum + value, 0) / N

for (let i = 2; i <= M; i++) {
  let nextExpected = 0

  for (const score of C) {
    nextExpected += Math.max(score, expected)
  }

  expected = nextExpected / N
}

console.log(expected)
</script>
