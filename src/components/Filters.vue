<template>
  <div class="filters">
    <button
      :class="{ active: filter === 'all' }"
      @click="$emit('change', 'all')"
    >
      All
    </button>
    <button
      :class="{ active: filter === 'active' }"
      @click="$emit('change', 'active')"
    >
      Active
    </button>
    <button
      :class="{ active: filter === 'completed' }"
      @click="$emit('change', 'completed')"
    >
      Completed
    </button>
  </div>
</template>

<script>
export default {
  props: {
    filter: {
      type: String,
      required: true
    }
  }
}
</script>
