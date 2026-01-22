<template>
  <div class="combo-card">
    <h4 class="combo-title">{{ title }}</h4>
    <p class="combo-description">{{ description }}</p>
    <div class="combo-tags">
      <span v-for="tag in tags" :key="tag" class="tag">{{ tag }}</span>
    </div>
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
  tags: {
    type: Array as () => string[],
    required: true,
  },
});
</script>

<style scoped>
.combo-card {
  border: 1px solid #e2e8f0;
  border-radius: 0.5rem;
  padding: 1.5rem;
}
.combo-title {
  font-size: 1.25rem;
  font-weight: 600;
}
.combo-description {
  margin-top: 0.5rem;
  color: #4a5568;
}
.combo-tags {
  margin-top: 1rem;
}
.tag {
  display: inline-block;
  background-color: #f1f5f9;
  color: #475569;
  padding: 0.25rem 0.75rem;
  border-radius: 9999px;
  font-size: 0.875rem;
  margin-right: 0.5rem;
  margin-bottom: 0.5rem;
}
</style>
