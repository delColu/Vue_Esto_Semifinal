<template>
  <form @submit.prevent="handleSubmit" class="fruit-form">
    <input v-model="title" placeholder="Enter fruit name here" class="input"/>
    <textarea v-model="content" placeholder="Enter fruit info here" class="textarea" style="height: 100px"></textarea>
    <button type="submit" class="btn">{{ props.editingFacts ? 'Update' : 'Add' }}</button>
  </form>
</template>

<style scoped>
.fruit-form { display: flex; flex-direction: column; gap: 0.5rem; width: 100%;}
.input, .textarea { padding: 0.5rem; border: 1px solid #ccc; border-radius: 8px; width: 100%; }
.btn { padding: 0.6rem; border: none; border-radius: 8px; background: #42b883; color: white; cursor: pointer; }
.btn:hover { background: #36976d; width: 100%;}
</style>

<script setup>
import { ref, watch, defineProps, defineEmits } from 'vue'

const props = defineProps(['editingFacts'])
const emit = defineEmits(['save'])

const title = ref('')
const content = ref('')

// Load note data when editing
watch(() => props.editingFacts, (note) => {
  if (note) {
    title.value = note.title
    content.value = note.content
  } else {
    title.value = ''
    content.value = ''
  }
})

const handleSubmit = () => {
  if (!title.value.trim()) return alert('Name cannot be empty')
  emit('save', { title: title.value, content: content.value })
  title.value = ''
  content.value = ''
}
</script>