<script setup>
const { locale, setLocale } = useI18n()
const config = useRuntimeConfig()
const memberLoginUrl = computed(() => `${config.public.apiBase.replace(/\/api\/?$/, '')}/member/login`)

const selectedCategory = ref('all')
const isMobileMenuOpen = ref(false)

const apiUrl = import.meta.server && config.apiBaseInternal
  ? `${config.apiBaseInternal}/blog`
  : `${config.public.apiBase}/blog`

const shouldFetchOnServer = Boolean(config.apiBaseInternal)

const { data: blogResponse, pending } = useFetch(apiUrl, {
  server: shouldFetchOnServer,
  lazy: true,
  timeout: 4000
})

const posts = computed(() => {
  const list = blogResponse.value?.data || []
  if (selectedCategory.value === 'all') {
    return list
  }
  return list.filter(post => post.category === selectedCategory.value)
})

const categories = computed(() => {
  const isEs = locale.value === 'es'
  return [
    { key: 'all', label: isEs ? 'Todos' : 'All' },
    { key: 'recipes', label: isEs ? 'Recetas' : 'Recipes' },
    { key: 'nutrition', label: isEs ? 'Nutrición' : 'Nutrition' },
    { key: 'fitness', label: isEs ? 'Ejercicio' : 'Fitness' },
    { key: 'wellness', label: isEs ? 'Bienestar' : 'Wellness' }
  ]
})

const formatCategory = (cat) => {
  const found = categories.value.find(c => c.key === cat)
  return found ? found.label : cat
}

const formatDate = (iso) => {
  if (!iso) return ''
  try {
    return new Date(iso).toLocaleDateString(locale.value === 'es' ? 'es-ES' : 'en-US', {
      year: 'numeric',
      month: 'short',
      day: 'numeric'
    })
  } catch {
    return ''
  }
}

useSeoMeta({
  title: () => locale.value === 'es'
    ? 'Blog y Recetas | MillyFit — Nutrición y Fitness para Mujeres'
    : 'Blog & Recipes | MillyFit — Women\'s Nutrition & Fitness',
  description: () => locale.value === 'es'
    ? 'Recetas saludables, consejos de nutrición y guías de entrenamiento de fuerza para mujeres por Marilyn Miller.'
    : 'Healthy recipes, practical nutrition tips, and strength training articles for women by Marilyn Miller.',
  ogType: 'website'
})
</script>

<template>
  <div class="blog-page">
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
          <li><NuxtLink to="/#about" class="nav-link" @click="isMobileMenuOpen = false">{{ $t('landing.nav.story') }}</NuxtLink></li>
          <li><NuxtLink to="/#what-inside" class="nav-link" @click="isMobileMenuOpen = false">{{ $t('landing.nav.inside') }}</NuxtLink></li>
          <li><NuxtLink to="/#pricing" class="nav-link" @click="isMobileMenuOpen = false">{{ $t('landing.nav.join') }}</NuxtLink></li>
          <li><NuxtLink to="/blog" class="nav-link" @click="isMobileMenuOpen = false">Blog</NuxtLink></li>
          <li class="lang-switcher">
            <a href="#" @click.prevent="setLocale('en'); isMobileMenuOpen = false" :class="{ active: locale === 'en' }">EN</a>
            <span class="lang-sep">|</span>
            <a href="#" @click.prevent="setLocale('es'); isMobileMenuOpen = false" :class="{ active: locale === 'es' }">ES</a>
          </li>
          <li><a :href="memberLoginUrl" class="nav-login-btn" @click="isMobileMenuOpen = false">{{ $t('landing.nav.login') }}</a></li>
          <li><NuxtLink to="/#pricing" class="nav-cta-btn" @click="isMobileMenuOpen = false">{{ $t('landing.nav.get_started') }}</NuxtLink></li>
        </ul>
      </div>
    </nav>

    <header class="blog-hero">
      <div class="container">
        <p class="section-eyebrow">{{ locale === 'es' ? 'Blog de MillyFit' : 'MillyFit Blog' }}</p>
        <h1 class="section-title">
          <template v-if="locale === 'es'">
            Recetas, nutrición<br /><em class="script-accent">y entrenamiento</em>
          </template>
          <template v-else>
            Recipes, nutrition<br /><em class="script-accent">&amp; strength</em>
          </template>
        </h1>
        <p class="section-subtitle">
          {{ locale === 'es'
            ? 'Artículos prácticos, recetas ricas en proteína y consejos reales para sentirte fuerte cada día.'
            : 'Practical articles, protein-rich recipes, and real-life coaching tips to help you feel strong every day.' }}
        </p>

        <div class="blog-filters">
          <button
            v-for="cat in categories"
            :key="cat.key"
            type="button"
            class="blog-filter-btn"
            :class="{ active: selectedCategory === cat.key }"
            @click="selectedCategory = cat.key"
          >
            {{ cat.label }}
          </button>
        </div>
      </div>
    </header>

    <main class="blog-list-section">
      <div class="container">
        <div v-if="pending" class="blog-empty">
          {{ locale === 'es' ? 'Cargando artículos...' : 'Loading articles...' }}
        </div>

        <div v-else-if="!posts.length" class="blog-empty">
          <p>
            {{ locale === 'es'
              ? 'Pronto publicaremos nuevos artículos y recetas en esta categoría.'
              : 'New articles and recipes are coming soon in this category.' }}
          </p>
          <NuxtLink to="/" class="btn btn-primary" style="margin-top: 1.25rem;">
            {{ locale === 'es' ? 'Volver al inicio' : 'Back to Home' }}
          </NuxtLink>
        </div>

        <div v-else class="blog-grid">
          <NuxtLink
            v-for="post in posts"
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
              <span class="blog-card-badge">{{ formatCategory(post.category) }}</span>
            </div>
            <div class="blog-card-body">
              <div class="blog-card-meta">
                <span v-if="post.published_at">{{ formatDate(post.published_at) }}</span>
                <span v-if="post.published_at">·</span>
                <span>{{ post.reading_minutes }} {{ locale === 'es' ? 'min de lectura' : 'min read' }}</span>
              </div>
              <h2 class="blog-card-title">
                {{ locale === 'es' ? (post.title_es || post.title_en) : post.title_en }}
              </h2>
              <p v-if="locale === 'es' ? (post.excerpt_es || post.excerpt_en) : post.excerpt_en" class="blog-card-excerpt">
                {{ locale === 'es' ? (post.excerpt_es || post.excerpt_en) : post.excerpt_en }}
              </p>
              <span class="blog-card-link">
                {{ locale === 'es' ? 'Leer artículo' : 'Read article' }} →
              </span>
            </div>
          </NuxtLink>
        </div>
      </div>
    </main>

    <footer class="footer">
      <div class="container">
        <div class="footer-bottom">
          <div class="footer-legal">
            <span>&copy; {{ new Date().getFullYear() }} MillyFit. {{ $t('landing.footer.rights') }}</span>
          </div>
          <div>
            <NuxtLink to="/" class="footer-privacy-link">
              {{ locale === 'es' ? '← Volver a MillyFit' : '← Back to MillyFit' }}
            </NuxtLink>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
