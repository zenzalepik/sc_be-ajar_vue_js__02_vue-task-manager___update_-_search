<!-- D:\Github\vue-task-manager\src\App.vue -->
<script setup>
import HelloWorld from "./components/HelloWorld.vue";

import { ref, computed, watch, onMounted } from "vue";
import TaskForm from "./components/TaskForm.vue";
import TaskList from "./components/TaskList.vue";
import SearchBar from "./components/SearchBar.vue";

const tasks = ref([
  { id: 1, title: "Belajar Vue dasar" },
  { id: 2, title: "Buat komponen modular" },
]);

const keyword = ref("");
const sortBy = ref("created"); // atau 'title'

const editingTask = ref(null);

const filteredTasks = computed(() => {
  let result = tasks.value.filter((task) =>
    task.title.toLowerCase().includes(keyword.value.toLowerCase())
  );

  if (sortBy.value === "title") {
    result.sort((a, b) => a.title.localeCompare(b.title));
  } else {
    result.sort((a, b) => a.id - b.id); // id = waktu dibuat
  }

  return result;
});

function addTask(title) {
  if (editingTask.value) {
    const index = tasks.value.findIndex((t) => t.id === editingTask.value.id);
    tasks.value[index].title = title;
    editingTask.value = null;
  } else {
    tasks.value.push({ id: Date.now(), title });
  }
}

function editTask(task) {
  editingTask.value = task;
}

function deleteTask(id) {
  tasks.value = tasks.value.filter((t) => t.id !== id);
}

watch(
  tasks,
  (val) => {
    localStorage.setItem("tasks", JSON.stringify(val));
  },
  { deep: true }
);

onMounted(() => {
  const saved = localStorage.getItem("tasks");
  if (saved) {
    tasks.value = JSON.parse(saved);
  }
});
</script>

<template>
  <main>
    <h1>Task Manager</h1>
    <TaskForm :initial="editingTask?.title" @add="addTask" /><button
      v-if="editingTask"
      @click="editingTask = null"
    >
      Batal Edit
    </button>

    <hr />
    <SearchBar
      :keyword="keyword"
      :sortBy="sortBy"
      @update:keyword="keyword = $event"
      @update:sortBy="sortBy = $event"
    />

    <hr />
    <!-- <TaskList :tasks="tasks" @edit="editTask" @delete="deleteTask" /> -->
    <TaskList :tasks="filteredTasks" @edit="editTask" @delete="deleteTask" />
  </main>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}

.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
