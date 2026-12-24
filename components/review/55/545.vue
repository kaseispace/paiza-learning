<script setup lang="ts">
const lines = [
  '3',
  '2 3',
  '0 0',
  '0 0',
]
const tree = lines.slice(1).map(line => line.split(' ').map(Number))

const answer: number[] = []

const dfs = (v: number) => {
  if (v === 0) {
    return
  }

  const [left, right] = tree[v - 1]

  dfs(left)
  dfs(right)
  answer.push(v)
}

dfs(1)

console.log(answer.join('\n'))
</script>
