<script setup>
import { computed, ref, reactive } from 'vue'
import MapView from './components/MapView.vue'
import CategoryFilter from './components/CategoryFilter.vue'
import PoiList from './components/PoiList.vue'
import PoiDetail from './components/PoiDetail.vue'
import { CATEGORIES, POIS } from './data/pois.js'

const activeCategories = reactive(new Set(CATEGORIES.map(c => c.id)))
const selectedPoiId = ref(null)
const sidebarOpen = ref(false)

const visiblePois = computed(() =>
  POIS.filter(p => activeCategories.has(p.category))
)

const selectedPoi = computed(() =>
  POIS.find(p => p.id === selectedPoiId.value) || null
)

const counts = computed(() => {
  const totals = {}
  for (const cat of CATEGORIES) totals[cat.id] = 0
  for (const poi of POIS) totals[poi.category]++
  return totals
})

function toggleCategory(id) {
  if (activeCategories.has(id)) {
    activeCategories.delete(id)
    if (selectedPoi.value?.category === id) selectedPoiId.value = null
  } else {
    activeCategories.add(id)
  }
}

function selectPoi(id) {
  selectedPoiId.value = id
  sidebarOpen.value = false
}

function closeDetail() {
  selectedPoiId.value = null
}
</script>

<template>
  <div class="app">
    <header class="app__header">
      <div class="app__brand">
        <span class="app__logo">⌖</span>
        <div>
          <h1 class="app__title">Карта Сургута</h1>
          <p class="app__subtitle">Туристический гид по достопримечательностям ХМАО-Югры</p>
        </div>
      </div>
      <button
        type="button"
        class="app__sidebar-toggle"
        :aria-expanded="sidebarOpen"
        aria-controls="sidebar"
        @click="sidebarOpen = !sidebarOpen"
      >
        {{ sidebarOpen ? 'Карта' : 'Список' }}
      </button>
    </header>

    <main class="app__main">
      <aside
        id="sidebar"
        class="app__sidebar"
        :class="{ 'app__sidebar--open': sidebarOpen }"
      >
        <CategoryFilter
          :categories="CATEGORIES"
          :active-categories="activeCategories"
          :counts="counts"
          @toggle="toggleCategory"
        />
        <PoiList
          :pois="visiblePois"
          :categories="CATEGORIES"
          :selected-poi-id="selectedPoiId"
          @select="selectPoi"
        />
        <p class="app__hint">Нажмите на объект, чтобы посмотреть его на карте.</p>
      </aside>

      <section class="app__map">
        <MapView
          :pois="visiblePois"
          :selected-poi-id="selectedPoiId"
          @select="selectPoi"
        />

        <Transition name="sheet">
          <PoiDetail
            v-if="selectedPoi"
            :key="selectedPoi.id"
            :poi="selectedPoi"
            class="app__detail"
            @close="closeDetail"
          />
        </Transition>
      </section>
    </main>
  </div>
</template>
