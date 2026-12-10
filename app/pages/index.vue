<script setup>
import { nextTick, onMounted, watch } from 'vue'

const { locale, setLocale } = useI18n()

const config = useRuntimeConfig()
const { data: websiteContent } = useFetch(`${config.public.apiBase}/content`, {
  server: false,
  lazy: true
})
const { data: latestBlogResponse } = useFetch(`${config.public.apiBase}/blog?limit=3`, {
  server: false,
  lazy: true
})
const latestBlogPosts = computed(() => latestBlogResponse.value?.data || [])
const formatBlogCategory = (category) => {
  const isEs = locale.value === 'es'
  const map = {
    recipes: isEs ? 'Recetas' : 'Recipes',
    nutrition: isEs ? 'Nutrición' : 'Nutrition',
    fitness: isEs ? 'Ejercicio' : 'Fitness',
    wellness: isEs ? 'Bienestar' : 'Wellness'
  }
  return map[category] || category
}

// Subscribe & Login Modal State
const showSubscribeModal = ref(false)
const authModalMode = ref('register') // 'register' | 'login'
const showPassword = ref(false)
const showPrivacyModal = ref(false)
const isMobileMenuOpen = ref(false)
const finalCtaVideo = ref(null)

const instagramUrl = 'https://www.instagram.com/millyfit_jax?fqnt=OXNxcXM4cTY4eXFu&utm_source=qr'

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

const handleSelectLocale = (code) => {
  setLocale(code)
  closeMobileMenu()
}

const handleFinalCtaVideoEnded = (event) => {
  const video = event?.target || finalCtaVideo.value
  if (!video) return
  video.muted = true
  video.currentTime = 0
  video.play().catch(() => {})
}
const certifications = [
  {
    id: 'nasm-ptc',
    name_en: 'Personal Trainer Certificate (PTC)',
    name_es: 'Certificado de Entrenadora Personal (PTC)',
    issuer: 'NASM',
    badgeUrl: '/badges/nasm-ptc.png',
    verifyUrl: 'https://credentials.nasm.org/1d66045a-a07e-4f36-b356-ca6d4fe16f22#acc.MtfrmPvs'
  },
  {
    id: 'nasm-wfs',
    name_en: "Women's Fitness Specialist (WFS)",
    name_es: 'Especialista en Fitness Femenino (WFS)',
    issuer: 'NASM',
    badgeUrl: '/badges/nasm-wfs.png',
    verifyUrl: 'https://credentials.nasm.org/3ec96f89-e74c-4636-982f-a9b4fdf397a4#acc.bsSdyCz5'
  },
  {
    id: 'nasm-cnc',
    name_en: 'Certified Nutrition Coach (CNC)',
    name_es: 'Coach de Nutrición Certificada (CNC)',
    issuer: 'NASM',
    badgeUrl: '/badges/nasm-cnc.png',
    verifyUrl: 'https://credentials.nasm.org/9a783e36-3561-43a1-803e-900ba855270b#acc.D4JUkFcZ'
  },
  {
    id: 'nasm-cwc',
    name_en: 'Certified Wellness Coach (CWC)',
    name_es: 'Coach de Bienestar Certificada (CWC)',
    issuer: 'NASM',
    badgeUrl: '/badges/nasm-cwc.png',
    verifyUrl: 'https://credentials.nasm.org/ad47521f-f5fe-4b24-b9ba-0d61a8689e30#acc.76FRzU2n'
  }
]
const subscribeForm = ref({
  name: '',
  email: '',
  password: '',
  plan_id: null
})
const subscribeError = ref('')
const isSubscribing = ref(false)

const openSubscribeModal = (planId, mode = 'register') => {
  subscribeForm.value.plan_id = planId
  authModalMode.value = mode
  showPassword.value = false
  subscribeError.value = ''
  showSubscribeModal.value = true
}

const switchAuthModalMode = (mode) => {
  authModalMode.value = mode
  showPassword.value = false
  subscribeError.value = ''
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
    
    // Redirect to Stripe checkout if pending payment, or to Member Portal if already active
    if (data.checkout_url) {
      window.location.href = data.checkout_url
    } else if (data.portal_url) {
      window.location.href = data.portal_url
    } else {
      const baseHost = config.public.apiBase.replace(/\/api\/?$/, '')
      window.location.href = `${baseHost}/member`
    }
  } catch (err) {
    subscribeError.value = locale.value === 'es'
      ? 'Error de red. Por favor intenta de nuevo.'
      : 'Network error. Please try again.'
    isSubscribing.value = false
  }
}

onMounted(() => {
  const initInteractiveSections = () => {
    // Reveal animations
    const revealElements = document.querySelectorAll('.reveal-up, .reveal-left, .reveal-right')
    const revealObserver = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible')
        }
      })
    }, { threshold: 0.1 })
    revealElements.forEach(el => revealObserver.observe(el))

    // FAQ accordion
    const faqQuestions = document.querySelectorAll('.faq-question')
    faqQuestions.forEach(btn => {
      if (btn.dataset.bound === 'true') return
      btn.dataset.bound = 'true'
      btn.addEventListener('click', () => {
        const isExpanded = btn.getAttribute('aria-expanded') === 'true'
        faqQuestions.forEach(otherBtn => {
          if (otherBtn !== btn) {
            otherBtn.setAttribute('aria-expanded', 'false')
            const otherAnswer = otherBtn.nextElementSibling
            if (otherAnswer) otherAnswer.style.maxHeight = null
          }
        })
        btn.setAttribute('aria-expanded', !isExpanded)
        const answer = btn.nextElementSibling
        if (answer) {
          if (!isExpanded) {
            answer.style.maxHeight = answer.scrollHeight + 'px'
          } else {
            answer.style.maxHeight = null
          }
        }
      })
    })

    // Stat Counter Animation
    const stats = document.querySelectorAll('.stat-number')
    let animatedStats = false
    const statsObserver = new IntersectionObserver((entries) => {
      if (entries[0]?.isIntersecting && !animatedStats) {
        animatedStats = true
        stats.forEach(stat => {
          const target = parseInt(stat.getAttribute('data-target')) || 0
          const duration = 2000
          const step = target / (duration / 16)
          let current = 0
          const updateCounter = () => {
            current += step
            if (current < target) {
              stat.innerText = Math.ceil(current)
              requestAnimationFrame(updateCounter)
            } else {
              stat.innerText = target
            }
          }
          updateCounter()
        })
      }
    }, { threshold: 0.5 })
    const statsStrip = document.querySelector('.hero-stats-row')
    if (statsStrip) {
      statsObserver.observe(statsStrip)
    }
  }

  initInteractiveSections()
  watch(websiteContent, async () => {
    await nextTick()
    initInteractiveSections()
  })

  // Navbar scroll effect
  const navbar = document.getElementById('navbar')
  window.addEventListener('scroll', () => {
    if (window.scrollY > 50) {
      navbar.classList.add('scrolled')
    } else {
      navbar.classList.remove('scrolled')
    }
  })

  // Ensure CTA background video keeps looping reliably on mobile (especially iOS Safari/WebKit)
  const video = finalCtaVideo.value
  if (video) {
    video.muted = true
    video.defaultMuted = true
    video.loop = true
    video.playsInline = true

    const ensureVideoPlaying = () => {
      video.muted = true
      if (video.paused || video.ended) {
        if (video.ended) {
          video.currentTime = 0
        }
        video.play().catch(() => {})
      }
    }

    ensureVideoPlaying()

    const videoObserver = new IntersectionObserver((entries) => {
      if (entries[0]?.isIntersecting) {
        ensureVideoPlaying()
      }
    }, { threshold: 0.1 })
    videoObserver.observe(video)

    document.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'visible') {
        ensureVideoPlaying()
      }
    })
  }
})
</script>

<template>
  <div>
    <!-- ═══════════════════════════════════════════
         NAVIGATION
    ═══════════════════════════════════════════ -->
    <nav id="navbar" class="navbar" :class="{ 'menu-open': isMobileMenuOpen }">
      <div class="nav-container">
        <a href="#home" class="nav-logo" id="nav-logo-link" @click="closeMobileMenu">
          <img src="/logo.svg" alt="MillyFit" class="nav-logo-img" />
        </a>
        <button
          type="button"
          class="nav-toggle"
          :class="{ open: isMobileMenuOpen }"
          id="nav-toggle"
          aria-label="Toggle navigation"
          :aria-expanded="isMobileMenuOpen ? 'true' : 'false'"
          @click="toggleMobileMenu"
        >
          <span></span><span></span><span></span>
        </button>
        <ul class="nav-links" :class="{ open: isMobileMenuOpen }" id="nav-links">
          <li><a href="#about" class="nav-link" @click="closeMobileMenu">{{ $t('landing.nav.story') }}</a></li>
          <li><a href="#what-inside" class="nav-link" @click="closeMobileMenu">{{ $t('landing.nav.inside') }}</a></li>
          <li><a href="#pricing" class="nav-link" @click="closeMobileMenu">{{ $t('landing.nav.join') }}</a></li>
          <li><a href="#testimonials" class="nav-link" @click="closeMobileMenu">{{ $t('landing.nav.community') }}</a></li>
          <li><NuxtLink to="/blog" class="nav-link" @click="closeMobileMenu">Blog</NuxtLink></li>
          <li class="lang-switcher">
            <a href="#" @click.prevent="handleSelectLocale('en')" :class="{ active: locale === 'en' }">EN</a>
            <span class="lang-sep">|</span>
            <a href="#" @click.prevent="handleSelectLocale('es')" :class="{ active: locale === 'es' }">ES</a>
          </li>
          <li><a href="#pricing" class="nav-cta-btn" @click="closeMobileMenu">{{ $t('landing.nav.get_started') }}</a></li>
        </ul>
      </div>
    </nav>

    <!-- ═══════════════════════════════════════════
         HERO
    ═══════════════════════════════════════════ -->
    <section id="home" class="hero">
      <div class="container hero-container">
        <div class="hero-content">
          <p class="hero-eyebrow reveal-up" v-html="(locale === 'es' ? (websiteContent?.hero?.eyebrow_es || websiteContent?.hero?.eyebrow) : websiteContent?.hero?.eyebrow) || $t('landing.hero.eyebrow')"></p>
          <h1 class="hero-title reveal-up" style="--delay: 0.1s">
            <template v-if="locale === 'es' ? (websiteContent?.hero?.title_es || websiteContent?.hero?.title || websiteContent?.hero?.title_script_es || websiteContent?.hero?.title_script) : (websiteContent?.hero?.title || websiteContent?.hero?.title_script)">
              <span v-html="locale === 'es' ? (websiteContent.hero.title_es || websiteContent.hero.title || '') : (websiteContent.hero.title || '')"></span>
              <template v-if="locale === 'es' ? (websiteContent?.hero?.title_script_es || websiteContent?.hero?.title_script) : websiteContent?.hero?.title_script">
                <br />
                <span class="hero-title-script" v-html="locale === 'es' ? (websiteContent.hero.title_script_es || websiteContent.hero.title_script) : websiteContent.hero.title_script"></span>
              </template>
            </template>
            <template v-else>
              <span v-html="$t('landing.hero.title_1')"></span><br />
              <span class="hero-title-script" v-html="$t('landing.hero.title_script')"></span>
            </template>
          </h1>
          <p class="hero-subtitle reveal-up" style="--delay: 0.2s" v-html="(locale === 'es' ? (websiteContent?.hero?.subtitle_es || websiteContent?.hero?.subtitle) : websiteContent?.hero?.subtitle) || $t('landing.hero.subtitle')"></p>
          <div class="hero-actions reveal-up" style="--delay: 0.3s">
            <a href="#pricing" class="btn btn-primary btn-large" id="hero-cta-btn">{{ $t('landing.hero.btn_start') }}</a>
            <a href="#about" class="btn btn-secondary btn-large" id="hero-learn-btn">{{ $t('landing.hero.btn_story') }}</a>
          </div>
        </div>
        <div class="hero-media reveal-left">
          <img :src="websiteContent?.hero?.image || '/hero.png'" alt="Marilyn Miller fitness coaching" class="hero-img" />
          <div class="hero-pill">
            <span class="pill-icon">♡</span> {{ (locale === 'es' ? (websiteContent?.hero?.pill_text_es || websiteContent?.hero?.pill_text) : websiteContent?.hero?.pill_text) || 'CORE & PELVIC FLOOR SAFE' }}
          </div>
        </div>
      </div>
      
      <div class="container hero-stats-container">
        <div class="hero-stats-row reveal-up" style="--delay: 0.4s" v-if="websiteContent?.stats?.length">
          <template v-for="(stat, index) in websiteContent.stats" :key="index">
            <div class="hero-stat">
              <div class="stat-value">
                <span class="stat-number" :data-target="parseInt(stat.value) || 0">0</span><span class="stat-plus">{{ stat.value.replace(/[0-9]/g, '') }}</span>
              </div>
              <span class="stat-label">{{ locale === 'es' ? stat.label_es : stat.label_en }}</span>
            </div>
          </template>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         ABOUT / MY STORY
    ═══════════════════════════════════════════ -->
    <section id="about" class="about">
      <div class="container">
        <div class="section-header reveal-up">
          <p class="section-eyebrow">
            {{ (locale === 'es' ? (websiteContent?.about?.eyebrow_es || websiteContent?.about?.eyebrow) : websiteContent?.about?.eyebrow) || $t('landing.about.eyebrow') }}
          </p>
          <h2 class="section-title">
            <template v-if="locale === 'es' ? (websiteContent?.about?.title_es || websiteContent?.about?.title || websiteContent?.about?.title_accent_es || websiteContent?.about?.title_accent) : (websiteContent?.about?.title || websiteContent?.about?.title_accent)">
              <span v-html="locale === 'es' ? (websiteContent.about.title_es || websiteContent.about.title || '') : (websiteContent.about.title || '')"></span>
              <template v-if="locale === 'es' ? (websiteContent?.about?.title_accent_es || websiteContent?.about?.title_accent) : websiteContent?.about?.title_accent">
                <br /><em class="script-accent" v-html="locale === 'es' ? (websiteContent.about.title_accent_es || websiteContent.about.title_accent) : websiteContent.about.title_accent"></em>
              </template>
            </template>
            <template v-else>
              <span v-html="$t('landing.about.title')"></span>
            </template>
          </h2>
        </div>

        <div class="about-grid">
          <div class="about-image-col reveal-left" id="about-image-col">
            <div class="about-image-wrap">
              <img :src="websiteContent?.about?.image || '/millyfit-profile-pic.webp'" alt="Marilyn Miller — Fitness & Nutrition Coach" class="about-img" />
              <div class="about-image-accent"></div>
              <div class="hero-pill" style="bottom: -20px; box-shadow: var(--shadow-sm);">
                <span class="pill-icon" style="font-size: 1rem; color: var(--rose);">♡</span>
                <div style="display: flex; flex-direction: column; line-height: 1.2;">
                  <span style="font-size: 0.65rem; color: var(--rose); letter-spacing: 0.1em;">
                    {{ (locale === 'es' ? (websiteContent?.about?.badge_label_es || websiteContent?.about?.badge_label) : websiteContent?.about?.badge_label) || 'FOUNDER OF MILLYFIT' }}
                  </span>
                  <span style="font-size: 0.75rem;">
                    {{ (locale === 'es' ? (websiteContent?.about?.badge_name_es || websiteContent?.about?.badge_name) : websiteContent?.about?.badge_name) || 'Marilyn Miller, B.S., Specialist' }}
                  </span>
                </div>
              </div>
            </div>
          </div>
          <div class="about-content-col reveal-right" id="about-content-col">
            <p class="about-text">
              {{ (locale === 'es' ? (websiteContent?.about?.p1_es || websiteContent?.about?.p1) : websiteContent?.about?.p1) || $t('landing.about.p1') }}
            </p>
            <p class="about-text">
              {{ (locale === 'es' ? (websiteContent?.about?.p2_es || websiteContent?.about?.p2) : websiteContent?.about?.p2) || $t('landing.about.p2') }}
            </p>
            <p class="about-text">
              {{ (locale === 'es' ? (websiteContent?.about?.p3_es || websiteContent?.about?.p3) : websiteContent?.about?.p3) || $t('landing.about.p3') }}
            </p>
            <p class="about-text about-highlight">
              <em>{{ (locale === 'es' ? (websiteContent?.about?.quote_es || websiteContent?.about?.quote) : websiteContent?.about?.quote) || $t('landing.about.quote') }}</em>
            </p>
            <p class="about-text">
              {{ (locale === 'es' ? (websiteContent?.about?.p4_es || websiteContent?.about?.p4) : websiteContent?.about?.p4) || $t('landing.about.p4') }}
            </p>
          </div>
        </div>

        <!-- Full-width row: Official Verified Badges & CTA -->
        <div class="about-bottom-row reveal-up">
          <div class="verified-badges" id="verified-badges">
            <a
              v-for="cert in certifications"
              :key="cert.id"
              :href="cert.verifyUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="verified-badge-card"
              :title="locale === 'es' ? 'Verificar credencial oficial en NASM' : 'Verify official credential on NASM'"
            >
              <img :src="cert.badgeUrl" :alt="locale === 'es' ? cert.name_es : cert.name_en" class="verified-badge-img" />
              <div class="verified-badge-info">
                <span class="verified-badge-tag">
                  <span class="verified-dot"></span>
                  {{ locale === 'es' ? 'Verificado · NASM' : 'Verified · NASM' }}
                </span>
                <strong class="verified-badge-title">{{ locale === 'es' ? cert.name_es : cert.name_en }}</strong>
                <span class="verified-badge-verify">
                  {{ locale === 'es' ? 'Ver credencial' : 'View credential' }} ↗
                </span>
              </div>
            </a>
          </div>
          <div class="about-cta-wrap">
            <a href="#pricing" class="btn btn-primary btn-large" id="about-cta-btn">
              {{ (locale === 'es' ? (websiteContent?.about?.btn_es || websiteContent?.about?.btn) : websiteContent?.about?.btn) || $t('landing.about.btn') }}
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         WHAT'S INSIDE
    ═══════════════════════════════════════════ -->
    <section id="what-inside" class="features">
      <div class="container">
        <div class="section-header reveal-up">
          <p class="section-eyebrow">{{ $t('landing.features.eyebrow') }}</p>
          <h2 class="section-title" v-html="$t('landing.features.title')"></h2>
          <p class="section-subtitle">{{ $t('landing.features.subtitle') }}</p>
        </div>

        <div class="features-grid">
          <div class="feature-card reveal-up" id="feature-strength" style="--delay: 0s">
            <div class="feature-icon-wrap" style="--icon-color: #D88EA2;">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path stroke-linecap="round" stroke-linejoin="round" d="M6.75 7.5l3 2.25-3 2.25m4.5 0h3m-9 8.25h13.5A2.25 2.25 0 0021 18V6a2.25 2.25 0 00-2.25-2.25H5.25A2.25 2.25 0 003 6v12a2.25 2.25 0 002.25 2.25z"/></svg>
            </div>
            <h3 class="feature-title">{{ $t('landing.features.f1_title') }}</h3>
            <p class="feature-text">{{ $t('landing.features.f1_text') }}</p>
          </div>
          <div class="feature-card reveal-up" id="feature-nutrition" style="--delay: 0.1s">
            <div class="feature-icon-wrap" style="--icon-color: #56CBBF;">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8.25v-1.5m0 1.5c-1.355 0-2.697.056-4.024.166C6.845 8.51 6 9.473 6 10.608v2.513m6-4.871c1.355 0 2.697.056 4.024.166C17.155 8.51 18 9.473 18 10.608v2.513M15 8.25v-1.5m-6 1.5V6.75m0 3v1.5M3 18.75V7.5a2.25 2.25 0 012.25-2.25h13.5A2.25 2.25 0 0121 7.5v11.25m-18 0A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75m-18 0v-7.5A2.25 2.25 0 015.25 9h13.5A2.25 2.25 0 0121 11.25v7.5"/></svg>
            </div>
            <h3 class="feature-title">{{ $t('landing.features.f2_title') }}</h3>
            <p class="feature-text">{{ $t('landing.features.f2_text') }}</p>
          </div>
          <div class="feature-card reveal-up" id="feature-community" style="--delay: 0.2s">
            <div class="feature-icon-wrap" style="--icon-color: #D88EA2;">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path stroke-linecap="round" stroke-linejoin="round" d="M18 18.72a9.094 9.094 0 003.741-.479 3 3 0 00-4.682-2.72m.94 3.198l.001.031c0 .225-.012.447-.037.666A11.944 11.944 0 0112 21c-2.17 0-4.207-.576-5.963-1.584A6.062 6.062 0 016 18.719m12 0a5.971 5.971 0 00-.941-3.197m0 0A5.995 5.995 0 0012 12.75a5.995 5.995 0 00-5.058 2.772m0 0a3 3 0 00-4.681 2.72 8.986 8.986 0 003.74.477m.94-3.197a5.971 5.971 0 00-.94 3.197M15 6.75a3 3 0 11-6 0 3 3 0 016 0zm6 3a2.25 2.25 0 11-4.5 0 2.25 2.25 0 014.5 0zm-13.5 0a2.25 2.25 0 11-4.5 0 2.25 2.25 0 014.5 0z"/></svg>
            </div>
            <h3 class="feature-title">{{ $t('landing.features.f3_title') }}</h3>
            <p class="feature-text">{{ $t('landing.features.f3_text') }}</p>
          </div>
          <div class="feature-card reveal-up" id="feature-classes" style="--delay: 0.3s">
            <div class="feature-icon-wrap" style="--icon-color: #56CBBF;">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path stroke-linecap="round" stroke-linejoin="round" d="M15.75 10.5l4.72-4.72a.75.75 0 011.28.53v11.38a.75.75 0 01-1.28.53l-4.72-4.72M4.5 18.75h9a2.25 2.25 0 002.25-2.25v-9a2.25 2.25 0 00-2.25-2.25h-9A2.25 2.25 0 002.25 7.5v9a2.25 2.25 0 002.25 2.25z"/></svg>
            </div>
            <h3 class="feature-title">{{ $t('landing.features.f4_title') }}</h3>
            <p class="feature-text">{{ $t('landing.features.f4_text') }}</p>
          </div>
          <div class="feature-card reveal-up" id="feature-flexibility" style="--delay: 0.4s">
            <div class="feature-icon-wrap" style="--icon-color: #D88EA2;">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            </div>
            <h3 class="feature-title">{{ $t('landing.features.f5_title') }}</h3>
            <p class="feature-text">{{ $t('landing.features.f5_text') }}</p>
          </div>
          <div class="feature-card reveal-up" id="feature-personalized" style="--delay: 0.5s">
            <div class="feature-icon-wrap" style="--icon-color: #56CBBF;">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5"><path stroke-linecap="round" stroke-linejoin="round" d="M9.813 15.904L9 18.75l-.813-2.846a4.5 4.5 0 00-3.09-3.09L2.25 12l2.846-.813a4.5 4.5 0 003.09-3.09L9 5.25l.813 2.846a4.5 4.5 0 003.09 3.09L15.75 12l-2.846.813a4.5 4.5 0 00-3.09 3.09z"/></svg>
            </div>
            <h3 class="feature-title">{{ $t('landing.features.f6_title') }}</h3>
            <p class="feature-text">{{ $t('landing.features.f6_text') }}</p>
          </div>
        </div>

        <div v-if="websiteContent?.gallery?.length" class="inside-gallery reveal-up">
          <div
            v-for="(imgUrl, gIdx) in websiteContent.gallery"
            :key="gIdx"
            class="inside-card"
            :class="{ 'inside-card--wide': gIdx % 3 === 0 }"
          >
            <img :src="imgUrl" :alt="`MillyFit Gallery ${gIdx + 1}`" class="inside-card-img" />
            <div class="inside-card-overlay"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         BEFORE & AFTER TRANSFORMATIONS
    ═══════════════════════════════════════════ -->
    <BeforeAfterCarousel
      :items="websiteContent?.before_afters || []"
      :locale="locale"
    />

    <!-- ═══════════════════════════════════════════
         TESTIMONIALS
    ═══════════════════════════════════════════ -->
    <section id="testimonials" class="testimonials">
      <div class="container">
        <div class="section-header reveal-up">
          <p class="section-eyebrow">{{ $t('landing.testimonials.eyebrow') }}</p>
          <h2 class="section-title" v-html="$t('landing.testimonials.title')"></h2>
        </div>
        <!-- For brevity, hardcoding the testimonials or mapping them. 
             Since they are static right now in blade, I'll keep them static. -->
        <div class="testimonials-track-wrap">
          <div class="testimonials-track" id="testimonials-track">
            <template v-if="websiteContent?.testimonials?.length">
              <div v-for="(testim, idx) in websiteContent.testimonials" :key="idx" class="testimonial-card">
                <div class="testimonial-stars">★★★★★</div>
                <p class="testimonial-quote">"{{ locale === 'es' ? testim.quote_es : testim.quote_en }}"</p>
                <div class="testimonial-author">
                  <img
                    v-if="testim.image"
                    :src="testim.image"
                    :alt="testim.author"
                    class="testimonial-avatar"
                    style="object-fit: cover;"
                  />
                  <div>
                    <strong>{{ testim.author }}</strong>
                    <span>{{ locale === 'es' ? testim.time_es : testim.time_en }}</span>
                  </div>
                </div>
              </div>
            </template>
            <template v-else>
              <div class="testimonial-card" id="testimonial-1">
                <div class="testimonial-stars">★★★★★</div>
                <p class="testimonial-quote">"Marilyn completely changed how I see myself. For the first time in years, I feel strong, confident, and like I'm actually doing something for ME. The community here is incredible."</p>
                <div class="testimonial-author">
                  <div>
                    <strong>Sofia R.</strong>
                    <span>MillyFit Member — 6 months</span>
                  </div>
                </div>
              </div>
            </template>
          </div>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         FAQ
    ═══════════════════════════════════════════ -->
    <section id="faq" class="faq">
      <div class="container">
        <div class="faq-grid">
          <div class="faq-header reveal-left">
            <p class="section-eyebrow">{{ $t('landing.faq.eyebrow') }}</p>
            <h2 class="section-title" v-html="$t('landing.faq.title')"></h2>
            <p class="section-subtitle">{{ $t('landing.faq.subtitle') }}</p>
            <a href="#pricing" class="btn btn-primary" id="faq-cta-btn" style="margin-top: 2rem;">{{ $t('landing.faq.btn') }}</a>
          </div>
          <div class="faq-list reveal-right" id="faq-list">
            <template v-if="websiteContent?.faqs?.length">
              <div v-for="(faq, idx) in websiteContent.faqs" :key="idx" class="faq-item">
                <button class="faq-question" aria-expanded="false">
                  {{ locale === 'es' ? faq.question_es : faq.question_en }}
                  <span class="faq-icon">+</span>
                </button>
                <div class="faq-answer">
                  <p v-html="locale === 'es' ? faq.answer_es : faq.answer_en"></p>
                </div>
              </div>
            </template>
            <template v-else>
              <div class="faq-item" id="faq-1">
                <button class="faq-question" aria-expanded="false" id="faq-btn-1">
                  {{ $t('landing.faq.q1') }}
                  <span class="faq-icon">+</span>
                </button>
                <div class="faq-answer" id="faq-answer-1">
                  <p v-html="$t('landing.faq.a1')"></p>
                </div>
              </div>
              <!-- Additional FAQs... (using static for brevity, but referencing i18n) -->
              <div class="faq-item" id="faq-2">
                <button class="faq-question" aria-expanded="false">{{ $t('landing.faq.q2') }}<span class="faq-icon">+</span></button>
                <div class="faq-answer"><p v-html="$t('landing.faq.a2')"></p></div>
              </div>
              <div class="faq-item" id="faq-3">
                <button class="faq-question" aria-expanded="false">{{ $t('landing.faq.q3') }}<span class="faq-icon">+</span></button>
                <div class="faq-answer"><p v-html="$t('landing.faq.a3')"></p></div>
              </div>
            </template>
          </div>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         PRICING
    ═══════════════════════════════════════════ -->
    <section id="pricing" class="pricing">
      <div class="container">
        <div class="section-header reveal-up">
          <p class="section-eyebrow">{{ $t('landing.pricing.eyebrow') }}</p>
          <h2 class="section-title" v-html="$t('landing.pricing.title')"></h2>
          <p class="section-subtitle">{{ $t('landing.pricing.subtitle') }}</p>
        </div>
        <div class="pricing-grid">
          <template v-if="websiteContent?.plans?.length">
            <div v-for="(plan, idx) in websiteContent.plans" :key="plan.id || idx" class="pricing-card reveal-up" :class="{ 'pricing-card--featured': plan.is_featured }" :style="`--delay: ${idx * 0.1}s`">
              <div class="pricing-header">
                <h3 class="pricing-plan-name">{{ locale === 'es' ? plan.name_es : plan.name_en }}</h3>
                <p class="pricing-description">{{ locale === 'es' ? plan.description_es : plan.description_en }}</p>
                <div class="pricing-price" style="font-size: 2rem; font-weight: 700; margin-top: 0.5rem;">${{ plan.price }} <span class="pricing-currency" style="font-size: 1rem; font-weight: 400;">USD</span></div>
              </div>
              
              <ul class="pricing-features">
                <li v-for="(feat, fIdx) in plan.features" :key="fIdx">
                  <span class="check">✓</span> {{ locale === 'es' ? feat.feature_es : feat.feature_en }}
                </li>
              </ul>
              
              <button @click.prevent="openSubscribeModal(plan.id)" class="btn btn-block btn-primary">
                {{ locale === 'es' ? 'Seleccionar plan' : 'Select plan' }}
              </button>
              <NuxtLink
                v-if="plan.slug"
                :to="`/plans/${plan.slug}`"
                class="other-plan-details-link"
                style="display: block; margin-top: 0.75rem;"
              >
                {{ locale === 'es' ? 'Ver detalles del plan →' : 'View plan details →' }}
              </NuxtLink>
            </div>
          </template>
        </div>
        <p class="pricing-note reveal-up" style="--delay: 0.3s" id="pricing-guarantee" v-html="$t('landing.pricing.note')"></p>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         LATEST BLOG POSTS & RECIPES
    ═══════════════════════════════════════════ -->
    <section v-if="latestBlogPosts.length" id="blog" class="blog-preview-section">
      <div class="container">
        <div class="section-header">
          <p class="section-eyebrow">{{ locale === 'es' ? 'Blog y Recetas' : 'Blog & Recipes' }}</p>
          <h2 class="section-title">
            <template v-if="locale === 'es'">
              Nutrición, recetas<br /><em class="script-accent">y bienestar</em>
            </template>
            <template v-else>
              Recipes, nutrition<br /><em class="script-accent">&amp; wellness</em>
            </template>
          </h2>
        </div>

        <div class="blog-grid">
          <NuxtLink
            v-for="post in latestBlogPosts"
            :key="post.slug"
            :to="`/blog/${post.slug}`"
            class="blog-card"
          >
            <div class="blog-card-media">
              <img
                v-if="post.featured_image"
                :src="post.featured_image"
                :alt="locale === 'es' ? (post.title_es || post.title_en) : post.title_en"
                class="blog-card-img"
              />
              <div v-else class="blog-card-placeholder">MillyFit</div>
              <span class="blog-card-badge">{{ formatBlogCategory(post.category) }}</span>
            </div>
            <div class="blog-card-body">
              <div class="blog-card-meta">
                <span>{{ post.reading_minutes }} {{ locale === 'es' ? 'min de lectura' : 'min read' }}</span>
              </div>
              <h3 class="blog-card-title">
                {{ locale === 'es' ? (post.title_es || post.title_en) : post.title_en }}
              </h3>
              <p v-if="locale === 'es' ? (post.excerpt_es || post.excerpt_en) : post.excerpt_en" class="blog-card-excerpt">
                {{ locale === 'es' ? (post.excerpt_es || post.excerpt_en) : post.excerpt_en }}
              </p>
              <span class="blog-card-link">
                {{ locale === 'es' ? 'Leer artículo' : 'Read article' }} →
              </span>
            </div>
          </NuxtLink>
        </div>

        <div class="blog-preview-footer">
          <NuxtLink to="/blog" class="btn btn-secondary">
            {{ locale === 'es' ? 'Ver todos los artículos' : 'View all articles' }}
          </NuxtLink>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         CTA FINAL
    ═══════════════════════════════════════════ -->
    <section class="final-cta">
      <video
        ref="finalCtaVideo"
        class="final-cta-video"
        autoplay
        loop
        muted
        playsinline
        webkit-playsinline
        preload="auto"
        aria-hidden="true"
        @ended="handleFinalCtaVideoEnded"
      >
        <source src="/cta-herobanner.mp4" type="video/mp4" />
        <source src="/cta-herobanner.webm" type="video/webm" />
      </video>
      <div class="final-cta-bg"></div>
      <div class="container">
        <div class="final-cta-content reveal-up">
          <p class="section-eyebrow cta-eyebrow">{{ $t('landing.cta.eyebrow') }}</p>
          <h2 class="final-cta-title" v-html="$t('landing.cta.title')"></h2>
          <p class="final-cta-subtitle" v-html="$t('landing.cta.subtitle')"></p>
          <p class="final-cta-tagline" v-html="$t('landing.cta.tagline')"></p>
          <div class="final-cta-actions" id="final-cta-actions">
            <a href="#pricing" class="btn btn-primary btn-large" id="final-cta-primary-btn">{{ $t('landing.cta.btn_primary') }}</a>
            <a :href="instagramUrl" target="_blank" rel="noopener noreferrer" class="btn btn-ghost-white btn-large" id="final-cta-ig-btn">{{ $t('landing.cta.btn_ig') }}</a>
          </div>
        </div>
      </div>
    </section>

    <!-- ═══════════════════════════════════════════
         FOOTER
    ═══════════════════════════════════════════ -->
    <footer class="footer">
      <div class="container">
        <div class="footer-top">
          <div class="footer-brand">
            <a href="#home" class="nav-logo footer-logo">
              <img src="/logo.svg" alt="MillyFit" class="footer-logo-img" />
            </a>
            <p class="footer-tagline" v-html="$t('landing.footer.tagline')"></p>
            <div class="footer-socials" id="footer-socials">
              <a
                :href="instagramUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="social-link"
                aria-label="Instagram"
              >
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                  <rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect>
                  <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path>
                  <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line>
                </svg>
              </a>
            </div>
          </div>
          <div class="footer-links-group">
            <h4 class="footer-links-title">{{ $t('landing.footer.links_title_1') }}</h4>
            <ul class="footer-links" id="footer-quick-links">
              <li><a href="#about">{{ $t('landing.nav.story') }}</a></li>
              <li><a href="#what-inside">{{ $t('landing.nav.inside') }}</a></li>
              <li><a href="#pricing">{{ $t('landing.nav.join') }}</a></li>
              <li><a href="#testimonials">{{ $t('landing.nav.community') }}</a></li>
              <li><NuxtLink to="/blog">Blog</NuxtLink></li>
              <li><a href="#faq">FAQ</a></li>
              <li><a href="#privacy-policy" @click.prevent="showPrivacyModal = true">{{ $t('landing.footer.privacy_link') }}</a></li>
            </ul>
          </div>
        </div>

        <div class="footer-bottom">
          <div class="footer-legal">
            <span>&copy; {{ new Date().getFullYear() }} MillyFit. {{ $t('landing.footer.rights') }}</span>
            <span class="footer-legal-sep">·</span>
            <a href="#privacy-policy" @click.prevent="showPrivacyModal = true" class="footer-privacy-link">
              {{ $t('landing.footer.privacy_link') }}
            </a>
          </div>
          <div class="footer-credits">
            <span>{{ $t('landing.footer.developed_by') }}</span>
            <a href="https://lunavalos.com" target="_blank" rel="noopener noreferrer" class="footer-credits-link" aria-label="LunAvalos">
              <img src="/credits-logo.webp" alt="LunAvalos" class="footer-credits-logo" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Privacy Policy Modal -->
    <div v-if="showPrivacyModal" class="subscribe-modal-overlay" @click.self="showPrivacyModal = false">
      <div class="subscribe-modal privacy-modal">
        <button class="close-btn" @click="showPrivacyModal = false" aria-label="Close">&times;</button>
        <h3>{{ $t('landing.privacy.title') }}</h3>
        <p class="privacy-updated">{{ $t('landing.privacy.updated') }}</p>
        <div class="privacy-body">
          <h4>{{ $t('landing.privacy.s1_title') }}</h4>
          <p>{{ $t('landing.privacy.s1_text') }}</p>

          <h4>{{ $t('landing.privacy.s2_title') }}</h4>
          <p>{{ $t('landing.privacy.s2_text') }}</p>

          <h4>{{ $t('landing.privacy.s3_title') }}</h4>
          <p>{{ $t('landing.privacy.s3_text') }}</p>

          <h4>{{ $t('landing.privacy.s4_title') }}</h4>
          <p>{{ $t('landing.privacy.s4_text') }}</p>
        </div>
      </div>
    </div>

    <!-- Subscribe & Login Modal -->
    <div v-if="showSubscribeModal" class="subscribe-modal-overlay" @click.self="closeSubscribeModal">
      <div class="subscribe-modal">
        <button class="close-btn" @click="closeSubscribeModal">&times;</button>
        <template v-if="authModalMode === 'register'">
          <h3>{{ locale === 'es' ? 'Crea tu Cuenta' : 'Create Your Account' }}</h3>
          <p>{{ locale === 'es' ? 'Serás redirigida a Stripe para completar tu suscripción de forma segura.' : "You'll be redirected to Stripe to securely complete your subscription." }}</p>
        </template>
        <template v-else>
          <h3>{{ locale === 'es' ? 'Iniciar Sesión' : 'Welcome Back' }}</h3>
          <p>{{ locale === 'es' ? 'Ingresa a tu cuenta para acceder al portal de miembros o completar tu suscripción.' : 'Log in to your account to access the member portal or complete your subscription.' }}</p>
        </template>
        
        <form @submit.prevent="handleSubscribe" class="subscribe-form">
          <div v-if="subscribeError" class="alert alert-danger">{{ subscribeError }}</div>
          
          <div v-if="authModalMode === 'register'" class="form-group">
            <label>{{ locale === 'es' ? 'Nombre' : 'Name' }}</label>
            <input type="text" v-model="subscribeForm.name" required class="form-control" />
          </div>
          
          <div class="form-group">
            <label>{{ locale === 'es' ? 'Correo Electrónico' : 'Email Address' }}</label>
            <input type="email" v-model="subscribeForm.email" required class="form-control" />
          </div>
          
          <div class="form-group">
            <label>{{ locale === 'es' ? 'Contraseña' : 'Password' }}</label>
            <div class="password-input-wrap">
              <input
                :type="showPassword ? 'text' : 'password'"
                v-model="subscribeForm.password"
                required
                class="form-control password-input"
                :minlength="authModalMode === 'register' ? 8 : undefined"
              />
              <button
                type="button"
                class="password-toggle-btn"
                @click="showPassword = !showPassword"
                :aria-label="showPassword ? (locale === 'es' ? 'Ocultar contraseña' : 'Hide password') : (locale === 'es' ? 'Mostrar contraseña' : 'Show password')"
              >
                <svg v-if="!showPassword" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
                  <circle cx="12" cy="12" r="3"></circle>
                </svg>
                <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"></path>
                  <line x1="1" y1="1" x2="23" y2="23"></line>
                </svg>
              </button>
            </div>
          </div>
          
          <button type="submit" class="btn btn-primary btn-block" :disabled="isSubscribing" style="margin-top: 1rem;">
            <template v-if="isSubscribing">
              {{ locale === 'es' ? 'Cargando...' : 'Loading...' }}
            </template>
            <template v-else-if="authModalMode === 'register'">
              {{ locale === 'es' ? 'Continuar al Pago' : 'Proceed to Checkout' }}
            </template>
            <template v-else>
              {{ locale === 'es' ? 'Entrar a mi Cuenta' : 'Log In' }}
            </template>
          </button>

          <div class="subscribe-modal-switch">
            <template v-if="authModalMode === 'register'">
              <span>{{ locale === 'es' ? '¿Ya tienes una cuenta?' : 'Already have an account?' }}</span>
              <a href="#" @click.prevent="switchAuthModalMode('login')">
                {{ locale === 'es' ? 'Inicia sesión' : 'Log in' }}
              </a>
            </template>
            <template v-else>
              <span>{{ locale === 'es' ? '¿Aún no tienes cuenta?' : "Don't have an account yet?" }}</span>
              <a href="#" @click.prevent="switchAuthModalMode('register')">
                {{ locale === 'es' ? 'Crear cuenta' : 'Create an account' }}
              </a>
            </template>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>
