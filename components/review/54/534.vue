<script setup lang="ts">
const lines = [
  '5 17',
  '5 4',
  '7 6',
  '2 1',
  '4 3',
  '13 9',
]
const [N, W] = lines[0].split(' ').map(Number)
const dp: number[] = Array(W + 1).fill(0)

for (let i = 1; i <= N; i++) {
  const [weight, value] = lines[i].split(' ').map(Number)

  for (let w = weight; w <= W; w++) {
    dp[w] = Math.max(dp[w], dp[w - weight] + value)
  }
}

console.log(dp[W])
</script>
