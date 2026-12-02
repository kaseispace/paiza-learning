<script setup lang="ts">
const lines = ['10001 2']
const [x, n] = lines[0].split(' ').map(Number)
const MOD = 10000000

let result = 1
let base = x
let exponent = n

while (exponent > 0) {
  if (exponent % 2 === 1) {
    result = (result * base) % MOD
  }

  base = (base * base) % MOD
  exponent = Math.floor(exponent / 2)
}

console.log(result)
</script>
