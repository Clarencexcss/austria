<template>
  <header class="header">
    <nav>
      <router-link to="/" class="nav-link">Home</router-link>
      <router-link to="/students" class="nav-link">Students</router-link>
    </nav>
  </header>
</template>

<script setup>
// No props or state needed for this simple header
</script>

<style scoped>
.header {
  background-color: #2c3e50;
  padding: 1rem;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

nav {
  display: flex;
  gap: 2rem;
  justify-content: center;
}

.nav-link {
  color: white;
  text-decoration: none;
  font-weight: bold;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: background-color 0.3s;
}

.nav-link:hover {
  background-color: #34495e;
}

.nav-link.router-link-active {
  background-color: #42b883;
}
</style>
