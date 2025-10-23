<style scoped>
.container {
  max-width: 600px;
  margin: 0 auto;
  padding: 1rem;
}
</style>

<template>
  <div class="container">
    <h1>Fruit info App</h1>

    <Fruitform :editingNote="editingNote" @save="saveNote" />


    <p>Note: The first 3 entries are from an <a href="https://jsonplaceholder.typicode.com/posts?_limit=3">API</a> </p>
    <FruitList :notes="notes" @edit="editNote" @delete="deleteNote" />
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import Fruitform from '../components/Fruitform.vue'
import FruitList from '../components/Fruitlist.vue'

const notes = ref([])
const editingNote = ref(null)

// Load saved notes from local storage
onMounted(() => {
  const saved = localStorage.getItem('notes')
  if (saved) notes.value = JSON.parse(saved)
})

onMounted(async () => {
  const res = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=3')
  const data = await res.json()
  notes.value = data.map(p => ({ id: p.id, title: p.title, content: p.body }))
})

// Save to local storage whenever notes change
watch(notes, (newNotes) => {
  localStorage.setItem('notes', JSON.stringify(newNotes))
}, { deep: true })

// Create or update note
const saveNote = (note) => {
  if (editingNote.value) {
    // Update existing
    const index = notes.value.findIndex(n => n.id === editingNote.value.id)
    notes.value[index] = { ...note, id: editingNote.value.id }
    editingNote.value = null
  } else {
    // Create new
    notes.value.push({ ...note, id: Date.now() })
  }
}

// Delete note
const deleteNote = (id) => {
  if (confirm(
  "Are you sure?"))
  notes.value = notes.value.filter(n => n.id !== id)
}

// Edit note
const editNote = (note) => {
  editingNote.value = { ...note }
}
</script>

