<script setup lang="ts">
const lines = [
  '3 17',
  '5 4 1',
  '7 6 2',
  '2 1 4',
]
const [N, W] = lines[0].split(' ').map(Number)
const items: [number, number][] = []

for (let i = 1; i <= N; i++) {
  const [v, w, m] = lines[i].split(' ').map(Number)

  let count = m
  let k = 1

  while (k <= count) {
    items.push([v * k, w * k])

    count -= k
    k *= 2
  }

  if (count > 0) {
    items.push([v * count, w * count])
  }
}

const dp: number[] = Array(W + 1).fill(0)

for (const [value, weight] of items) {
  for (let j = W; j >= weight; j--) {
    dp[j] = Math.max(dp[j], dp[j - weight] + value)
  }
}

console.log(Math.max(...dp))
</script>
