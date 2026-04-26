<script setup>
import { computed } from 'vue'

const props = defineProps({
  pois: { type: Array, required: true },
  categories: { type: Array, required: true },
  selectedPoiId: { type: String, default: null },
})
defineEmits(['select'])

const groups = computed(() => {
  return props.categories
    .map(cat => ({
      ...cat,
      items: props.pois.filter(p => p.category === cat.id),
    }))
    .filter(g => g.items.length > 0)
})
</script>

<template>
  <div class="poi-list">
    <p v-if="pois.length === 0" class="poi-list__empty">
      Включите хотя бы одну категорию, чтобы увидеть объекты.
    </p>
    <section v-for="group in groups" :key="group.id" class="poi-group">
      <h3 class="poi-group__title" :style="{ color: group.color }">
        <span class="poi-group__glyph" :style="{ background: group.color }">{{ group.glyph }}</span>
        {{ group.label }}
      </h3>
      <ul class="poi-group__list">
        <li
          v-for="poi in group.items"
          :key="poi.id"
        >
          <button
            type="button"
            class="poi-item"
            :class="{ 'poi-item--active': poi.id === selectedPoiId }"
            :style="poi.id === selectedPoiId ? { borderLeftColor: group.color } : {}"
            @click="$emit('select', poi.id)"
          >
            <span class="poi-item__name">{{ poi.name }}</span>
            <span v-if="poi.address" class="poi-item__address">{{ poi.address }}</span>
          </button>
        </li>
      </ul>
    </section>
  </div>
</template>
