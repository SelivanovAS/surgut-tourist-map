<script setup>
defineProps({
  categories: { type: Array, required: true },
  activeCategories: { type: Set, required: true },
  counts: { type: Object, default: () => ({}) },
})
defineEmits(['toggle'])
</script>

<template>
  <div class="category-filter" role="group" aria-label="Категории объектов">
    <button
      v-for="cat in categories"
      :key="cat.id"
      type="button"
      class="chip"
      :class="{ 'chip--active': activeCategories.has(cat.id) }"
      :style="activeCategories.has(cat.id)
        ? { background: cat.color, borderColor: cat.color, color: '#fff' }
        : { borderColor: cat.color, color: cat.color }"
      :aria-pressed="activeCategories.has(cat.id)"
      @click="$emit('toggle', cat.id)"
    >
      <span class="chip__glyph">{{ cat.glyph }}</span>
      <span class="chip__label">{{ cat.label }}</span>
      <span v-if="counts[cat.id] != null" class="chip__count">{{ counts[cat.id] }}</span>
    </button>
  </div>
</template>
