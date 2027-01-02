<script setup lang="ts">
const lines = [
  '5',
  '6',
  '1 1 1 1 1 1',
  '8',
  '2 2 2 2 2 2 2 2',
  '1',
  '4',
  '7',
  '8 8 8 8 8 8 8',
  '3',
  '16 16 16',
]
const N = Number(lines[0])
let dp = new Set([0])

for (let i = 0; i < N; i++) {
  const A = lines[2 * i + 2].trim().split(/\s+/).map(Number)

  const next: Set<number> = new Set()

  for (const value of dp) {
    for (const a of A) {
      next.add(value ^ a)
    }
  }

  dp = next
}

const answer = Array.from(dp).sort((a, b) => a - b)

console.log([answer.length, ...answer].join('\n'))
</script>
