<template>
  <div>
    <h2>Student Profile</h2>

    <p><strong>Student Name:</strong> {{ studentName }}</p>
    <p><strong>Program:</strong> {{ program }}</p>
    <p><strong>Year Level:</strong> {{ yearLevel }}</p>
    <p><strong>Course:</strong> {{ course }}</p>
  </div>
</template>

<script setup>
defineProps({
  studentName: String,
  program: String,
  yearLevel: String,
  course: String
})
</script>