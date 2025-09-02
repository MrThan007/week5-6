<template>
  <div class="todo-input">
    <input
      v-model="text"
      @keyup.enter="submit"
      @keyup.esc="cancel"
      placeholder="Add a new todo and hit Enter..."
      autofocus
    />
    <button class="btn" @click="submit">Add</button>
  </div>
</template>

<script>
import { ref } from 'vue'
export default {
  emits: ['add'],
  setup(_, { emit }) {
    const text = ref('')
    const submit = () => {
      const val = text.value
      if (!val || !val.trim()) return
      emit('add', val)
      text.value = ''
    }
    const cancel = () => (text.value = '')
    return { text, submit, cancel }
  }
}
</script>
