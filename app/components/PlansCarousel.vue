<script setup>
const props = defineProps({
  plans: {
    type: Array,
    default: () => []
  },
  locale: {
    type: String,
    default: 'en'
  },
  eyebrow: {
    type: String,
    default: ''
  },
  titleHtml: {
    type: String,
    default: ''
  },
  subtitle: {
    type: String,
    default: ''
  },
  maxFeatures: {
    type: Number,
    default: 4
  }
})

const emit = defineEmits(['select-plan'])

const isEs = computed(() => props.locale === 'es')

const formatBillingCycle = (cycle) => {
  if (!cycle) return ''
  const map = {
    'every_4_weeks': isEs.value ? 'cada 4 semanas' : 'every 4 weeks',
    'one-time': isEs.value ? 'pago único' : 'one-time payment',
    'one_time': isEs.value ? 'pago único' : 'one-time payment',
    'monthly': isEs.value ? 'al mes' : 'per month',
    'annual': isEs.value ? 'al año' : 'per year'
  }
  return map[cycle] || cycle
}

const trackRef = ref(null)
const slideIndex = ref(0)
const statusMessage = ref('')
const visibleCols = ref(3)

let rafId = null
let programmaticScrollTimer = null
let isProgrammaticScroll = false

const getTargetLeftForStop = (track, idx) => {
  if (!track || !track.children.length || idx <= 0) return 0
  const slide = track.children[idx]
  if (!slide) return 0
  return Math.max(0, Math.round(slide.offsetLeft - track.children[0].offsetLeft))
}

const maxSlideIndex = computed(() => Math.max(0, props.plans.length - visibleCols.value))
const canScroll = computed(() => maxSlideIndex.value > 0)
const totalStops = computed(() => maxSlideIndex.value + 1)

const syncTrackPosition = (instant = true) => {
  const track = trackRef.value
  if (!track || !track.children.length) return
  const clamped = Math.max(0, Math.min(slideIndex.value, maxSlideIndex.value))
  slideIndex.value = clamped
  track.scrollTo({
    left: getTargetLeftForStop(track, clamped),
    behavior: instant || window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth'
  })
}

const updateVisibleCols = () => {
  if (typeof window === 'undefined') return
  const nextCols = window.innerWidth <= 640 ? 1 : window.innerWidth <= 1024 ? 2 : 3
  if (nextCols !== visibleCols.value) {
    visibleCols.value = nextCols
    nextTick(() => syncTrackPosition(true))
  }
}

onMounted(() => {
  updateVisibleCols()
  window.addEventListener('resize', updateVisibleCols)
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('resize', updateVisibleCols)
  }
  if (rafId !== null) {
    cancelAnimationFrame(rafId)
    rafId = null
  }
  if (programmaticScrollTimer !== null) {
    clearTimeout(programmaticScrollTimer)
    programmaticScrollTimer = null
  }
})

watch([maxSlideIndex, () => props.plans], () => {
  if (slideIndex.value > maxSlideIndex.value) {
    slideIndex.value = maxSlideIndex.value
    nextTick(() => syncTrackPosition(true))
  }
})

const scrollPlans = (direction) => {
  if (!canScroll.value) return
  const stops = totalStops.value
  const nextIdx = ((slideIndex.value + direction) % stops + stops) % stops
  goToStop(nextIdx)
}

const goToStop = (idx) => {
  const track = trackRef.value
  if (!track || !track.children.length) return

  const clamped = Math.max(0, Math.min(idx, maxSlideIndex.value))
  slideIndex.value = clamped
  statusMessage.value = isEs.value
    ? `Grupo de planes ${clamped + 1} de ${totalStops.value}`
    : `Plans view ${clamped + 1} of ${totalStops.value}`

  isProgrammaticScroll = true
  if (programmaticScrollTimer !== null) {
    clearTimeout(programmaticScrollTimer)
  }

  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  track.scrollTo({
    left: getTargetLeftForStop(track, clamped),
    behavior: prefersReduced ? 'auto' : 'smooth'
  })

  programmaticScrollTimer = setTimeout(() => {
    isProgrammaticScroll = false
    programmaticScrollTimer = null
  }, prefersReduced ? 50 : 550)
}

const onTrackScroll = () => {
  if (isProgrammaticScroll || !trackRef.value || rafId !== null) return
  rafId = requestAnimationFrame(() => {
    rafId = null
    const track = trackRef.value
    if (!track || !track.children.length) return

    let nearest = 0
    let minDist = Infinity
    const limit = Math.min(track.children.length - 1, maxSlideIndex.value)

    for (let idx = 0; idx <= limit; idx++) {
      const slideLeft = getTargetLeftForStop(track, idx)
      const dist = Math.abs(slideLeft - track.scrollLeft)
      if (dist < minDist) {
        minDist = dist
        nearest = idx
      }
    }

    slideIndex.value = nearest
  })
}
</script>

<template>
  <div
    class="plans-carousel-wrap"
    aria-roledescription="carousel"
    :aria-label="isEs ? 'Planes disponibles' : 'Available plans'"
  >
    <div class="other-plans-header">
      <div>
        <p v-if="eyebrow" class="section-eyebrow">{{ eyebrow }}</p>
        <h2 v-if="titleHtml" class="section-title" style="margin-bottom: 0.75rem;" v-html="titleHtml"></h2>
        <p v-if="subtitle" class="section-subtitle">{{ subtitle }}</p>
      </div>

      <div v-if="canScroll" class="other-plans-controls">
        <button
          type="button"
          class="ba-nav-btn"
          :aria-label="isEs ? 'Plan anterior' : 'Previous plan'"
          @click="scrollPlans(-1)"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="15 18 9 12 15 6"></polyline>
          </svg>
        </button>
        <button
          type="button"
          class="ba-nav-btn"
          :aria-label="isEs ? 'Siguiente plan' : 'Next plan'"
          @click="scrollPlans(1)"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="9 18 15 12 9 6"></polyline>
          </svg>
        </button>
      </div>
    </div>

    <div
      v-if="plans.length"
      ref="trackRef"
      class="other-plans-track"
      role="group"
      :aria-label="isEs ? 'Carrusel de planes' : 'Plans carousel'"
      @scroll.passive="onTrackScroll"
    >
      <div
        v-for="(plan, idx) in plans"
        :key="plan.id || idx"
        class="other-plan-slide"
        role="group"
        aria-roledescription="slide"
        :aria-label="isEs ? `${idx + 1} de ${plans.length}` : `${idx + 1} of ${plans.length}`"
      >
        <div class="pricing-card other-plan-card" :class="{ 'pricing-card--featured': plan.is_featured }">
          <div class="pricing-header">
            <span v-if="plan.is_featured" class="other-plan-pill">
              ♡ {{ isEs ? 'Más Popular' : 'Most Popular' }}
            </span>
            <h3 class="pricing-plan-name">
              {{ isEs ? (plan.name_es || plan.name_en) : plan.name_en }}
            </h3>
            <p v-if="isEs ? (plan.description_es || plan.description_en) : plan.description_en" class="pricing-description">
              {{ isEs ? (plan.description_es || plan.description_en) : plan.description_en }}
            </p>
            <div class="pricing-price" style="font-size: 1.9rem; font-weight: 700; margin-top: 0.75rem;">
              ${{ Number(plan.price).toFixed(2) }}
              <span class="pricing-currency" style="font-size: 0.9rem; font-weight: 500;">
                USD<template v-if="plan.billing_cycle"> · {{ formatBillingCycle(plan.billing_cycle) }}</template>
              </span>
            </div>
          </div>

          <ul v-if="plan.features?.length" class="pricing-features">
            <li v-for="(feat, fIdx) in (maxFeatures ? plan.features.slice(0, maxFeatures) : plan.features)" :key="fIdx">
              <span class="check">✓</span>
              {{ isEs ? (feat.feature_es || feat.feature_en) : feat.feature_en }}
            </li>
          </ul>

          <div class="other-plan-actions">
            <button
              type="button"
              class="btn btn-block btn-primary"
              @click="emit('select-plan', plan)"
            >
              {{ isEs ? 'Seleccionar plan' : 'Select plan' }}
            </button>
            <NuxtLink
              v-if="plan.slug"
              :to="`/plans/${plan.slug}`"
              class="other-plan-details-link"
            >
              {{ isEs ? 'Ver detalles del plan →' : 'View plan details →' }}
            </NuxtLink>
          </div>
        </div>
      </div>
    </div>

    <p class="visually-hidden" role="status" aria-live="polite">{{ statusMessage }}</p>

    <nav
      v-if="canScroll"
      class="ba-markers"
      :aria-label="isEs ? 'Elegir plan' : 'Choose a plan'"
    >
      <button
        v-for="stopIdx in totalStops"
        :key="`plan-marker-${stopIdx}`"
        type="button"
        class="ba-marker"
        :aria-current="slideIndex === (stopIdx - 1) ? 'true' : undefined"
        :aria-label="isEs ? `Ir a vista ${stopIdx} de ${totalStops}` : `Go to view ${stopIdx} of ${totalStops}`"
        @click="goToStop(stopIdx - 1)"
      ></button>
    </nav>
  </div>
</template>
