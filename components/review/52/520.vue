<script setup lang="ts">
const lines = [
  '5 2',
  '2 3 4 5 1',
]
const [n, k] = lines[0].split(' ').map(Number)
const a = lines[1].split(' ').map(Number)

const dp: number[][] = Array.from({ length: k + 1 }, () => Array(n + 1).fill(0))

for (let i = 1; i <= n; i++) {
  dp[0][i] = a[i - 1]
}

for (let j = 1; j <= k; j++) {
  for (let i = 1; i <= n; i++) {
    dp[j][i] = dp[j - 1][dp[j - 1][i]]
  }
}

const answer: number[] = []

for (let i = 1; i <= n; i++) {
  answer.push(dp[k][i])
}

console.log(answer.join('\n'))
</script>
