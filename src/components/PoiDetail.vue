<script setup>
import { computed } from 'vue'
import { CATEGORIES } from '../data/pois.js'

const props = defineProps({
  poi: { type: Object, required: true },
})
defineEmits(['close'])

const category = computed(() => CATEGORIES.find(c => c.id === props.poi.category))
</script>

<template>
  <div class="poi-detail" :style="{ '--cat-color': category.color }">
    <div class="poi-detail__header">
      <span class="poi-detail__badge" :style="{ background: category.color }">
        {{ category.glyph }} {{ category.label }}
      </span>
      <button
        type="button"
        class="poi-detail__close"
        aria-label="Закрыть"
        @click="$emit('close')"
      >×</button>
    </div>
    <h2 class="poi-detail__title">{{ poi.name }}</h2>
    <p class="poi-detail__description">{{ poi.description }}</p>
    <dl class="poi-detail__meta">
      <template v-if="poi.address">
        <dt>Адрес</dt><dd>{{ poi.address }}</dd>
      </template>
      <template v-if="poi.hours">
        <dt>Часы работы</dt><dd>{{ poi.hours }}</dd>
      </template>
      <template v-if="poi.website">
        <dt>Сайт</dt>
        <dd>
          <a :href="poi.website" target="_blank" rel="noopener noreferrer">
            {{ poi.website.replace(/^https?:\/\//, '').replace(/\/$/, '') }}
          </a>
        </dd>
      </template>
    </dl>
  </div>
</template>
