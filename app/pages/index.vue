<script setup lang="ts">
/**
 * Troncellito Law - Phoenix, AZ
 * Professional Legal Landing Page
 * 
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// Types for Business Data
interface Address {
  street?: string
  city?: string
  state?: string
  postal_code?: string
  country?: string
  borough?: string
}

interface Review {
  review_id: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  Description?: string
  text_original?: string
  text_translated?: string
  published_at?: string
  Images?: string[]
}

interface Option {
  name: string
  enabled: boolean
}

interface AboutGroup {
  id: string
  name: string
  options: Option[]
}

// Fetch business information
const { data: rawData } = await useFetch<{
  title?: string
  category?: string
  categories?: string[]
  address?: string
  complete_address?: Address
  phone?: string
  web_site?: string
  review_count?: number
  review_rating?: number
  user_reviews?: Review[]
  thumbnail?: string
  images?: string[]
  latitude?: number
  longitude?: number
  longtitude?: number
  about?: AboutGroup[]
  open_hours?: Record<string, string>
  timezone?: string
}>('/api/info.json', {
  default: () => null
})

// Data Normalization Helpers
const clean = (val: unknown) => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const isValid = (val: string) => val && val.toLowerCase() !== 'n/a'

const b = computed(() => {
  const d = rawData.value
  return {
    title: clean(d?.title) || 'Troncellito Law',
    category: clean(d?.category) || 'Attorney',
    categories: Array.isArray(d?.categories) ? d.categories.map(clean).filter(isValid) : [],
    address: clean(d?.address),
    street: clean(d?.complete_address?.street),
    city: clean(d?.complete_address?.city),
    state: clean(d?.complete_address?.state),
    zip: clean(d?.complete_address?.postal_code),
    borough: clean(d?.complete_address?.borough),
    phone: clean(d?.phone),
    website: clean(d?.web_site),
    rating: d?.review_rating ?? null,
    reviewCount: d?.review_count ?? 0,
    lat: d?.latitude ?? null,
    lng: d?.longitude ?? d?.longtitude ?? null,
    thumbnail: d?.thumbnail,
    reviews: Array.isArray(d?.user_reviews) ? d.user_reviews.filter(r => r.review_id) : [],
    attributes: Array.isArray(d?.about) ? d.about : [],
    hours: d?.open_hours || {},
    timezone: d?.timezone || 'America/Phoenix'
  }
})

// SEO & Metadata
const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city || 'Phoenix'}`
const pageDesc = `Troncellito Law provides professional legal services in Phoenix, AZ. Located in ${b.value.borough || 'Paradise Valley Village'}, offering legal advocacy and counsel.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.street,
      addressLocality: b.value.city,
      addressRegion: b.value.state,
      postalCode: b.value.zip,
      addressCountry: 'US'
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    url: b.value.website || undefined,
    image: b.value.thumbnail,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// Component State
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const expandedReview = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// UI Helpers
const brandColor = '#1e3a8a' // Deep Navy Blue for Legal
const brandStyles = {
  '--brand': brandColor,
  '--brand-dark': '#1e3a8a',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1e3a8a'
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

// Navigation items
const navLinks = computed(() => [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews', show: b.value.reviews.length > 0 },
  { label: 'Location', to: '#location' },
  { label: 'Contact', to: '#contact' }
].filter(l => l.show !== false))

// Images Logic
const stockImages = {
  hero: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?q=80&w=2070&auto=format&fit=crop',
  office: 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?q=80&w=2070&auto=format&fit=crop',
  library: 'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?q=80&w=2070&auto=format&fit=crop'
}

const activeAttributes = computed(() => {
  return b.value.attributes.flatMap(group => 
    group.options.filter(opt => opt.enabled).map(opt => ({
      name: opt.name,
      group: group.name
    }))
  )
})

// Review Helpers
const getReviewText = (r: Review) => r.text_original || r.text_translated || r.Description || ''
const formatDate = (dateStr?: string) => {
  if (!dateStr) return ''
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(dateStr))
}

// Map Logic
const mapUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_ADDRESS&q=${b.value.lat},${b.value.lng}`
  }
  if (b.value.address) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_ADDRESS&q=${encodeURIComponent(b.value.address)}`
  }
  return null
})

const directionsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.lat},${b.value.lng}`
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value.address)}`
})
</script>

<template>
  <div class="min-h-dvh font-sans text-slate-900 bg-white" :style="brandStyles">
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-100 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:underline">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-xs">
      <nav class="max-w-7xl mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 bg-(--brand) flex items-center justify-center rounded-lg shadow-md transition-transform group-hover:scale-105">
            <UIcon name="i-lucide-scale" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ b.title }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="b.phone" :href="`tel:${b.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6">
            Call Firm
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu" 
          class="md:hidden p-2 rounded-md hover:bg-slate-50 transition-colors"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7 text-slate-700" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-full left-0 w-full bg-white border-b border-slate-200 p-6 flex flex-col gap-4 shadow-xl md:hidden">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="closeMenu" class="text-lg font-semibold text-slate-800 py-2 border-b border-slate-50">
            {{ link.label }}
          </a>
          <div class="pt-4 flex flex-col gap-3">
            <UButton v-if="b.phone" :href="`tel:${b.phone}`" block class="bg-(--brand) text-white h-12">
              Call {{ b.phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative min-h-[80dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="stockImages.hero" 
            alt="Professional legal environment"
            class="w-full h-full object-cover grayscale-[0.2] brightness-[0.4]"
            width="1920"
            height="1080"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
        </div>
        
        <div class="max-w-7xl mx-auto px-4 relative z-10 w-full py-20">
          <div class="max-w-2xl text-white">
            <UBadge variant="subtle" class="mb-6 bg-white/10 text-white border-white/20 backdrop-blur-md px-3 py-1 uppercase tracking-widest text-xs font-bold">
              {{ b.category }} &middot; Phoenix, Arizona
            </UBadge>
            <h1 class="text-5xl md:text-7xl font-bold leading-[1.1] mb-8 text-balance">
              {{ b.title }}
            </h1>
            <p class="text-xl md:text-2xl text-slate-200 mb-10 leading-relaxed text-pretty">
              Providing dedicated legal advocacy and professional counsel to the Phoenix community. Our firm is committed to navigating complex legal matters with integrity and focus.
            </p>
            <div class="flex flex-col sm:flex-row gap-4 items-start sm:items-center">
              <UButton v-if="b.phone" :href="`tel:${b.phone}`" size="xl" class="bg-white text-slate-900 hover:bg-slate-100 px-8 h-14 font-bold shadow-lg">
                Consultation: {{ b.phone }}
              </UButton>
              <UButton v-if="b.address" :href="directionsUrl" target="_blank" size="xl" variant="ghost" class="text-white hover:bg-white/10 px-8 h-14 font-medium border border-white/30 backdrop-blur-sm">
                Visit Office
              </UButton>
            </div>
          </div>
        </div>

        <!-- Scroll Indicator -->
        <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex flex-col items-center gap-2 text-white/50 motion-safe:animate-bounce">
          <span class="text-[10px] uppercase tracking-widest font-bold">Scroll</span>
          <UIcon name="i-lucide-chevron-down" class="size-5" />
        </div>
      </section>

      <!-- Highlights Grid -->
      <section class="py-12 bg-slate-50 border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8 md:gap-4 items-center">
            <div class="text-center md:border-r border-slate-200">
              <div class="text-3xl font-bold text-slate-900">{{ b.rating || 'N/A' }}</div>
              <div class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Client Rating</div>
            </div>
            <div class="text-center md:border-r border-slate-200">
              <div class="text-3xl font-bold text-slate-900">{{ b.city || 'Phoenix' }}</div>
              <div class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Arizona Based</div>
            </div>
            <div class="text-center md:border-r border-slate-200">
              <div class="text-3xl font-bold text-slate-900">Legal</div>
              <div class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Firm Excellence</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">3031</div>
              <div class="text-xs font-bold text-slate-500 uppercase tracking-tighter">Office Suite</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="absolute -top-6 -left-6 size-24 bg-(--brand-soft) rounded-full -z-10"></div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-6">About the Firm</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8 leading-tight">
                Advocating for Professional Integrity in Legal Services
              </h3>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed text-pretty">
                <p>
                  Troncellito Law operates as a dedicated legal practice in Phoenix, Arizona. Located in the vibrant 
                  Paradise Valley Village, our firm specializes in providing attorney services tailored to the needs 
                  of local businesses and residents. 
                </p>
                <p>
                  We understand that navigating legal waters can be daunting. Whether you are facing complex negotiations, 
                  business filings, or require strategic counsel, we bring a focused approach to every matter we handle. 
                  Our office at 11811 N Tatum Blvd is designed for professional consultation and client accessibility.
                </p>
                <div v-if="activeAttributes.length > 0" class="flex flex-wrap gap-3 pt-4">
                  <div v-for="attr in activeAttributes" :key="attr.name" class="flex items-center gap-2 text-sm font-medium text-slate-700 bg-slate-100 px-4 py-2 rounded-full border border-slate-200">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-(--brand-ink)" />
                    {{ attr.name }}
                  </div>
                </div>
              </div>
            </div>
            <div class="relative aspect-square">
              <img 
                :src="stockImages.office" 
                alt="Law firm meeting room" 
                class="w-full h-full object-cover rounded-2xl shadow-2xl"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="absolute -bottom-10 -right-10 hidden xl:block size-48 bg-white p-4 rounded-xl shadow-xl">
                <div class="w-full h-full border-2 border-slate-100 rounded-lg flex flex-col items-center justify-center text-center p-4">
                  <UIcon name="i-lucide-award" class="size-8 text-(--brand-ink) mb-2" />
                  <span class="text-xs font-bold text-slate-800 uppercase tracking-widest leading-none">Phoenix Legal Advocate</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-6">Our Services</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Expert Legal Representation</h3>
            <p class="text-lg text-slate-600">
              Troncellito Law offers specialized services in several key practice areas to ensure the best possible representation for our clients.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-10 rounded-2xl border border-slate-200 shadow-sm transition-all hover:shadow-md hover:-translate-y-1">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-8">
                <UIcon name="i-lucide-briefcase" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Business Law</h4>
              <p class="text-slate-600 leading-relaxed">
                Strategic legal support for local businesses, including entity formation, operational filings, and general corporate counsel to ensure compliance and growth.
              </p>
            </div>

            <div class="bg-white p-10 rounded-2xl border border-slate-200 shadow-sm transition-all hover:shadow-md hover:-translate-y-1">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-8">
                <UIcon name="i-lucide-handshake" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Strategic Negotiation</h4>
              <p class="text-slate-600 leading-relaxed">
                Expert representation in negotiations, from homeowner association disputes to contract settlements, focused on achieving the most favorable outcome.
              </p>
            </div>

            <div class="bg-white p-10 rounded-2xl border border-slate-200 shadow-sm transition-all hover:shadow-md hover:-translate-y-1">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-8">
                <UIcon name="i-lucide-gavel" class="size-8 text-(--brand-ink)" />
              </div>
              <h4 class="text-xl font-bold text-slate-900 mb-4">Legal Consultations</h4>
              <p class="text-slate-600 leading-relaxed">
                In-depth review of your legal standing and documentation. We provide actionable advice based on current Arizona law and specific case analysis.
              </p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <p class="text-slate-500 mb-6 italic">Need a consultation regarding a specific case?</p>
            <UButton v-if="b.phone" :href="`tel:${b.phone}`" size="xl" class="bg-(--brand) text-white h-14 px-10">
              Schedule Your Discussion
            </UButton>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-(--brand) text-white relative overflow-hidden">
        <div class="absolute inset-0 opacity-10">
          <img :src="stockImages.library" class="w-full h-full object-cover" alt="Legal texture" />
        </div>
        <div class="max-w-7xl mx-auto px-4 relative z-10 text-center">
          <h2 class="text-3xl md:text-5xl font-bold mb-8 max-w-4xl mx-auto leading-tight">
            Professional Representation for Your Legal Requirements in Phoenix
          </h2>
          <p class="text-xl text-blue-100 mb-10 max-w-2xl mx-auto">
            Contact Troncellito Law today to discuss your situation with a qualified attorney who understands the local Arizona legal landscape.
          </p>
          <UButton v-if="b.phone" :href="`tel:${b.phone}`" size="xl" class="bg-white text-(--brand-ink) hover:bg-slate-100 px-10 h-16 text-lg font-bold">
            Call (602) 374-2154
          </UButton>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="b.reviews.length > 0" id="reviews" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16">
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Client Feedback</h2>
              <h3 class="text-3xl md:text-4xl font-bold text-slate-900">Selected Reviews</h3>
            </div>
            <div v-if="b.rating" class="flex items-center gap-4 bg-slate-50 p-4 rounded-xl border border-slate-100">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5" :class="i <= b.rating ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
              </div>
              <span class="text-lg font-bold text-slate-800">{{ b.rating }} / 5</span>
              <span class="text-sm text-slate-500 font-medium">({{ b.reviewCount }} Reviews)</span>
            </div>
          </div>

          <div class="grid gap-8 max-w-4xl mx-auto">
            <article v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-white border border-slate-200 p-8 rounded-2xl shadow-sm relative overflow-hidden">
              <div class="absolute top-0 left-0 w-2 h-full bg-(--brand)"></div>
              <div class="flex flex-col gap-6">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-4">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name || 'Client'" size="lg" :ui="{ rounded: 'rounded-full' }" />
                    <div>
                      <h4 class="font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</h4>
                      <p class="text-sm text-slate-500 font-medium">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-0.5">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="i <= (review.Rating || 0) ? 'text-amber-400 fill-amber-400' : 'text-slate-200'" />
                  </div>
                </div>
                
                <div class="text-slate-600 leading-relaxed relative">
                  <p :class="expandedReview !== review.review_id ? 'line-clamp-4' : ''">
                    {{ getReviewText(review) }}
                  </p>
                  <button 
                    v-if="getReviewText(review).length > 200" 
                    @click="expandedReview = expandedReview === review.review_id ? null : review.review_id"
                    class="mt-4 text-(--brand-ink) font-bold text-sm flex items-center gap-1 hover:underline outline-hidden"
                  >
                    {{ expandedReview === review.review_id ? 'Read Less' : 'Read Full Review' }}
                    <UIcon :name="expandedReview === review.review_id ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" class="size-4" />
                  </button>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <!-- Details Column -->
            <div>
              <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-6">Our Location</h2>
              <h3 class="text-3xl font-bold text-slate-900 mb-10">Visit Our Phoenix Office</h3>
              
              <div class="space-y-12">
                <div class="flex gap-6">
                  <div class="size-12 shrink-0 bg-white shadow-sm rounded-lg flex items-center justify-center border border-slate-200">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-2">Address</h4>
                    <p class="text-slate-600 mb-4 text-lg">
                      {{ b.street }}<br />
                      {{ b.city }}, {{ b.state }} {{ b.zip }}<br />
                      <span class="text-sm text-slate-500 font-medium">{{ b.borough }}</span>
                    </p>
                    <UButton :href="directionsUrl" target="_blank" variant="solid" class="bg-(--brand) text-white font-bold px-6">
                      Get Directions
                    </UButton>
                  </div>
                </div>

                <div v-if="b.phone" class="flex gap-6">
                  <div class="size-12 shrink-0 bg-white shadow-sm rounded-lg flex items-center justify-center border border-slate-200">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="text-lg font-bold text-slate-900 mb-2">Phone</h4>
                    <p class="text-slate-600 text-lg mb-2">{{ b.phone }}</p>
                    <p class="text-sm text-slate-500">Contact us directly for general enquiries or appointment scheduling.</p>
                  </div>
                </div>

                <div class="flex gap-6">
                  <div class="size-12 shrink-0 bg-white shadow-sm rounded-lg flex items-center justify-center border border-slate-200">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div class="w-full">
                    <h4 class="text-lg font-bold text-slate-900 mb-2">Opening Hours</h4>
                    <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-xs max-w-sm">
                      <div v-if="Object.keys(b.hours).length > 0" class="space-y-3">
                        <div v-for="(hours, day) in b.hours" :key="day" class="flex justify-between text-sm py-1 border-b border-slate-50 last:border-0" :class="{ 'font-bold text-(--brand-ink)': todayDay === day }">
                          <span class="text-slate-500">{{ day }}</span>
                          <span class="text-slate-900">{{ hours }}</span>
                        </div>
                      </div>
                      <div v-else class="text-slate-600 py-2 italic">
                        Please contact us to schedule an appointment during our business hours.
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Column -->
            <div class="h-full min-h-[500px] bg-slate-200 rounded-3xl overflow-hidden shadow-inner relative">
              <iframe
                v-if="mapUrl"
                :src="mapUrl"
                class="absolute inset-0 w-full h-full grayscale-[0.3]"
                style="border:0"
                allowfullscreen="true"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center text-slate-500">
                <UIcon name="i-lucide-map" class="size-16 mb-4 opacity-20" />
                <p>Map view is currently unavailable for this address.</p>
                <UButton :href="directionsUrl" target="_blank" variant="outline" class="mt-4">
                  Open in Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-(--brand-ink) uppercase tracking-[0.2em] mb-4">Questions</h2>
            <h3 class="text-3xl font-bold text-slate-900">Frequently Asked Questions</h3>
          </div>
          
          <div class="space-y-4">
            <details class="group bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-xs transition-all hover:border-slate-300">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900 select-none">
                How do I schedule a consultation?
                <UIcon name="i-lucide-plus" class="size-5 transition-transform group-open:rotate-45" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                You can schedule a consultation by calling our Phoenix office directly at {{ b.phone }}. We will discuss your legal matter briefly to ensure we are the right firm for your needs and then set up a detailed appointment.
              </div>
            </details>

            <details class="group bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-xs transition-all hover:border-slate-300">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900 select-none">
                Where is the office located?
                <UIcon name="i-lucide-plus" class="size-5 transition-transform group-open:rotate-45" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Our office is located at {{ b.street }} in Phoenix, AZ. We are situated in Paradise Valley Village within the Unit 3031 suite. Wheelchair accessible entrance and parking are available.
              </div>
            </details>

            <details v-if="activeAttributes.some(a => a.name.includes('Wheelchair'))" class="group bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-xs transition-all hover:border-slate-300">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900 select-none">
                Is the office wheelchair accessible?
                <UIcon name="i-lucide-plus" class="size-5 transition-transform group-open:rotate-45" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Yes, Troncellito Law is fully wheelchair accessible. We have accessible entrances and a wheelchair accessible parking lot to ensure all our clients can visit us comfortably.
              </div>
            </details>

            <details class="group bg-white border border-slate-200 rounded-2xl overflow-hidden shadow-xs transition-all hover:border-slate-300">
              <summary class="flex items-center justify-between p-6 cursor-pointer list-none font-bold text-slate-900 select-none">
                What practice areas do you specialize in?
                <UIcon name="i-lucide-plus" class="size-5 transition-transform group-open:rotate-45" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                Troncellito Law focuses on various legal matters including Business Law, strategic negotiations, and general legal counsel. We assist clients with entity formation, operational filings, and dispute resolution.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Final Contact Form -->
      <section id="contact" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20 items-start">
            <div>
              <h2 class="text-sm font-bold text-blue-400 uppercase tracking-[0.2em] mb-6">Contact Us</h2>
              <h3 class="text-4xl md:text-5xl font-bold mb-8">Professional Counsel is a Call Away</h3>
              <p class="text-xl text-slate-400 mb-12 leading-relaxed">
                Ready to take the next step in your legal journey? We are here to provide the support and representation you deserve. Reach out via phone or visit our Phoenix office.
              </p>
              
              <div class="space-y-6">
                <div class="flex items-center gap-4 text-lg">
                  <div class="size-10 bg-white/10 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-5 text-white" />
                  </div>
                  <span>{{ b.phone }}</span>
                </div>
                <div class="flex items-center gap-4 text-lg">
                  <div class="size-10 bg-white/10 rounded-full flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-white" />
                  </div>
                  <span>{{ b.street }}, {{ b.city }}, {{ b.state }}</span>
                </div>
              </div>
            </div>

            <div class="bg-white p-10 rounded-3xl text-slate-900 shadow-2xl">
              <h4 class="text-2xl font-bold mb-2">Request Information</h4>
              <p class="text-slate-500 mb-8">Call us directly at <span class="font-bold text-(--brand-ink)">{{ b.phone }}</span> for the fastest response.</p>
              
              <div class="space-y-6">
                <p class="p-6 bg-slate-50 border border-slate-100 rounded-xl text-slate-600">
                  To ensure quality representation and professional integrity, we prefer to conduct initial discussions via phone. This allows us to gather the necessary context for your case immediately.
                </p>
                <UButton :href="`tel:${b.phone}`" block size="xl" class="bg-(--brand) text-white h-16 font-bold text-lg">
                  Call {{ b.phone }} Now
                </UButton>
                <UButton :href="directionsUrl" target="_blank" block size="xl" variant="outline" class="h-16 font-bold border-2">
                  Visit Our Office
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-white py-16">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-3 gap-12 mb-16">
          <div class="col-span-1 md:col-span-1">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) flex items-center justify-center rounded shadow-md">
                <UIcon name="i-lucide-scale" class="size-5 text-white" />
              </div>
              <span class="text-xl font-bold tracking-tight">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 leading-relaxed mb-6">
              A professional legal firm based in Phoenix, AZ, dedicated to strategic advocacy and client-focused counsel.
            </p>
          </div>
          <div>
            <h5 class="font-bold text-sm uppercase tracking-widest mb-6 text-slate-200">Links</h5>
            <ul class="space-y-4 text-slate-400">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h5 class="font-bold text-sm uppercase tracking-widest mb-6 text-slate-200">Contact</h5>
            <p class="text-slate-400 mb-4">{{ b.address }}</p>
            <p class="text-slate-400 font-bold mb-1">{{ b.phone }}</p>
            <p class="text-xs text-slate-500 mt-6 italic">Member of the Phoenix legal community.</p>
          </div>
        </div>
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row items-center justify-between gap-6 text-sm text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <span v-if="activeAttributes.some(a => a.name.includes('Wheelchair'))" class="flex items-center gap-1">
              <UIcon name="i-lucide-accessibility" class="size-4" />
              Accessible Entrance
            </span>
            <span>Phoenix, AZ</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 flex gap-3 shadow-2xl pb-[calc(12px+env(safe-area-inset-bottom))]">
      <UButton v-if="b.phone" :href="`tel:${b.phone}`" block class="grow bg-(--brand) text-white h-12 font-bold shadow-lg">
        <UIcon name="i-lucide-phone" class="size-5 mr-2" />
        Call Firm
      </UButton>
      <UButton v-if="b.address" :href="directionsUrl" target="_blank" block class="grow border-2 font-bold h-12 shadow-sm">
        <UIcon name="i-lucide-map" class="size-5 mr-2" />
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Custom variable usage for Tailwind v4 */
:root {
  --brand: #1e3a8a;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Ensure no horizontal overflow */
.min-h-dvh {
  overflow-x: hidden;
}

/* Custom transitions */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}

/* Accessibility: Visible focus rings */
a:focus-visible, 
button:focus-visible {
  outline: 2px solid var(--brand-ink);
  outline-offset: 2px;
}
</style>
