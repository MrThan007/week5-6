<template>
  <main class="app">
    <header class="header">
      <h1>✨ Todo App</h1>
      <small>Feature-rich • localStorage • animations</small>
    </header>

    <section class="todo-card">
      <TodoInput @add="addTodo" />

      <div class="controls">
        <Filters :filter="filter" @change="filter = $event" />
        <div class="right-controls">
          <button class="btn ghost" @click="clearCompleted" :disabled="!hasCompleted">
            Clear completed
          </button>
        </div>
      </div>

      <TodoList
        :todos="filteredTodos"
        @toggle="toggleTodo"
        @delete="deleteTodo"
        @update="updateTodo"
        @reorder="onReorder"
      />

      <footer class="footer">
      </footer>
    </section>

    <section class="meta">
      <Stats :total="todos.length" :completed="completedCount" />
    </section>
  </main>
</template>

<script>
import { ref, computed, watch } from 'vue'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'
import Filters from './components/Filters.vue'
import Stats from './components/Stats.vue'

const STORAGE_KEY = 'vue-todos-v1'

export default {
  components: { TodoInput, TodoList, Filters, Stats },
  setup() {
    const storageKey = STORAGE_KEY
    const raw = localStorage.getItem(storageKey)
    const todos = ref(raw ? JSON.parse(raw) : [])

    // persist
    watch(todos, (val) => {
      localStorage.setItem(storageKey, JSON.stringify(val))
    }, { deep: true })

    // operations
    const addTodo = (text) => {
      if (!text || !text.trim()) return
      todos.value.unshift({
        id: Date.now() + Math.random().toString(36).slice(2, 9),
        text: text.trim(),
        completed: false
      })
    }

    const toggleTodo = (id) => {
      const t = todos.value.find(x => x.id === id)
      if (t) t.completed = !t.completed
    }

    const deleteTodo = (id) => {
      todos.value = todos.value.filter(x => x.id !== id)
    }

    const updateTodo = (id, newText) => {
      const t = todos.value.find(x => x.id === id)
      if (t) t.text = newText.trim()
    }

    const clearCompleted = () => {
      todos.value = todos.value.filter(x => !x.completed)
    }

    const remaining = computed(() => todos.value.filter(t => !t.completed).length)
    const completedCount = computed(() => todos.value.filter(t => t.completed).length)
    const hasCompleted = computed(() => completedCount.value > 0)

    const filter = ref('all') // all | active | completed
    const filteredTodos = computed(() => {
      if (filter.value === 'active') return todos.value.filter(t => !t.completed)
      if (filter.value === 'completed') return todos.value.filter(t => t.completed)
      return todos.value
    })

    const onReorder = (newOrder) => {
      // newOrder is an array of IDs in new order
      const map = new Map(todos.value.map(t => [t.id, t]))
      todos.value = newOrder.map(id => map.get(id)).filter(Boolean)
    }

    return {
      todos,
      addTodo,
      toggleTodo,
      deleteTodo,
      updateTodo,
      remaining,
      storageKey,
      filter,
      filteredTodos,
      completedCount,
      hasCompleted,
      clearCompleted,
      onReorder
    }
  }
}
</script>
