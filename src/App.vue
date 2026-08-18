<script setup>
import { ref } from 'vue'
import StudentForm from './components/StudentForm.vue'
import StudentDisplay from './components/StudentDisplay.vue'

const studentInfo = ref({
  name: '',
  studentId: '',
  email: '',
  course: '',
  yearLevel: '',
  agreement: false,
  information: ''
})

const Submitted = (data) => {
  studentInfo.value = data
}
</script>

<template>
  <div class="app-container">
    <header class="header">
      <h1>Student Registration System</h1>
      <p>Please fill out the registration form below yoo.</p>
    </header>

    <main class="content">
      <StudentForm @student-submitted="Submitted" />

      <StudentDisplay :student-info="studentInfo" />
    </main>
  </div>
</template>

