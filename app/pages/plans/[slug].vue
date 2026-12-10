<script setup>
const route = useRoute()
const { locale, setLocale } = useI18n()
const config = useRuntimeConfig()

const slug = computed(() => String(route.params.slug || ''))
const isEs = computed(() => locale.value === 'es')
const isMobileMenuOpen = ref(false)

const shouldFetchOnServer = Boolean(config.apiBaseInternal)

const { data: planResponse, pending, error } = useFetch(
  () => {
    const base = import.meta.server && config.apiBaseInternal
      ? config.apiBaseInternal
      : config.public.apiBase
    return `${base}/plans/${encodeURIComponent(slug.value)}`
  },
  {
    server: shouldFetchOnServer,
    lazy: true,
    timeout: 4000
  }
)

const plan = computed(() => planResponse.value?.data || null)
const otherPlans = computed(() => planResponse.value?.other_plans || [])

const formatBillingCycle = (cycle) => {
  if (!cycle) return ''
  const map = {
    'every_4_weeks': isEs.value ? 'cada 4 semanas' : 'every 4 weeks',
    'one-time': isEs.value ? 'pago único' : 'one-time payment',
    'monthly': isEs.value ? 'al mes' : 'per month',
    'annual': isEs.value ? 'al año' : 'per year'
  }
  return map[cycle] || cycle
}

const planTitle = computed(() => {
  if (!plan.value) return ''
  return isEs.value ? (plan.value.name_es || plan.value.name_en) : plan.value.name_en
})

const planDescription = computed(() => {
  if (!plan.value) return ''
  return isEs.value ? (plan.value.description_es || plan.value.description_en || '') : (plan.value.description_en || '')
})

const planEyebrow = computed(() => {
  if (!plan.value) return ''
  const custom = isEs.value
    ? (plan.value.landing_eyebrow_es || plan.value.landing_eyebrow_en)
    : plan.value.landing_eyebrow_en
  if (custom) return custom
  return isEs.value ? 'Programa Oficial MillyFit' : 'Official MillyFit Program'
})

const planCtaText = computed(() => {
  if (!plan.value) return isEs.value ? 'Comenzar Ahora' : 'Get Started Now'
  const custom = isEs.value
    ? (plan.value.landing_cta_text_es || plan.value.landing_cta_text_en)
    : plan.value.landing_cta_text_en
  if (custom) return custom
  return isEs.value ? 'Inscribirme Ahora' : 'Enroll Now'
})

useSeoMeta({
  title: () => planTitle.value ? `${planTitle.value} | MillyFit` : 'MillyFit Plans',
  description: () => planDescription.value || (isEs.value
    ? 'Entrenamiento, nutrición y comunidad para mujeres con Marilyn Miller.'
    : 'Women\'s strength training, nutrition coaching, and community with Marilyn Miller.'),
  ogTitle: () => planTitle.value ? `${planTitle.value} | MillyFit` : 'MillyFit Plans',
  ogDescription: () => planDescription.value,
  ogImage: () => plan.value?.landing_hero_image || '/hero.png',
  ogType: 'website'
})

// Checkout / Registration Modal State
const showSubscribeModal = ref(false)
const authModalMode = ref('register')
const showPassword = ref(false)
const subscribeError = ref('')
const isSubscribing = ref(false)
const selectedPlanForModal = ref(null)
const subscribeForm = ref({
  name: '',
  email: '',
  password: '',
  plan_id: null
})

const openCheckoutModal = (targetPlan, mode = 'register') => {
  if (!targetPlan) return
  selectedPlanForModal.value = targetPlan
  subscribeForm.value.plan_id = targetPlan.id
  authModalMode.value = mode
  showPassword.value = false
  subscribeError.value = ''
  showSubscribeModal.value = true
}

const closeSubscribeModal = () => {
  showSubscribeModal.value = false
  authModalMode.value = 'register'
  showPassword.value = false
  subscribeError.value = ''
  subscribeForm.value = { name: '', email: '', password: '', plan_id: null }
}

const handleSubscribe = async () => {
  subscribeError.value = ''
  isSubscribing.value = true

  try {
    const isLogin = authModalMode.value === 'login'
    const endpoint = isLogin ? `${config.public.apiBase}/login` : `${config.public.apiBase}/register`
    const payload = isLogin
      ? {
          email: subscribeForm.value.email,
          password: subscribeForm.value.password,
          plan_id: subscribeForm.value.plan_id
        }
      : {
          ...subscribeForm.value,
          preferred_language: locale.value
        }

    const response = await fetch(endpoint, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
      body: JSON.stringify(payload)
    })

    const data = await response.json()

    if (!response.ok) {
      if (data.errors) {
        subscribeError.value = Object.values(data.errors).flat().join(', ')
      } else {
        subscribeError.value = data.error || (isLogin ? 'Login failed' : 'Registration failed')
      }
      isSubscribing.value = false
      return
    }

    if (data.checkout_url) {
      window.location.href = data.checkout_url
    } else if (data.portal_url) {
      window.location.href = data.portal_url
    } else {
      const baseHost = config.public.apiBase.replace(/\/api\/?$/, '')
      window.location.href = `${baseHost}/member`
    }
  } catch {
    subscribeError.value = isEs.value
      ? 'Error de red. Por favor intenta de nuevo.'
      : 'Network error. Please try again.'
    isSubscribing.value = false
  }
}

// Other Plans Carousel (no autoplay, exact responsive columns + native scroll-snap + Prev/Next)
const otherTrackRef = ref(null)
const otherSlideIndex = ref(0)
const otherStatus = ref('')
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

const syncTrackPosition = (instant = true) => {
  const track = otherTrackRef.value
  if (!track || !track.children.length) return
  const clamped = Math.max(0, Math.min(otherSlideIndex.value, maxSlideIndex.value))
  otherSlideIndex.value = clamped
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

const maxSlideIndex = computed(() => Math.max(0, otherPlans.value.length - visibleCols.value))
const canScrollOtherPlans = computed(() => maxSlideIndex.value > 0)
const totalStops = computed(() => maxSlideIndex.value + 1)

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

watch(slug, () => {
  otherSlideIndex.value = 0
  nextTick(() => syncTrackPosition(true))
})

watch([maxSlideIndex, otherPlans], () => {
  if (otherSlideIndex.value > maxSlideIndex.value) {
    otherSlideIndex.value = maxSlideIndex.value
    nextTick(() => syncTrackPosition(true))
  }
})

const scrollOtherPlans = (direction) => {
  if (!canScrollOtherPlans.value) return
  const stops = totalStops.value
  const nextIdx = ((otherSlideIndex.value + direction) % stops + stops) % stops
  goToOtherPlan(nextIdx)
}

const goToOtherPlan = (idx) => {
  const track = otherTrackRef.value
  if (!track || !track.children.length) return

  const clamped = Math.max(0, Math.min(idx, maxSlideIndex.value))
  otherSlideIndex.value = clamped
  otherStatus.value = isEs.value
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

const onOtherScroll = () => {
  if (isProgrammaticScroll || !otherTrackRef.value || rafId !== null) return
  rafId = requestAnimationFrame(() => {
    rafId = null
    const track = otherTrackRef.value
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

    otherSlideIndex.value = nearest
  })
}
</script>

<template>
  <div class="plan-landing-page">
    <!-- Focused Top Navbar -->
    <nav id="navbar" class="navbar scrolled" :class="{ 'menu-open': isMobileMenuOpen }">
      <div class="nav-container">
        <NuxtLink to="/" class="nav-logo" @click="isMobileMenuOpen = false">
          <img src="/logo.svg" alt="MillyFit" class="nav-logo-img" />
        </NuxtLink>
        <button
          type="button"
          class="nav-toggle"
          :class="{ open: isMobileMenuOpen }"
          aria-label="Toggle navigation"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <span></span><span></span><span></span>
        </button>
        <ul class="nav-links" :class="{ open: isMobileMenuOpen }">
          <li v-if="plan?.features?.length">
            <a href="#plan-features" class="nav-link" @click="isMobileMenuOpen = false">
              {{ isEs ? '¿Qué incluye?' : "What's Included" }}
            </a>
          </li>
          <li v-if="plan?.faqs?.length">
            <a href="#plan-faqs" class="nav-link" @click="isMobileMenuOpen = false">FAQs</a>
          </li>
          <li v-if="otherPlans.length">
            <a href="#other-plans" class="nav-link" @click="isMobileMenuOpen = false">
              {{ isEs ? 'Otros Planes' : 'Other Plans' }}
            </a>
          </li>
          <li class="lang-switcher">
            <a href="#" @click.prevent="setLocale('en'); isMobileMenuOpen = false" :class="{ active: locale === 'en' }">EN</a>
            <span class="lang-sep">|</span>
            <a href="#" @click.prevent="setLocale('es'); isMobileMenuOpen = false" :class="{ active: locale === 'es' }">ES</a>
          </li>
          <li v-if="plan">
            <button
              type="button"
              class="nav-cta-btn"
              @click="openCheckoutModal(plan); isMobileMenuOpen = false"
            >
              {{ planCtaText }}
            </button>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Loading / Error States -->
    <main v-if="pending" class="plan-landing-state">
      <div class="container">
        <p>{{ isEs ? 'Cargando plan...' : 'Loading plan...' }}</p>
      </div>
    </main>

    <main v-else-if="error || !plan" class="plan-landing-state">
      <div class="container">
        <h1 class="section-title" style="font-size: 2.2rem;">
          {{ isEs ? 'Plan no encontrado' : 'Plan not found' }}
        </h1>
        <p class="section-subtitle" style="margin: 0 auto 1.5rem;">
          {{ isEs
            ? 'Este plan ya no está disponible o el enlace ha cambiado.'
            : 'This plan is no longer available or the link has changed.' }}
        </p>
        <NuxtLink to="/#pricing" class="btn btn-primary btn-large">
          {{ isEs ? 'Ver todos los planes' : 'View all plans' }}
        </NuxtLink>
      </div>
    </main>

    <!-- Main Plan Landing Content -->
    <main v-else>
      <!-- 1. HERO BANNER -->
      <section class="plan-hero">
        <div class="container plan-hero-grid">
          <div class="plan-hero-content">
            <span class="plan-hero-eyebrow">
              ✦ {{ planEyebrow }}
            </span>

            <h1 class="plan-hero-title">
              {{ planTitle }}
            </h1>

            <p v-if="planDescription" class="plan-hero-desc">
              {{ planDescription }}
            </p>

            <div class="plan-hero-price-box">
              <div class="plan-hero-price-row">
                <span class="plan-hero-price">${{ Number(plan.price).toFixed(2) }}</span>
                <span class="plan-hero-currency">
                  USD <span v-if="plan.billing_cycle">· {{ formatBillingCycle(plan.billing_cycle) }}</span>
                </span>
              </div>
              <p class="plan-hero-trust">
                <span>🔒 {{ isEs ? 'Pago 100% seguro con Stripe' : '100% Secure Stripe Checkout' }}</span>
                <span>·</span>
                <span>⚡ {{ isEs ? 'Acceso inmediato al portal' : 'Instant member portal access' }}</span>
              </p>
            </div>

            <div class="plan-hero-actions">
              <button
                type="button"
                class="btn btn-primary btn-large plan-hero-cta"
                @click="openCheckoutModal(plan)"
              >
                {{ planCtaText }} →
              </button>
              <a v-if="plan.features?.length" href="#plan-features" class="btn btn-secondary btn-large">
                {{ isEs ? 'Ver beneficios' : 'See what\'s included' }}
              </a>
            </div>
          </div>

          <div class="plan-hero-media">
            <div class="plan-hero-image-frame">
              <img
                :src="plan.landing_hero_image || '/hero.png'"
                :alt="planTitle"
                class="plan-hero-img"
              />
              <div v-if="plan.is_featured" class="plan-hero-floating-badge">
                ♡ {{ isEs ? 'Más Popular' : 'Most Popular' }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 2. STANDOUT FEATURES SECTION -->
      <section v-if="plan.features?.length" id="plan-features" class="plan-features-section">
        <div class="container">
          <div class="section-header">
            <p class="section-eyebrow">
              {{ isEs ? 'Todo incluido en tu plan' : 'Everything included' }}
            </p>
            <h2 class="section-title">
              <template v-if="isEs">
                Lo que obtienes con<br /><em class="script-accent">{{ planTitle }}</em>
              </template>
              <template v-else>
                What you get with<br /><em class="script-accent">{{ planTitle }}</em>
              </template>
            </h2>
          </div>

          <div class="plan-features-grid">
            <div
              v-for="(feat, fIdx) in plan.features"
              :key="fIdx"
              class="plan-feature-card"
            >
              <div class="plan-feature-badge">
                <span class="plan-feature-check" aria-hidden="true">✓</span>
                <span class="plan-feature-num">{{ String(fIdx + 1).padStart(2, '0') }}</span>
              </div>
              <p class="plan-feature-text">
                {{ isEs ? (feat.feature_es || feat.feature_en) : feat.feature_en }}
              </p>
            </div>
          </div>

          <div class="plan-features-cta-bar">
            <div class="plan-features-cta-copy">
              <strong>{{ planTitle }}</strong>
              <span>
                ${{ Number(plan.price).toFixed(2) }} USD · {{ formatBillingCycle(plan.billing_cycle) }}
              </span>
            </div>
            <button
              type="button"
              class="btn btn-primary btn-large"
              @click="openCheckoutModal(plan)"
            >
              {{ planCtaText }} →
            </button>
          </div>
        </div>
      </section>

      <!-- 3. PLAN-SPECIFIC FAQS -->
      <section v-if="plan.faqs?.length" id="plan-faqs" class="plan-faqs-section">
        <div class="container plan-faqs-container">
          <div class="section-header">
            <p class="section-eyebrow">
              {{ isEs ? 'Preguntas Frecuentes' : 'Questions & Answers' }}
            </p>
            <h2 class="section-title">
              <template v-if="isEs">
                ¿Dudas sobre<br /><em class="script-accent">este plan?</em>
              </template>
              <template v-else>
                Questions about<br /><em class="script-accent">this plan?</em>
              </template>
            </h2>
          </div>

          <div class="plan-faq-list">
            <details
              v-for="(faq, idx) in plan.faqs"
              :key="idx"
              class="plan-faq-item"
              :open="idx === 0"
            >
              <summary class="plan-faq-question">
                <span>{{ isEs ? (faq.question_es || faq.question_en) : faq.question_en }}</span>
                <span class="plan-faq-chevron" aria-hidden="true">+</span>
              </summary>
              <div class="plan-faq-answer">
                <p>{{ isEs ? (faq.answer_es || faq.answer_en) : faq.answer_en }}</p>
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- 4. OTHER PLANS CAROUSEL -->
      <section
        v-if="otherPlans.length"
        id="other-plans"
        class="other-plans-section"
        aria-roledescription="carousel"
        :aria-label="isEs ? 'Otros planes disponibles' : 'Other available plans'"
      >
        <div class="container">
          <div class="other-plans-header">
            <div>
              <p class="section-eyebrow">
                {{ isEs ? 'Otras opciones para ti' : 'More ways to train' }}
              </p>
              <h2 class="section-title" style="margin-bottom: 0;">
                <template v-if="isEs">
                  Explora <em class="script-accent">otros planes</em>
                </template>
                <template v-else>
                  Explore <em class="script-accent">other plans</em>
                </template>
              </h2>
            </div>

            <div v-if="canScrollOtherPlans" class="other-plans-controls">
              <button
                type="button"
                class="ba-nav-btn"
                :aria-label="isEs ? 'Plan anterior' : 'Previous plan'"
                @click="scrollOtherPlans(-1)"
              >
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                  <polyline points="15 18 9 12 15 6"></polyline>
                </svg>
              </button>
              <button
                type="button"
                class="ba-nav-btn"
                :aria-label="isEs ? 'Siguiente plan' : 'Next plan'"
                @click="scrollOtherPlans(1)"
              >
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                  <polyline points="9 18 15 12 9 6"></polyline>
                </svg>
              </button>
            </div>
          </div>

          <div
            ref="otherTrackRef"
            class="other-plans-track"
            role="group"
            :aria-label="isEs ? 'Carrusel de otros planes' : 'Other plans carousel'"
            @scroll.passive="onOtherScroll"
          >
            <div
              v-for="(other, idx) in otherPlans"
              :key="other.id"
              class="other-plan-slide"
              role="group"
              aria-roledescription="slide"
              :aria-label="isEs ? `${idx + 1} de ${otherPlans.length}` : `${idx + 1} of ${otherPlans.length}`"
            >
              <div class="pricing-card other-plan-card" :class="{ 'pricing-card--featured': other.is_featured }">
                <div class="pricing-header">
                  <span v-if="other.is_featured" class="other-plan-pill">
                    ♡ {{ isEs ? 'Más Popular' : 'Most Popular' }}
                  </span>
                  <h3 class="pricing-plan-name">
                    {{ isEs ? (other.name_es || other.name_en) : other.name_en }}
                  </h3>
                  <p v-if="isEs ? (other.description_es || other.description_en) : other.description_en" class="pricing-description">
                    {{ isEs ? (other.description_es || other.description_en) : other.description_en }}
                  </p>
                  <div class="pricing-price" style="font-size: 1.9rem; font-weight: 700; margin-top: 0.75rem;">
                    ${{ Number(other.price).toFixed(2) }}
                    <span class="pricing-currency" style="font-size: 0.9rem; font-weight: 500;">
                      USD · {{ formatBillingCycle(other.billing_cycle) }}
                    </span>
                  </div>
                </div>

                <ul v-if="other.features?.length" class="pricing-features">
                  <li v-for="(feat, fIdx) in other.features.slice(0, 4)" :key="fIdx">
                    <span class="check">✓</span>
                    {{ isEs ? (feat.feature_es || feat.feature_en) : feat.feature_en }}
                  </li>
                </ul>

                <div class="other-plan-actions">
                  <button
                    type="button"
                    class="btn btn-block btn-primary"
                    @click="openCheckoutModal(other)"
                  >
                    {{ isEs ? 'Seleccionar plan' : 'Select plan' }}
                  </button>
                  <NuxtLink
                    v-if="other.slug"
                    :to="`/plans/${other.slug}`"
                    class="other-plan-details-link"
                  >
                    {{ isEs ? 'Ver detalles del plan →' : 'View plan details →' }}
                  </NuxtLink>
                </div>
              </div>
            </div>
          </div>

          <p class="visually-hidden" role="status" aria-live="polite">{{ otherStatus }}</p>

          <nav
            v-if="canScrollOtherPlans"
            class="ba-markers"
            :aria-label="isEs ? 'Elegir otro plan' : 'Choose another plan'"
          >
            <button
              v-for="stopIdx in totalStops"
              :key="`other-marker-${stopIdx}`"
              type="button"
              class="ba-marker"
              :aria-current="otherSlideIndex === (stopIdx - 1) ? 'true' : undefined"
              :aria-label="isEs ? `Ir a vista ${stopIdx} de ${totalStops}` : `Go to view ${stopIdx} of ${totalStops}`"
              @click="goToOtherPlan(stopIdx - 1)"
            ></button>
          </nav>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="container">
        <div class="footer-bottom">
          <div class="footer-legal">
            <span>&copy; {{ new Date().getFullYear() }} MillyFit. {{ $t('landing.footer.rights') }}</span>
          </div>
          <div>
            <NuxtLink to="/" class="footer-privacy-link">
              {{ isEs ? '← Volver a MillyFit' : '← Back to MillyFit' }}
            </NuxtLink>
          </div>
        </div>
      </div>
    </footer>

    <!-- Streamlined Account + Stripe Checkout Modal -->
    <div v-if="showSubscribeModal" class="subscribe-modal-overlay" @click.self="closeSubscribeModal">
      <div class="subscribe-modal">
        <button type="button" class="close-btn" @click="closeSubscribeModal">&times;</button>

        <div class="auth-modal-tabs">
          <button
            type="button"
            class="auth-modal-tab"
            :class="{ active: authModalMode === 'register' }"
            @click="authModalMode = 'register'; subscribeError = ''"
          >
            {{ isEs ? 'Crear Cuenta' : 'Create Account' }}
          </button>
          <button
            type="button"
            class="auth-modal-tab"
            :class="{ active: authModalMode === 'login' }"
            @click="authModalMode = 'login'; subscribeError = ''"
          >
            {{ isEs ? 'Ya tengo cuenta' : 'I have an account' }}
          </button>
        </div>

        <template v-if="authModalMode === 'register'">
          <h3>{{ isEs ? 'Paso 1: Crea tu acceso' : 'Step 1: Create your access' }}</h3>
          <p>
            {{ isEs
              ? 'En el siguiente paso serás redirigida al pago seguro en Stripe para activar tu plan.'
              : "Next, you'll be taken straight to secure Stripe checkout to activate your plan." }}
          </p>
        </template>
        <template v-else>
          <h3>{{ isEs ? 'Inicia Sesión' : 'Welcome Back' }}</h3>
          <p>
            {{ isEs
              ? 'Ingresa con tu cuenta existente para continuar con este plan.'
              : 'Log in with your existing account to continue with this plan.' }}
          </p>
        </template>

        <form @submit.prevent="handleSubscribe" class="subscribe-form">
          <div v-if="subscribeError" class="alert alert-danger">{{ subscribeError }}</div>

          <div v-if="authModalMode === 'register'" class="form-group">
            <label>{{ isEs ? 'Nombre completo' : 'Full Name' }}</label>
            <input type="text" v-model="subscribeForm.name" required class="form-control" />
          </div>

          <div class="form-group">
            <label>{{ isEs ? 'Correo electrónico' : 'Email Address' }}</label>
            <input type="email" v-model="subscribeForm.email" required class="form-control" />
          </div>

          <div class="form-group">
            <label>{{ isEs ? 'Contraseña' : 'Password' }}</label>
            <div class="password-input-wrap">
              <input
                :type="showPassword ? 'text' : 'password'"
                v-model="subscribeForm.password"
                required
                class="form-control"
                :minlength="authModalMode === 'register' ? 8 : undefined"
              />
              <button
                type="button"
                class="password-toggle-btn"
                @click="showPassword = !showPassword"
                :aria-label="showPassword ? 'Hide password' : 'Show password'"
              >
                {{ showPassword ? (isEs ? 'Ocultar' : 'Hide') : (isEs ? 'Ver' : 'Show') }}
              </button>
            </div>
          </div>

          <button type="submit" class="btn btn-primary btn-block" :disabled="isSubscribing" style="margin-top: 1rem;">
            <template v-if="isSubscribing">
              {{ isEs ? 'Redirigiendo a Stripe...' : 'Redirecting to Stripe...' }}
            </template>
            <template v-else-if="authModalMode === 'login'">
              {{ isEs ? 'Continuar' : 'Continue' }}
            </template>
            <template v-else>
              {{ isEs ? 'Continuar al Pago en Stripe →' : 'Continue to Stripe Checkout →' }}
            </template>
          </button>
        </form>
      </div>
    </div>
  </div>
</template>
