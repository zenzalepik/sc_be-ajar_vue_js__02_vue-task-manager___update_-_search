<!-- src/components/TaskList.vue -->
<template>
  <div>
    <div v-for="task in tasks" :key="task.id" class="task-item">
      <p>{{ task.title }}</p>
      <button @click="emit('edit', task)">Edit</button>
      <button @click="emit('delete', task.id)">Hapus</button>
    </div>
  </div>
</template>

<script setup>
defineProps({
  tasks: Array
})
const emit = defineEmits(['edit', 'delete'])
</script>

<style scoped>
.task-item {
  padding: 8px;
  border-bottom: 1px solid #ccc;
}
button {
  margin-right: 8px;
}
</style>
