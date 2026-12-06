<script setup lang="ts">
const lines = [
  '6',
  '1 1 2 4 8 16',
]
const A = lines[1].split(' ').map(Number)

const stack: number[] = []

for (const value of A) {
  let ball = value

  while (stack.length > 0 && stack[stack.length - 1] === ball) {
    stack.pop()
    ball *= 2
  }

  stack.push(ball)
}

const answer: number[] = []

for (let i = stack.length - 1; i >= 0; i--) {
  answer.push(stack[i])
}

console.log(answer.join('\n'))
</script>
