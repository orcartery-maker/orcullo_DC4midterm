<script setup>
import { computed } from 'vue'

const props = defineProps({
  studentInfo: {
    type: Object,
    required: true
  }
})

const hasStudentData = computed(() => {
  return props.studentInfo.name !== ''
})
</script>

<template>
  <section class="display-container">
    <h2>Student Information</h2>

    <div v-if="hasStudentData" class="student-card">
      <div class="info-row">
        <span class="label">Student Name:</span>
        <span>{{ props.studentInfo.name }}</span>
      </div>

      <div class="info-row">
        <span class="label">Student ID:</span>
        <span>{{ props.studentInfo.studentId }}</span>
      </div>

      <div class="info-row">
        <span class="label">Email:</span>
        <span>{{ props.studentInfo.email }}</span>
      </div>

      <div class="info-row">
        <span class="label">Course:</span>
        <span>{{ props.studentInfo.course }}</span>
      </div>

      <div class="info-row">
        <span class="label">Year Level:</span>
        <span>{{ props.studentInfo.yearLevel }}</span>
      </div>

      <div class="info-row">
        <span class="label">Agreement:</span>
        <span>
          {{ props.studentInfo.agreement ? 'Confirmed' : 'Not Confirmed' }}
        </span>
      </div>

      <div class="info-section">
        <span class="label">Student Information:</span>
        <p>{{ props.studentInfo.information }}</p>
      </div>
    </div>

    <div v-else class="empty-message">
      <p>No student registration has been submitted yet.</p>
    </div>
  </section>
</template>

