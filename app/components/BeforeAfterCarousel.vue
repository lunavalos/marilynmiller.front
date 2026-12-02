<script setup>
const props = defineProps({
  items: {
    type: Array,
    default: () => []
  },
  locale: {
    type: String,
    default: 'en'
  }
})

const trackRef = ref(null)
const currentIndex = ref(0)
const statusMessage = ref('')
const itemsPerView = ref(1)

const isEs = computed(() => props.locale === 'es')
const maxIndex = computed(() => Math.max(0, props.items.length - itemsPerView.value))
const canScroll = computed(() => maxIndex.value > 0)
const markerCount = computed(() => maxIndex.value + 1)

const updateItemsPerView = () => {
  if (typeof window === 'undefined') return
  if (window.innerWidth >= 1024) {
    itemsPerView.value = 3
  } else if (window.innerWidth >= 768) {
    itemsPerView.value = 2
  } else {
    itemsPerView.value = 1
  }
  if (currentIndex.value > maxIndex.value) {
    currentIndex.value = maxIndex.value
  }
}

onMounted(() => {
  updateItemsPerView()
  window.addEventListener('resize', updateItemsPerView)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', updateItemsPerView)
})

const getTitle = (item) => isEs.value ? (item.title_es || item.title_en) : item.title_en
const getDescription = (item) => isEs.value ? (item.description_es || item.description_en) : item.description_en

const announceSlide = (idx) => {
  const total = markerCount.value
  statusMessage.value = isEs.value
    ? `Vista ${idx + 1} de ${total}`
    : `View ${idx + 1} of ${total}`
}

const scrollToSlide = (targetIndex) => {
  const max = maxIndex.value
  if (!props.items.length || !trackRef.value) return

  const positions = max + 1
  const wrapped = ((targetIndex % positions) + positions) % positions
  currentIndex.value = wrapped
  announceSlide(wrapped)

  const slide = trackRef.value.children[wrapped]
  if (slide) {
    trackRef.value.scrollTo({
      left: slide.offsetLeft,
      behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth'
    })
  }
}

const goPrev = () => scrollToSlide(currentIndex.value - 1)
const goNext = () => scrollToSlide(currentIndex.value + 1)

let rafId = null
const onTrackScroll = () => {
  if (!trackRef.value || rafId !== null) return
  rafId = requestAnimationFrame(() => {
    rafId = null
    const track = trackRef.value
    if (!track || !track.children.length) return

    const scrollLeft = track.scrollLeft
    let nearest = 0
    let minDistance = Infinity
    const limit = maxIndex.value

    for (let idx = 0; idx <= limit; idx++) {
      const child = track.children[idx]
      if (!child) continue
      const dist = Math.abs(child.offsetLeft - scrollLeft)
      if (dist < minDistance) {
        minDistance = dist
        nearest = idx
      }
    }

    if (nearest !== currentIndex.value) {
      currentIndex.value = nearest
      announceSlide(nearest)
    }
  })
}
</script>

<template>
  <section
    v-if="items.length"
    id="before-after"
    class="before-after-section"
    aria-roledescription="carousel"
    :aria-label="isEs ? 'Transformaciones Antes y Después' : 'Before and After Transformations'"
  >
    <div class="container">
      <div class="section-header">
        <p class="section-eyebrow">
          {{ isEs ? 'Resultados Reales' : 'Real Transformations' }}
        </p>
        <h2 class="section-title">
          <template v-if="isEs">
            Antes<br /><em class="script-accent">y Después</em>
          </template>
          <template v-else>
            Before<br /><em class="script-accent">&amp; After</em>
          </template>
        </h2>
        <p class="section-subtitle">
          {{ isEs
            ? 'Desliza la barra en cada foto para descubrir las transformaciones reales de nuestra comunidad.'
            : 'Drag the slider on each photo to see real transformations from the MillyFit community.' }}
        </p>
      </div>

      <div class="ba-carousel-shell">
        <div v-if="canScroll" class="ba-carousel-controls">
          <button
            type="button"
            class="ba-nav-btn ba-nav-btn--prev"
            :aria-label="isEs ? 'Transformación anterior' : 'Previous transformation'"
            @click="goPrev"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <polyline points="15 18 9 12 15 6"></polyline>
            </svg>
          </button>
          <button
            type="button"
            class="ba-nav-btn ba-nav-btn--next"
            :aria-label="isEs ? 'Siguiente transformación' : 'Next transformation'"
            @click="goNext"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <polyline points="9 18 15 12 9 6"></polyline>
            </svg>
          </button>
        </div>

        <div
          ref="trackRef"
          class="ba-carousel-track"
          :class="{ 'ba-carousel-track--centered': !canScroll }"
          role="group"
          :aria-label="isEs ? 'Diapositivas de transformaciones' : 'Transformation slides'"
          @scroll.passive="onTrackScroll"
        >
          <div
            v-for="(item, idx) in items"
            :key="item.id || idx"
            class="ba-slide"
            role="group"
            aria-roledescription="slide"
            :aria-label="isEs ? `${idx + 1} de ${items.length}` : `${idx + 1} of ${items.length}`"
          >
            <div class="ba-card">
              <BeforeAfterSlider
                :before-image="item.before_image"
                :after-image="item.after_image"
                :before-label="isEs ? 'Antes' : 'Before'"
                :after-label="isEs ? 'Después' : 'After'"
                :title="getTitle(item)"
              />
              <div class="ba-card-info">
                <h3 class="ba-card-title">{{ getTitle(item) }}</h3>
                <p v-if="getDescription(item)" class="ba-card-desc">
                  {{ getDescription(item) }}
                </p>
              </div>
            </div>
          </div>
        </div>

        <p class="visually-hidden" role="status" aria-live="polite">{{ statusMessage }}</p>

        <nav
          v-if="canScroll"
          class="ba-markers"
          :aria-label="isEs ? 'Elegir transformación' : 'Choose a transformation'"
        >
          <button
            v-for="idx in markerCount"
            :key="`marker-${idx}`"
            type="button"
            class="ba-marker"
            :aria-current="currentIndex === idx - 1 ? 'true' : undefined"
            :aria-label="isEs ? `Ir a vista ${idx} de ${markerCount}` : `Go to view ${idx} of ${markerCount}`"
            @click="scrollToSlide(idx - 1)"
          ></button>
        </nav>
      </div>
    </div>
  </section>
</template>
