<script setup>
const route = useRoute()
const { locale, setLocale } = useI18n()
const config = useRuntimeConfig()
const memberLoginUrl = computed(() => `${config.public.apiBase.replace(/\/api\/?$/, '')}/member/login`)
const isMobileMenuOpen = ref(false)

const slug = computed(() => String(route.params.slug || ''))

const shouldFetchOnServer = Boolean(config.apiBaseInternal)

const { data: postResponse, pending, error } = useFetch(
  () => {
    const base = import.meta.server && config.apiBaseInternal
      ? config.apiBaseInternal
      : config.public.apiBase
    return `${base}/blog/${encodeURIComponent(slug.value)}`
  },
  {
    server: shouldFetchOnServer,
    lazy: true,
    timeout: 4000
  }
)

const post = computed(() => postResponse.value?.data || null)

const localizedTitle = computed(() => {
  if (!post.value) return ''
  return locale.value === 'es'
    ? (post.value.title_es || post.value.title_en)
    : post.value.title_en
})

const localizedExcerpt = computed(() => {
  if (!post.value) return ''
  return locale.value === 'es'
    ? (post.value.excerpt_es || post.value.excerpt_en || '')
    : (post.value.excerpt_en || '')
})

const localizedContent = computed(() => {
  if (!post.value) return ''
  return locale.value === 'es'
    ? (post.value.content_es || post.value.content_en || '')
    : (post.value.content_en || post.value.content_es || '')
})

const seoTitle = computed(() => {
  if (!post.value) return 'MillyFit Blog'
  const raw = locale.value === 'es'
    ? (post.value.seo?.title_es || localizedTitle.value)
    : (post.value.seo?.title_en || localizedTitle.value)
  return `${raw} | MillyFit`
})

const seoDescription = computed(() => {
  if (!post.value) return ''
  return locale.value === 'es'
    ? (post.value.seo?.description_es || localizedExcerpt.value)
    : (post.value.seo?.description_en || localizedExcerpt.value)
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  keywords: () => post.value?.seo?.keywords || undefined,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogImage: () => post.value?.seo?.og_image || post.value?.featured_image || undefined,
  ogType: 'article',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription,
  twitterImage: () => post.value?.seo?.og_image || post.value?.featured_image || undefined,
  robots: () => (post.value?.seo?.noindex ? 'noindex, nofollow' : 'index, follow')
})

useHead(() => ({
  link: post.value?.seo?.canonical_url
    ? [{ rel: 'canonical', href: post.value.seo.canonical_url }]
    : []
}))

const formatCategory = (cat) => {
  const isEs = locale.value === 'es'
  const map = {
    recipes: isEs ? 'Recetas' : 'Recipes',
    nutrition: isEs ? 'Nutrición' : 'Nutrition',
    fitness: isEs ? 'Ejercicio' : 'Fitness',
    wellness: isEs ? 'Bienestar' : 'Wellness'
  }
  return map[cat] || cat
}

const formatDate = (iso) => {
  if (!iso) return ''
  try {
    return new Date(iso).toLocaleDateString(locale.value === 'es' ? 'es-ES' : 'en-US', {
      year: 'numeric',
      month: 'long',
      day: 'numeric'
    })
  } catch {
    return ''
  }
}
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

    <main class="blog-article-section">
      <div class="container blog-article-container">
        <NuxtLink to="/blog" class="blog-back-link">
          ← {{ locale === 'es' ? 'Volver al Blog' : 'Back to Blog' }}
        </NuxtLink>

        <div v-if="pending" class="blog-empty">
          {{ locale === 'es' ? 'Cargando artículo...' : 'Loading article...' }}
        </div>

        <div v-else-if="error || !post" class="blog-empty">
          <h1 class="section-title" style="font-size: 2rem;">
            {{ locale === 'es' ? 'Artículo no encontrado' : 'Article not found' }}
          </h1>
          <p>
            {{ locale === 'es'
              ? 'Este artículo puede ser exclusivo para miembros activos o ya no está disponible.'
              : 'This article may be exclusive to active members or is no longer available.' }}
          </p>
          <NuxtLink to="/blog" class="btn btn-primary" style="margin-top: 1.5rem;">
            {{ locale === 'es' ? 'Explorar el Blog' : 'Explore the Blog' }}
          </NuxtLink>
        </div>

        <article v-else class="blog-article">
          <div class="blog-article-header">
            <span class="blog-article-badge">{{ formatCategory(post.category) }}</span>
            <h1 class="blog-article-title">{{ localizedTitle }}</h1>
            <p v-if="localizedExcerpt" class="blog-article-excerpt">{{ localizedExcerpt }}</p>
            <div class="blog-article-meta">
              <span v-if="post.author?.name">{{ locale === 'es' ? 'Por' : 'By' }} <strong>{{ post.author.name }}</strong></span>
              <span v-if="post.published_at">· {{ formatDate(post.published_at) }}</span>
              <span>· {{ post.reading_minutes }} {{ locale === 'es' ? 'min de lectura' : 'min read' }}</span>
            </div>
          </div>

          <div v-if="post.featured_image" class="blog-article-featured">
            <img :src="post.featured_image" :alt="localizedTitle" />
          </div>

          <div class="blog-article-content" v-html="localizedContent"></div>

          <div class="blog-article-cta">
            <h3>
              {{ locale === 'es'
                ? '¿Lista para entrenar y transformar tus hábitos con Marilyn?'
                : 'Ready to train and transform your habits with Marilyn?' }}
            </h3>
            <p>
              {{ locale === 'es'
                ? 'Únete a la comunidad MillyFit y accede a recetas exclusivas, rutinas, cursos y sesiones en vivo.'
                : 'Join the MillyFit community for exclusive recipes, workouts, courses, and live coaching sessions.' }}
            </p>
            <NuxtLink to="/#pricing" class="btn btn-primary btn-large">
              {{ locale === 'es' ? 'Ver Planes de Membresía' : 'Explore Membership Plans' }}
            </NuxtLink>
          </div>
        </article>
      </div>
    </main>

    <footer class="footer">
      <div class="container">
        <div class="footer-bottom">
          <div class="footer-legal">
            <span>&copy; {{ new Date().getFullYear() }} MillyFit. {{ $t('landing.footer.rights') }}</span>
          </div>
          <div>
            <NuxtLink to="/blog" class="footer-privacy-link">
              {{ locale === 'es' ? '← Más artículos' : '← More articles' }}
            </NuxtLink>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
