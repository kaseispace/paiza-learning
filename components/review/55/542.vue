<script setup lang="ts">
const lines = [
  '5',
  '3',
  '5',
  '2',
  '0',
  '4',
]
const P = lines.slice(1).map(Number)

const answer: number[] = []

let current = 1

while (current !== 0) {
  answer.push(current)
  current = P[current - 1]
}

console.log(answer.join('\n'))
</script>
