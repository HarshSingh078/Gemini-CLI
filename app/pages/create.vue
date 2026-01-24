<script setup lang="ts">
import { ref } from 'vue'

const foodOne = ref('')
const foodTwo = ref('')
const description = ref('')
const tagInput = ref('')
const tags = ref<string[]>([])

const handleTagInput = () => {
  if (tagInput.value.includes(',')) {
    const parts = tagInput.value.split(',')
    for (let i = 0; i < parts.length - 1; i++) {
      const newTagPart = parts[i]
      if (newTagPart) {
        const newTag = newTagPart.trim()
        if (newTag && tags.value.length < 5 && !tags.value.some(t => t.toLowerCase() === newTag.toLowerCase())) {
          tags.value.push(newTag)
        }
      }
    }
    tagInput.value = parts[parts.length - 1] ?? ''
  }
}

const removeTag = (index: number) => {
  tags.value.splice(index, 1)
}

const handleSubmit = () => {
  const lastTag = tagInput.value.trim()
  if (lastTag && tags.value.length < 5 && !tags.value.some(t => t.toLowerCase() === lastTag.toLowerCase())) {
    tags.value.push(lastTag)
  }
  tagInput.value = ''

  if (!foodOne.value || !foodTwo.value || !description.value) {
    alert('Please fill out all required fields.')
    return
  }

  const comboData = {
    foodOne: foodOne.value,
    foodTwo: foodTwo.value,
    description: description.value,
    tags: tags.value,
  }

  console.log('New Combo Data:', comboData)

  // Clear form
  foodOne.value = ''
  foodTwo.value = ''
  description.value = ''
  tags.value = []
}
</script>

<template>
  <div class="create-page">
    <h1 class="page-title">Create a New Combo</h1>
    <form @submit.prevent="handleSubmit" class="create-form">
      <div class="form-group">
        <label for="foodOne">Food One</label>
        <input
          type="text"
          id="foodOne"
          v-model="foodOne"
          required
        />
      </div>
      <div class="form-group">
        <label for="foodTwo">Food Two</label>
        <input
          type="text"
          id="foodTwo"
          v-model="foodTwo"
          required
        />
      </div>
      <div class="form-group">
        <label for="description">Description</label>
        <textarea
          id="description"
          v-model="description"
          rows="4"
          required
        ></textarea>
      </div>
      <div class="form-group">
        <label for="tags">Tags (up to 5)</label>
        <input
          type="text"
          id="tags"
          v-model="tagInput"
          @input="handleTagInput"
          placeholder="e.g. sweet, savory, crunchy"
          :disabled="tags.length >= 5"
        />
        <div class="tags-pills">
          <span v-for="(tag, index) in tags" :key="index" class="tag-pill">
            {{ tag }}
            <button type="button" @click="removeTag(index)" class="remove-tag">&times;</button>
          </span>
        </div>
        <small v-if="tags.length >= 5">Maximum 5 tags allowed.</small>
      </div>
      <button type="submit" class="btn submit-btn">Create Combo</button>
    </form>
  </div>
</template>

<style scoped>
.tags-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 8px;
}

.tag-pill {
  background-color: #eee;
  border-radius: 16px;
  padding: 4px 12px;
  display: flex;
  align-items: center;
  font-size: 0.9em;
  color: #333;
}

.remove-tag {
  background: none;
  border: none;
  color: #333;
  cursor: pointer;
  margin-left: 8px;
  font-size: 1.2em;
  padding: 0;
  line-height: 1;
}

small {
    margin-top: 4px;
    color: #555;
    font-size: 0.8em;
}
</style>
