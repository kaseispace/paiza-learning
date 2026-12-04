<script setup lang="ts">
const lines = [
  '5',
  '1 2 3 4 5',
]
const N = Number(lines[0])
const values = lines[1].split(' ').map(Number)

const answer: number[] = []

const dfs = (index: number) => {
  if (index > N) {
    return
  }

  answer.push(values[index - 1])

  dfs(index * 2)
  dfs(index * 2 + 1)
}

dfs(1)

console.log(answer.join('\n'))
</script>
