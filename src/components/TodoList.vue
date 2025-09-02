<template>
  <transition-group name="list" tag="ul" class="todo-list" @dragover.prevent>
    <li
      v-for="todo in todos"
      :key="todo.id"
      :data-id="todo.id"
      class="todo-item"
      draggable="true"
      @dragstart="onDragStart($event, todo.id)"
      @dragend="onDragEnd"
      @drop="onDrop($event, todo.id)"
    >
      <!-- ✅ Corrected checkbox -->
      <label class="left">
        <input
          type="checkbox"
          :checked="todo.completed"
          @change="$emit('toggle', todo.id)"
        />
      </label>

      <div class="content" @dblclick="startEdit(todo)">
        <template v-if="editingId !== todo.id">
          <span :class="{ done: todo.completed }">{{ todo.text }}</span>
        </template>

        <template v-else>
          <input
            ref="editInput"
            v-model="editingText"
            @keyup.enter="confirmEdit(todo.id)"
            @keyup.esc="cancelEdit"
            @blur="confirmEdit(todo.id)"
          />
        </template>
      </div>

      <div class="actions">
        <button class="btn ghost" @click="$emit('delete', todo.id)">Delete</button>
      </div>
    </li>
  </transition-group>
</template>

<script>
import { ref, nextTick } from 'vue'

export default {
  props: ['todos'],
  emits: ['toggle', 'delete', 'update', 'reorder'],
  setup(props, { emit }) {
    const draggingId = ref(null)
    const editingId = ref(null)
    const editingText = ref('')
    const editInput = ref(null)

    const onDragStart = (e, id) => {
      draggingId.value = id
      e.dataTransfer.effectAllowed = 'move'
      try { e.dataTransfer.setData('text/plain', id) } catch(e) {}
      e.currentTarget.classList.add('dragging')
    }

    const onDragEnd = (e) => {
      e.currentTarget.classList.remove('dragging')
      draggingId.value = null
    }

    const onDrop = (e, dropId) => {
      const srcId = draggingId.value || e.dataTransfer.getData('text/plain')
      if (!srcId) return
      if (srcId === dropId) return
      const ids = props.todos.map(t => t.id)
      const from = ids.indexOf(srcId)
      const to = ids.indexOf(dropId)
      if (from === -1 || to === -1) return
      ids.splice(from, 1)
      ids.splice(to, 0, srcId)
      emit('reorder', ids)
    }

    const startEdit = (todo) => {
      editingId.value = todo.id
      editingText.value = todo.text
      nextTick(() => {
        if (editInput.value) editInput.value.focus()
      })
    }

    const confirmEdit = (id) => {
      if (editingId.value !== id) return
      const txt = editingText.value ? editingText.value.trim() : ''
      if (!txt) {
        emit('delete', id)
      } else {
        emit('update', id, txt)
      }
      editingId.value = null
      editingText.value = ''
    }

    const cancelEdit = () => {
      editingId.value = null
      editingText.value = ''
    }

    return {
      onDragStart,
      onDragEnd,
      onDrop,
      editingId,
      editingText,
      editInput,
      startEdit,
      confirmEdit,
      cancelEdit
    }
  }
}
</script>
<style scoped>  
.todo-list {
  list-style: none;
  margin: 0;
  padding: 0;
}
.todo-item {
  display: flex;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #eee;
  background: #1f0f85;
  cursor: grab;
}
.todo-item.dragging {
  opacity: 0.5;
}
.todo-item .left {
  margin-right: 10px;
}
.todo-item .content {
  flex: 1;
}
.todo-item .content .done {
  text-decoration: line-through;
  color: #f9f9f9;
}
.todo-item .content input {
  width: 100%;
  padding: 5px;
  font-size: 1em;
}
.todo-item .actions {
  margin-left: 10px;
}
.list-enter-active, .list-leave-active {
  transition: all 0.3s;
}
.list-enter-from, .list-leave-to {
  opacity: 0;
  transform: translateY(20px);
}
.list-move {
  transition: transform 0.3s;
}

</style>