<script setup lang="ts">
const lines = [
  '9',
  '1 9 2 8 3 7 4 6 5',
]
const N = Number(lines[0])
const a = lines[1].split(' ').map(Number)

const leftMax: number[] = Array(N)
leftMax[0] = a[0]

for (let i = 1; i < N; i++) {
  leftMax[i] = Math.max(leftMax[i - 1], a[i])
}

const rightMax: number[] = Array(N)
rightMax[N - 1] = a[N - 1]

for (let i = N - 2; i >= 0; i--) {
  rightMax[i] = Math.max(rightMax[i + 1], a[i])
}

const answer: number[] = []

for (let k = 1; k <= N - 2; k++) {
  const max1 = leftMax[k - 1]
  const max2 = rightMax[k + 1]

  answer.push(Math.min(max1, max2))
}

console.log(answer.join('\n'))
</script>
