<template>
  <div class="feature-card">
    <slot name="icon"></slot>
    <h3 class="feature-title">{{ title }}</h3>
    <p>{{ description }}</p>
  </div>
</template>

<script setup lang="ts">
defineProps({
  title: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
});
</script>

<style scoped>
.feature-card {
  text-align: center;
}
.feature-title {
  margin-top: 1rem;
  font-size: 1.25rem;
  font-weight: 600;
}
</style>
