<template>
  <div>
    <h3>Subjects</h3>

    <ul>
      <li v-for="subject in subjects" :key="subject">
        {{ subject }}
      </li>
    </ul>
  </div>
</template>

<script setup>
defineProps({
  subjects: Array
})
</script>