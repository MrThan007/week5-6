<template>
  <div class="stats card">
    <div>Total: <strong>{{ total }}</strong></div>
    <div>Completed: <strong>{{ completed }}</strong></div>
  </div>
</template>

<script>
export default {
  props: ['total', 'completed']
}
</script>
