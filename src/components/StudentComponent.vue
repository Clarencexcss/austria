<template>
  <div class="student-card">
    <h3>{{ student.name }}</h3>
    <p><strong>Course:</strong> {{ student.course }}</p>
    <p><strong>Year:</strong> {{ student.year }}</p>
    <button @click="toggleDetails" class="btn">{{ showDetails ? 'Hide Details' : 'Show Details' }}</button>
    <div v-if="showDetails" class="details">
      <p><strong>ID:</strong> {{ student.id }}</p>
      <p>This is additional information about the student.</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Props
defineProps({
  student: {
    type: Object,
    required: true
  }
})

// State
const showDetails = ref(false)

// Event handler
const toggleDetails = () => {
  showDetails.value = !showDetails.value
}
</script>

<style scoped>
.student-card {
  background: linear-gradient(135deg, #ffffff 0%, #f8f9fa 100%);
  border-radius: 15px;
  padding: 1.5rem;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  border: 1px solid rgba(255, 255, 255, 0.2);
  position: relative;
  overflow: hidden;
}

.student-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #667eea, #764ba2);
}

.student-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.15);
}

h3 {
  margin-top: 0;
  color: #2c3e50;
  font-size: 1.4rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
}

p {
  margin: 0.5rem 0;
  color: #666;
  font-size: 1rem;
}

.btn {
  padding: 0.6rem 1.2rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  margin-top: 1rem;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.3);
  position: relative;
  overflow: hidden;
}

.btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.5s;
}

.btn:hover::before {
  left: 100%;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.details {
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 2px solid #e9ecef;
  background: rgba(248, 249, 250, 0.5);
  border-radius: 10px;
  padding: 1rem;
}

.details p {
  margin: 0.5rem 0;
  font-size: 0.9rem;
}
</style>
