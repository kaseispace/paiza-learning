<script setup lang="ts">
const lines = [
  '5',
  '2 3',
  '0 4',
  '0 0',
  '5 0',
  '0 0',
]
const tree = lines.slice(1).map(line => line.split(' ').map(Number))

const answer: number[] = []

const dfs = (v: number) => {
  if (v === 0) {
    return
  }

  answer.push(v)

  const [left, right] = tree[v - 1]

  dfs(left)
  dfs(right)
}

dfs(1)

console.log(answer.join('\n'))
</script>
