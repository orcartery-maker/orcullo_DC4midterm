<script setup>
import { ref } from 'vue'

const studentName = ref('')
const studentId = ref('')
const email = ref('')
const course = ref('')
const yearLevel = ref('')
const agreement = ref(false)
const information = ref('')

const emit = defineEmits(['student-submitted'])

const submitForm = () => {
  const studentData = {
    name: studentName.value,
    studentId: studentId.value,
    email: email.value,
    course: course.value,
    yearLevel: yearLevel.value,
    agreement: agreement.value,
    information: information.value
  }

  emit('student-submitted', studentData)
}
</script>

<template>
  <section class="form-container">
    <h2>Student Registration Form</h2>

    <form @submit.prevent="submitForm">
      <div class="form-group">
        <label for="studentName">Student Name</label>
        <input
          id="studentName"
          v-model="studentName"
          type="text"
          placeholder="Enter your full name"
          required
        />
      </div>

      <div class="form-group">
        <label for="studentId">Student ID</label>
        <input
          id="studentId"
          v-model="studentId"
          type="text"
          placeholder="Enter your student ID"
          required
        />
      </div>

      <div class="form-group">
        <label for="email">Email</label>
        <input
          id="email"
          v-model="email"
          type="email"
          placeholder="Enter your email"
          required
        />
      </div>

      <div class="form-group">
        <label for="course">Course</label>
        <select id="course" v-model="course" required>
          <option value="" disabled>Select your course</option>
          <option value="BSIT">BSIT</option>
          <option value="BSCS">BSCS</option>
          <option value="BSIS">BSIS</option>
        </select>
      </div>

      <div class="form-group">
        <label>Year Level</label>

        <div class="radio-group">
          <label>
            <input
              v-model="yearLevel"
              type="radio"
              value="1st Year"
              required
            />
            1st Year
          </label>

          <label>
            <input
              v-model="yearLevel"
              type="radio"
              value="2nd Year"
            />
            2nd Year
          </label>

          <label>
            <input
              v-model="yearLevel"
              type="radio"
              value="3rd Year"
            />
            3rd Year
          </label>

          <label>
            <input
              v-model="yearLevel"
              type="radio"
              value="4th Year"
            />
            4th Year
          </label>
        </div>
      </div>

      <div class="form-group checkbox-group">
        <label>
          <input
            v-model="agreement"
            type="checkbox"
            required
          />
          I confirm that the information provided is correct.
        </label>
      </div>

      <div class="form-group">
        <label for="information">Student Information</label>
        <textarea
          id="information"
          v-model="information"
          rows="5"
          placeholder="Enter additional student information"
          required
        ></textarea>
      </div>

      <button type="submit">
        Submit Registration
      </button>
    </form>
  </section>
</template>

