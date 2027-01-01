<script setup lang="ts">
const lines = [
  '2',
  '1 2',
  '4 8',
  '16 32',
  '64 128',
]
const teams = lines.slice(1).map(line => line.split(' ').map(Number))

const results: Set<number> = new Set()

for (const a of teams[0]) {
  for (const b of teams[1]) {
    for (const c of teams[2]) {
      for (const d of teams[3]) {
        results.add(a ^ b ^ c ^ d)
      }
    }
  }
}

const answer = [...results].sort((a, b) => a - b)

console.log(answer.length)
console.log(answer.join('\n'))
</script>
