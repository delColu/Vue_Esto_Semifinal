<template>
  <div v-if="!notes.length">No notes yet...</div>
  <ul>
    <li
      v-for="note in notes"
      :key="note.id"
      :class="{ important: note.title.toLowerCase().includes('important') }"
    >
      <h3>{{ note.title }}</h3>
      <p>Fruit Info: {{ note.content }}</p>
      <button @click="$emit('edit', note)">Edit</button>
      <button @click="$emit('delete', note.id)">Delete</button>
    </li>
  </ul>
</template>

<script setup>
import { defineProps, defineEmits } from 'vue'
const props = defineProps(['notes'])
const emit = defineEmits(['edit', 'delete'])
</script>

<style scoped>
li {
  background: #000000;
  border-radius: 10px;
  padding: 0.8rem;
  margin-bottom: 0.5rem;
  list-style: none;
}
li.important {
  background: #ffe0e0;
  border-left: 5px solid red;
}
button {
  margin-right: 5px;
  padding: 0.4rem 0.6rem;
  border: none;
  background: #242424;
  border-radius: 5px;
}
button:hover { background: #bbb; }
</style>