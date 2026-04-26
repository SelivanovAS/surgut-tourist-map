<script setup>
import { onMounted, onBeforeUnmount, shallowRef, watch } from 'vue'
import L from 'leaflet'
import { CATEGORIES, SURGUT_CENTER, SURGUT_ZOOM } from '../data/pois.js'

const props = defineProps({
  pois: { type: Array, required: true },
  selectedPoiId: { type: String, default: null },
})
const emit = defineEmits(['select'])

const mapEl = shallowRef(null)
let map = null
const markers = new Map()

const categoryById = Object.fromEntries(CATEGORIES.map(c => [c.id, c]))

function makeIcon(category, selected = false) {
  const cat = categoryById[category]
  return L.divIcon({
    className: 'poi-marker' + (selected ? ' poi-marker--selected' : ''),
    html: `<span class="poi-marker__pin" style="background:${cat.color}"><span class="poi-marker__glyph">${cat.glyph}</span></span>`,
    iconSize: [32, 40],
    iconAnchor: [16, 36],
    popupAnchor: [0, -34],
  })
}

function syncMarkers() {
  if (!map) return
  const seen = new Set()
  for (const poi of props.pois) {
    seen.add(poi.id)
    let marker = markers.get(poi.id)
    if (!marker) {
      marker = L.marker(poi.coords, {
        icon: makeIcon(poi.category, poi.id === props.selectedPoiId),
        title: poi.name,
      })
      marker.on('click', () => emit('select', poi.id))
      marker.addTo(map)
      markers.set(poi.id, marker)
    }
  }
  for (const [id, marker] of markers) {
    if (!seen.has(id)) {
      map.removeLayer(marker)
      markers.delete(id)
    }
  }
}

function refreshSelectionStyles() {
  for (const poi of props.pois) {
    const marker = markers.get(poi.id)
    if (!marker) continue
    marker.setIcon(makeIcon(poi.category, poi.id === props.selectedPoiId))
    if (poi.id === props.selectedPoiId) {
      marker.setZIndexOffset(1000)
    } else {
      marker.setZIndexOffset(0)
    }
  }
}

onMounted(() => {
  map = L.map(mapEl.value, {
    center: SURGUT_CENTER,
    zoom: SURGUT_ZOOM,
    zoomControl: true,
  })

  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors',
  }).addTo(map)

  syncMarkers()
})

onBeforeUnmount(() => {
  if (map) {
    map.remove()
    map = null
  }
  markers.clear()
})

watch(() => props.pois, syncMarkers, { deep: false })

watch(() => props.selectedPoiId, (id) => {
  refreshSelectionStyles()
  if (!id || !map) return
  const poi = props.pois.find(p => p.id === id)
  if (!poi) return
  map.flyTo(poi.coords, Math.max(map.getZoom(), 14), { duration: 0.7 })
})
</script>

<template>
  <div ref="mapEl" class="map-view"></div>
</template>
