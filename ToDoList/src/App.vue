<script setup>
import { ref, computed, onMounted } from "vue"
import axios from "axios"

const API_URL = "http://localhost:3000/tasks"

const newTask = ref("")
const tasks = ref([])
const filterText = ref("")

const editingId = ref(null)
const editingText = ref("")

// Pagination
const page = ref(1)
const itemsPerPage = ref(10)
const itemsPerPageOptions = [5, 10, 50, 100, 500]

// ----------------------
// Fetch Tasks
// ----------------------
const fetchTasks = async () => {
  const res = await axios.get(API_URL)
  tasks.value = res.data
}

// ----------------------
// Add Task
// ----------------------
const addTask = async () => {
  if (newTask.value.trim() === "") return

  const res = await axios.post(API_URL, {
    text: newTask.value,
    completed: false
  })

  tasks.value.push(res.data)
  newTask.value = ""
}

// ----------------------
// Remove Task
// ----------------------
const removeTask = async (id) => {
  await axios.delete(`${ API_URL }/${ id }`)
  tasks.value = tasks.value.filter(t => t.id !== id)
}

// ----------------------
// Edit Mode
// ----------------------
const isEdit = (id) => {
  const task = tasks.value.find(t => t.id === id)
  editingId.value = id
  editingText.value = task.text
}

const saveEdit = async (id) => {
  const task = tasks.value.find(t => t.id === id)

  const res = await axios.put(`${ API_URL }/${ id }`, {
    ...task,
    text: editingText.value
  })

  const index = tasks.value.findIndex(t => t.id === id)
  tasks.value[index] = res.data

  editingId.value = null
  editingText.value = ""
}

const cancelEdit = () => {
  editingId.value = null
  editingText.value = ""
}

// ----------------------
// Toggle Completed
// ----------------------
const toggleCompleted = async (task) => {
  const res = await axios.put(`${ API_URL }/${ task.id }`, {
    ...task,
    completed: !task.completed
  })

  const index = tasks.value.findIndex(t => t.id === task.id)
  tasks.value[index] = res.data
}

// ----------------------
// Filter (min 3 chars)
// ----------------------
const filteredTasks = computed(() => {
  if (filterText.value.length < 3) return tasks.value
  return tasks.value.filter(t =>
    t.text.toLowerCase().includes(filterText.value.toLowerCase())
  )
})

// ----------------------
// Data Table Headers
// ----------------------
const headers = [
  { title: "#", key: "index", sortable: false },
  { title: "Task", key: "text" },
  { title: "Status", key: "completed" },
  { title: "Actions", key: "actions", sortable: false }
]

const totalPages = computed(() => {
  return Math.ceil(filteredTasks.value.length / itemsPerPage.value)
})

onMounted(() => {
  fetchTasks()
})
</script>
<template>
  <v-container class="mt-4">

    <h3 class="mb-4">ToDo List (Vuetify Only)</h3>

    <!-- Add Task -->
    <v-row class="mb-4" align="center">
      <v-col cols="10">
        <v-text-field
          v-model="newTask"
          label="Add Task"
          variant="outlined"
          density="comfortable"
          @keyup.enter="addTask"
        />
      </v-col>

      <v-col cols="2">
        <v-btn
          color="black"
          block
          @click="addTask"
        >
          Add
        </v-btn>
      </v-col>
    </v-row>

    <!-- Filter -->
    <v-text-field
      v-model="filterText"
      label="Filter (min 3 chars)"
      variant="outlined"
      density="comfortable"
      class="mb-4"
    />

    <!-- Data Table -->
    <v-data-table
      :headers="headers"
      :items="filteredTasks"
      v-model:page="page"
      v-model:items-per-page="itemsPerPage"
      :items-per-page-options="itemsPerPageOptions"
      item-value="id"
      class="elevation-2"
      striped
    >

      <!-- Index -->
      <template #item.index="{ index }">
        {{ (page - 1) * itemsPerPage + index + 1 }}
      </template>

      <!-- Task -->
      <template #item.text="{ item }">
        <span
          v-if="editingId !== item.id"
          :class="{ 'text-decoration-line-through text-muted': item.completed }"
          @click="toggleCompleted(item)"
          style="cursor: pointer"
        >
          {{ item.text }}
        </span>

        <v-text-field
          v-else
          v-model="editingText"
          variant="outlined"
          density="compact"
        />
      </template>

      <!-- Status -->
      <template #item.completed="{ item }">
        <v-chip
          :color="item.completed ? 'green' : 'grey'"
          text-color="white"
          size="small"
        >
          {{ item.completed ? 'Done' : 'Pending' }}
        </v-chip>
      </template>

      <!-- Actions -->
      <template #item.actions="{ item }">
        <div class="text-end">
          <template v-if="editingId !== item.id">
            <v-btn
              size="small"
              color="warning"
              class="me-2"
              @click="isEdit(item.id)"
            >
              Edit
            </v-btn>

            <v-btn
              size="small"
              color="error"
              @click="removeTask(item.id)"
            >
              Delete
            </v-btn>
          </template>

          <template v-else>
            <v-btn
              size="small"
              color="success"
              class="me-2"
              @click="saveEdit(item.id)"
            >
              Save
            </v-btn>

            <v-btn
              size="small"
              color="grey"
              @click="cancelEdit"
            >
              Cancel
            </v-btn>
          </template>
        </div>
      </template>

    </v-data-table>

    <!-- Pagination Controls -->
    <div class="d-flex justify-content-between align-items-center mt-4">

      <v-btn
        color="black"
        variant="flat"
        @click="page = Math.max(1, page - 1)"
        :disabled="page === 1"
      >
        Previous
      </v-btn>

      <span>Page {{ page }} of {{ totalPages }}</span>

      <v-btn
        color="black"
        variant="flat"
        @click="page = Math.min(totalPages, page + 1)"
        :disabled="page === totalPages"
      >
        Next
      </v-btn>

    </div>

  </v-container>
</template>

<style scoped>
.text-decoration-line-through {
  text-decoration: line-through;
}

.v-pagination .v-btn {
  background-color: black !important;
  color: white !important;
  border-radius: 6px !important;
}

.v-pagination .v-btn--disabled {
  opacity: 0.4 !important;
}

.v-data-table-footer{
  justify-content: center;
}
</style>