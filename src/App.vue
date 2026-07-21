<script setup>
import { ref, computed } from "vue";

import StudentProfile from "./components/StudentProfile.vue";
import CourseList from "./components/CourseList.vue";

import studentImage from "./assets/student.jpg";

const studentName = "Juan Dela Cruz";
const program = "BS Information Technology";
const yearLevel = "3rd Year";
const course = "DC301 Web Systems";

const attendance = ref(0);

const enrolled = ref(true);

const subjects = ref([
  "Web Systems",
  "Database",
  "Networking",
  "Programming",
  "Information Assurance"
]);

function present() {
  attendance.value++;
}

function absent() {
  if (attendance.value > 0) {
    attendance.value--;
  }
}

const classification = computed(() => {
  return subjects.value.length >= 5
    ? "Regular Student"
    : "Irregular Student";
});
</script>

<template>
  <div class="container">

    <h1>Student Dashboard Application</h1>

    <img :src="studentImage" width="220" />

    <StudentProfile
      :studentName="studentName"
      :program="program"
      :yearLevel="yearLevel"
      :course="course"
    />

    <h3>
      Enrollment Status:
      <span :class="enrolled ? 'green' : 'red'">
        {{ enrolled ? "Enrolled" : "Not Enrolled" }}
      </span>
    </h3>

    <h3>Attendance: {{ attendance }}</h3>

    <button @click="present">Present</button>

    <button @click="absent">
      Absent
    </button>

    <CourseList
      :subjects="subjects"
    />

    <h3>Classification</h3>

    <p>{{ classification }}</p>

  </div>
</template>

<style>
.container{
  text-align:center;
  font-family:Arial;
}

img{
  margin:20px;
}

button{
  margin:10px;
  padding:10px 20px;
}

ul{
  display:inline-block;
  text-align:left;
}

.green{
  color:green;
  font-weight:bold;
}

.red{
  color:red;
  font-weight:bold;
}
</style>