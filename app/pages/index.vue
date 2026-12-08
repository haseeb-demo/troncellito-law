

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { 
  definePageMeta, 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness,
  defineWebPage,
  defineOgImage
} from '#imports'

/**
 * PAGE CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

/**
 * DATA FETCHING & NORMALIZATION
 */
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source for business facts
const b = computed(() => liveData.value || null)

// Helpers for data safety
function cleanStr(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

function getSafeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

// Brand Colors Configuration
const brandColors = {
  brand: '#1e3a8a',      // Navy Blue
  brandDark: '#172554',  // Deep Navy
  brandSoft: '#eff6ff',  // Light Blue Tint
  brandInk: '#1e3a8a'    // Contrast Text
}

/**
 * SEO & METADATA
 */
const businessName = computed(() => cleanStr(b.value?.title) || 'Troncellito Law')
const businessCity = computed(() => cleanStr(b.value?.complete_address?.city) || 'Phoenix')
const businessCategory = computed(() => cleanStr(b.value?.category) || 'Attorney')

useSeoMeta({
  title: `${businessName.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional legal representation by Troncellito Law. Located in Phoenix, Arizona, providing dedicated attorney services. Accessible office and professional consultation.`,
  ogTitle: `${businessName.value} | Legal Services Phoenix`,
  ogDescription: `Contact Troncellito Law for professional attorney services in Phoenix, AZ. Located at Tatum Blvd.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Structured Data
useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: cleanStr(b.value?.complete_address?.street),
      addressLocality: cleanStr(b.value?.complete_address?.city),
      addressRegion: cleanStr(b.value?.complete_address?.state),
      postalCode: cleanStr(b.value?.complete_address?.postal_code),
      addressCountry: cleanStr(b.value?.complete_address?.country) || 'US',
    },
    geo: {
      latitude: b.value?.latitude || undefined,
      longitude: b.value?.longitude || b.value?.longtitude || undefined,
    },
    telephone: cleanStr(b.value?.phone),
    image: b.value?.thumbnail || undefined,
  })
])

/**
 * STATE MANAGEMENT
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formData = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

/**
 * ACTIONS
 */
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContactSubmit = () => {
  formErrors.value = {}
  
  // Honeypot check
  if (formData.value.website) {
    formStatus.value = 'success'
    return
  }

  // Validation
  if (!formData.value.name.trim()) formErrors.value.name = 'Name is required'
  if (!formData.value.email.trim() || !formData.value.email.includes('@')) {
    formErrors.value.email = 'Valid email is required'
  }
  if (!formData.value.message.trim()) formErrors.value.message = 'Message is required'

  if (Object.keys(formErrors.value).length > 0) return

  formStatus.value = 'sending'

  // Construct mailto
  const recipient = cleanStr(b.value?.emails?.[0]) || 'info@example.com' // Using actual if present, else example as fallback
  const subject = encodeURIComponent(`Enquiry from ${formData.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${formData.value.name}\n` +
    `Email: ${formData.value.email}\n` +
    `Phone: ${formData.value.phone || 'Not provided'}\n\n` +
    `Message:\n${formData.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

/**
 * COMPUTED SECTIONS DATA
 */
const highlights = computed(() => {
  const items = []
  if (businessCategory.value) items.push({ label: 'Practice', val: businessCategory.value, icon: 'i-lucide-briefcase' })
  if (businessCity.value) items.push({ label: 'Location', val: businessCity.value, icon: 'i-lucide-map-pin' })
  
  const accessibility = getSafeArray<any>(b.value?.about).find(g => g.id === 'accessibility')
  const hasWheelchair = accessibility?.options?.find((o: any) => o.enabled && o.name.toLowerCase().includes('wheelchair'))
  if (hasWheelchair) items.push({ label: 'Access', val: 'Wheelchair Accessible', icon: 'i-lucide-accessibility' })
  
  return items
})

const googleMapsUrl = computed(() => {
  const address = cleanStr(b.value?.address)
  if (!address) return ''
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_API_KEY_IF_NEEDED&q=${encodeURIComponent(address)}`
})

const directionsUrl = computed(() => {
  const address = cleanStr(b.value?.address)
  if (!address) return ''
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address)}`
})

const faqs = computed(() => [
  {
    q: "Where is Troncellito Law located?",
    a: `We are located at ${b.value?.address || 'Phoenix, AZ'}. Our office is in the Paradise Valley Village area.`
  },
  {
    q: "Is the office wheelchair accessible?",
    a: "Yes, our office features a wheelchair accessible entrance and parking lot to accommodate all clients."
  },
  {
    q: "What services does Troncellito Law provide?",
    a: "We provide professional legal representation and attorney services tailored to your specific legal needs."
  },
  {
    q: "How can I schedule a consultation?",
    a: "You can reach us by phone at (602) 374-2154 or send an enquiry through our contact form."
  }
])
</script>

<template>
  <div 
    class="min-h-screen bg-white font-sans text-slate-900"
    :style="{
      '--brand': brandColors.brand,
      '--brand-dark': brandColors.brandDark,
      '--brand-soft': brandColors.brandSoft,
      '--brand-ink': brandColors.brandInk
    }"
  >
    <!-- Skip to Content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 bg-(--brand) text-white px-4 py-2 rounded-md z-50">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center">
          <span class="text-2xl font-serif font-bold tracking-tight text-slate-900">
            {{ businessName }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            v-if="b?.phone" 
            :to="`tel:${b.phone}`"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6"
            size="lg"
          >
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Open menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="md:hidden bg-white border-b border-slate-100 px-4 py-6 flex flex-col gap-4 shadow-xl"
        >
          <a href="#about" @click="closeMenu" class="text-lg font-medium py-2">About</a>
          <a href="#services" @click="closeMenu" class="text-lg font-medium py-2">Services</a>
          <a href="#location" @click="closeMenu" class="text-lg font-medium py-2">Location</a>
          <a href="#contact" @click="closeMenu" class="text-lg font-medium py-2">Contact</a>
          <UButton 
            v-if="b?.phone" 
            :to="`tel:${b.phone}`"
            block
            class="bg-(--brand) text-white mt-2"
            size="xl"
          >
            Call {{ b.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative bg-slate-50 py-20 lg:py-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <UBadge v-if="businessCategory" variant="subtle" class="mb-4 bg-(--brand-soft) text-(--brand-ink) ring-0 uppercase tracking-widest text-xs px-3 py-1 font-bold">
                {{ businessCategory }}
              </UBadge>
              <h1 class="text-5xl lg:text-7xl font-serif font-bold text-slate-900 leading-tight mb-6 text-balance">
                Professional Legal Advocacy in {{ businessCity }}
              </h1>
              <p class="text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
                Troncellito Law provides dedicated and professional attorney services from our centrally located office in Phoenix. We are committed to representing your interests with integrity and diligence.
              </p>
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton 
                  v-if="b?.phone"
                  :to="`tel:${b.phone}`"
                  size="xl"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 h-14"
                >
                  <template #leading>
                    <UIcon name="i-lucide-phone" />
                  </template>
                  Contact us Today
                </UButton>
                <UButton 
                  to="#contact"
                  variant="outline"
                  size="xl"
                  class="border-slate-300 text-slate-700 hover:bg-slate-100 font-semibold px-8 h-14"
                >
                  Request Consultation
                </UButton>
              </div>
            </div>
            
            <div class="relative hidden lg:block">
              <div class="aspect-square bg-slate-200 rounded-2xl overflow-hidden shadow-2xl relative group">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail"
                  :alt="businessName"
                  class="w-full h-full object-cover grayscale-25 group-hover:grayscale-0 transition-all duration-700"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="w-full h-full bg-linear-to-br from-slate-200 to-slate-300 flex items-center justify-center">
                  <UIcon name="i-lucide-scale" class="size-32 text-slate-400" />
                </div>
                <div class="absolute inset-0 bg-slate-900/10 mix-blend-multiply"></div>
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl border border-slate-100">
                <div class="flex items-center gap-4">
                  <div class="bg-(--brand-soft) p-3 rounded-lg">
                    <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand-ink)" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-900 uppercase tracking-wide">Professional</div>
                    <div class="text-xs text-slate-500">Legal Representation</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8 py-10">
            <div v-for="item in highlights" :key="item.label" class="flex flex-col items-center text-center lg:items-start lg:text-left">
              <div class="flex items-center gap-3 mb-1">
                <UIcon :name="item.icon" class="size-5 text-(--brand-ink)" />
                <span class="text-xs font-bold text-slate-400 uppercase tracking-widest">{{ item.label }}</span>
              </div>
              <div class="text-lg font-semibold text-slate-800">{{ item.val }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl lg:text-4xl font-serif font-bold text-slate-900 mb-8 leading-tight">
                About Troncellito Law
              </h2>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  Troncellito Law is a professional legal practice based in Phoenix, Arizona. Operating out of the Paradise Valley Village area, our firm focuses on providing clear, competent, and ethical legal advocacy for our clients.
                </p>
                <p>
                  We understand that legal matters can be complex and stressful. Our mission is to offer professional attorney services that prioritize your goals and legal standing. Whether you require consultation or active representation, we are here to assist with professional integrity.
                </p>
              </div>
              
              <div class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-center gap-3 p-4 bg-slate-50 rounded-lg border border-slate-100">
                  <UIcon name="i-lucide-check-circle" class="text-green-600" />
                  <span class="font-medium">Professional Consultation</span>
                </div>
                <div class="flex items-center gap-3 p-4 bg-slate-50 rounded-lg border border-slate-100">
                  <UIcon name="i-lucide-check-circle" class="text-green-600" />
                  <span class="font-medium">Ethical Practice</span>
                </div>
              </div>
            </div>
            
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200">
              <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                <UIcon name="i-lucide-building" class="text-(--brand-ink)" />
                Our Facility
              </h3>
              <p class="text-slate-600 mb-8">
                Our office is conveniently located and fully equipped to handle client meetings with privacy and accessibility in mind.
              </p>
              <ul class="space-y-4">
                <li v-for="access in getSafeArray<any>(b?.about).find(g => g.id === 'accessibility')?.options?.filter((o:any) => o.enabled)" :key="access.name" class="flex items-start gap-3">
                  <div class="mt-1 size-5 bg-green-100 rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-3 text-green-700" />
                  </div>
                  <span class="text-slate-700 font-medium">{{ access.name }}</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Band -->
      <section class="bg-(--brand) py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl font-serif font-bold text-white mb-6">Need Professional Legal Assistance?</h2>
          <p class="text-xl text-blue-100 mb-8 max-w-2xl mx-auto">
            Contact us today to discuss your case and find out how Troncellito Law can represent you.
          </p>
          <UButton 
            v-if="b?.phone" 
            :to="`tel:${b.phone}`"
            size="xl"
            class="bg-white text-(--brand-ink) hover:bg-slate-100 font-bold px-10 h-14"
          >
            Call (602) 374-2154
          </UButton>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl lg:text-4xl font-serif font-bold text-slate-900 mb-4">Legal Services</h2>
            <p class="text-lg text-slate-600">
              Dedicated legal representation tailored to the unique needs of our clients in Phoenix.
            </p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-xl shadow-sm border border-slate-100">
              <div class="bg-(--brand-soft) size-14 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-gavel" class="size-8 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Legal Consultation</h3>
              <p class="text-slate-600 mb-6">
                Professional consultation sessions to evaluate your legal position and provide actionable advice.
              </p>
            </div>
            
            <div class="bg-white p-8 rounded-xl shadow-sm border border-slate-100">
              <div class="bg-(--brand-soft) size-14 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-scale" class="size-8 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Professional Advocacy</h3>
              <p class="text-slate-600 mb-6">
                Strategic representation and advocacy for individuals and businesses across various legal matters.
              </p>
            </div>
            
            <div class="bg-white p-8 rounded-xl shadow-sm border border-slate-100">
              <div class="bg-(--brand-soft) size-14 rounded-lg flex items-center justify-center mb-6">
                <UIcon name="i-lucide-file-text" class="size-8 text-(--brand-ink)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Case Representation</h3>
              <p class="text-slate-600 mb-6">
                Diligent management of legal paperwork and court representation focused on achieving fair outcomes.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours Section -->
      <section id="location" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Map and Info -->
            <div>
              <h2 class="text-3xl font-serif font-bold text-slate-900 mb-8">Location & Contact</h2>
              
              <div class="bg-slate-50 rounded-2xl p-8 mb-8 border border-slate-200">
                <div class="flex items-start gap-4 mb-6">
                  <div class="bg-white p-3 rounded-lg shadow-sm">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Office Address</h4>
                    <p class="text-slate-600">{{ b?.address }}</p>
                    <p class="text-sm text-slate-500 mt-1">{{ b?.complete_address?.borough }}</p>
                  </div>
                </div>
                
                <div class="flex items-start gap-4 mb-6" v-if="b?.phone">
                  <div class="bg-white p-3 rounded-lg shadow-sm">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Phone Number</h4>
                    <p class="text-slate-600">{{ b.phone }}</p>
                  </div>
                </div>
                
                <UButton 
                  v-if="directionsUrl"
                  :to="directionsUrl"
                  target="_blank"
                  block
                  class="bg-(--brand) text-white font-bold h-12"
                >
                  <template #leading>
                    <UIcon name="i-lucide-navigation" />
                  </template>
                  Get Directions
                </UButton>
              </div>

              <!-- Opening Hours Table Omitted if Empty, showing professional fallback if b.open_hours exists -->
              <div class="overflow-hidden border border-slate-100 rounded-xl" v-if="Object.keys(b?.open_hours || {}).length > 0">
                <table class="w-full text-sm text-left">
                  <thead class="bg-slate-50 text-slate-500 uppercase text-xs tracking-wider">
                    <tr>
                      <th class="px-6 py-3 font-bold">Day</th>
                      <th class="px-6 py-3 font-bold">Hours</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    <tr 
                      v-for="(hours, day) in b?.open_hours" 
                      :key="day"
                      :class="{'bg-blue-50/50 font-bold': todayDay === day}"
                    >
                      <td class="px-6 py-4 text-slate-900">{{ day }}</td>
                      <td class="px-6 py-4 text-slate-600">{{ hours || 'Closed' }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>

            <!-- Visual Map Placeholder -->
            <div class="h-[500px] bg-slate-100 rounded-2xl overflow-hidden relative border border-slate-200">
              <img 
                v-if="b?.thumbnail"
                :src="b.thumbnail"
                alt="Map View"
                class="w-full h-full object-cover opacity-50 blur-sm"
                loading="lazy"
              />
              <div class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center">
                <UIcon name="i-lucide-map-pin" class="size-16 text-(--brand-ink) mb-4" />
                <h4 class="text-xl font-bold text-slate-900 mb-2">{{ businessName }}</h4>
                <p class="text-slate-600 mb-6 max-w-xs">{{ b?.address }}</p>
                <UButton 
                  v-if="directionsUrl"
                  :to="directionsUrl"
                  target="_blank"
                  class="bg-white text-slate-900 border border-slate-200"
                >
                  View on Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-serif font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <UAccordion 
            :items="faqs.map(f => ({ label: f.q, content: f.a }))" 
            color="white"
            variant="ghost"
            class="space-y-4"
          >
            <template #default="{ item, open }">
              <UButton
                color="white"
                variant="ghost"
                class="w-full flex items-center justify-between py-4 text-left font-bold text-lg border-b border-slate-200 rounded-none hover:bg-slate-100"
              >
                {{ item.label }}
                <UIcon :name="open ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'" />
              </UButton>
            </template>
            <template #item="{ item }">
              <div class="p-4 text-slate-600 leading-relaxed bg-white rounded-b-lg border-x border-b border-slate-100">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-3xl shadow-2xl overflow-hidden border border-slate-100">
            <div class="grid lg:grid-cols-2">
              <div class="bg-(--brand) p-12 lg:p-16 text-white flex flex-col justify-between">
                <div>
                  <h2 class="text-4xl font-serif font-bold mb-8">Get In Touch</h2>
                  <p class="text-blue-100 text-lg mb-12 leading-relaxed">
                    Have questions about a legal matter? Contact us to enquire about our services. We are here to provide the professional advocacy you need.
                  </p>
                  
                  <div class="space-y-8">
                    <div class="flex items-center gap-4">
                      <div class="bg-white/10 p-3 rounded-lg"><UIcon name="i-lucide-phone" class="size-6" /></div>
                      <span class="text-xl font-medium">{{ b?.phone }}</span>
                    </div>
                    <div class="flex items-center gap-4">
                      <div class="bg-white/10 p-3 rounded-lg"><UIcon name="i-lucide-map-pin" class="size-6" /></div>
                      <span class="text-lg">{{ b?.address }}</span>
                    </div>
                  </div>
                </div>
                
                <div class="mt-16 pt-8 border-t border-white/10 text-blue-200 text-sm">
                  Troncellito Law &copy; {{ new Date().getFullYear() }} — Professional Attorney Services.
                </div>
              </div>
              
              <div class="p-12 lg:p-16">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="formData.website" type="text" tabindex="-1" autocomplete="off">
                  </div>

                  <div>
                    <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name</label>
                    <input 
                      id="name" 
                      v-model="formData.name" 
                      type="text" 
                      required
                      autocomplete="name"
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-red-500">{{ formErrors.name }}</p>
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div>
                      <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address</label>
                      <input 
                        id="email" 
                        v-model="formData.email" 
                        type="email" 
                        required
                        autocomplete="email"
                        maxlength="254"
                        class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden"
                        :aria-invalid="!!formErrors.email"
                      />
                      <p v-if="formErrors.email" class="mt-1 text-xs text-red-500">{{ formErrors.email }}</p>
                    </div>
                    <div>
                      <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone (Optional)</label>
                      <input 
                        id="phone" 
                        v-model="formData.phone" 
                        type="tel"
                        autocomplete="tel"
                        maxlength="30"
                        class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden"
                      />
                    </div>
                  </div>

                  <div>
                    <label for="message" class="block text-sm font-bold text-slate-700 mb-2">Your Message</label>
                    <textarea 
                      id="message" 
                      v-model="formData.message" 
                      rows="4" 
                      required
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden resize-none"
                    ></textarea>
                    <p v-if="formErrors.message" class="mt-1 text-xs text-red-500">{{ formErrors.message }}</p>
                  </div>

                  <div class="pt-2">
                    <UButton 
                      type="submit"
                      block
                      size="xl"
                      class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14"
                      :loading="formStatus === 'sending'"
                    >
                      Send Message
                    </UButton>
                    <p class="text-xs text-slate-500 mt-4 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <!-- Feedback -->
                  <Transition
                    enter-active-class="transition duration-300 ease-out"
                    enter-from-class="opacity-0 translate-y-2"
                    enter-to-class="opacity-100 translate-y-0"
                  >
                    <div 
                      v-if="formStatus === 'success'" 
                      class="p-4 bg-green-50 border border-green-200 rounded-lg text-green-800 text-center"
                      role="alert"
                      aria-live="polite"
                    >
                      <p class="font-bold mb-1">Email Application Ready</p>
                      <p class="text-sm">Your email app should have opened. If it did not, please contact us directly at {{ b?.emails?.[0] || b?.phone }}.</p>
                    </div>
                  </Transition>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-3 gap-12 mb-12">
          <div>
            <div class="text-2xl font-serif font-bold text-white mb-6">{{ businessName }}</div>
            <p class="mb-6 leading-relaxed">
              Professional attorney providing legal representation in Phoenix, Arizona. Dedicated to excellence and integrity in every case.
            </p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6 uppercase tracking-wider text-sm">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="hover:text-white transition-colors">About Firm</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Find Us</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Enquire</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6 uppercase tracking-wider text-sm">Contact Details</h4>
            <ul class="space-y-4">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="shrink-0 mt-1" />
                <span>{{ b?.address }}</span>
              </li>
              <li v-if="b?.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="shrink-0" />
                <span>{{ b.phone }}</span>
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div v-if="b?.plus_code" class="text-xs opacity-50">Plus Code: {{ b.plus_code }}</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom,12px)] shadow-[0_-4px_10px_rgba(0,0,0,0.05)]">
      <div class="flex gap-4">
        <UButton 
          v-if="b?.phone" 
          :to="`tel:${b.phone}`"
          block
          size="xl"
          class="bg-(--brand) text-white font-bold grow"
        >
          <template #leading>
            <UIcon name="i-lucide-phone" />
          </template>
          Call
        </UButton>
        <UButton 
          v-if="directionsUrl"
          :to="directionsUrl"
          target="_blank"
          block
          size="xl"
          variant="outline"
          class="border-slate-200 text-slate-700 grow"
        >
          <template #leading>
            <UIcon name="i-lucide-map" />
          </template>
          Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Integration */
:root {
  --brand: #1e3a8a;
  --brand-dark: #172554;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

.text-balance { text-wrap: balance; }
.text-pretty { text-wrap: pretty; }

/* Custom Focus Ring */
.focus\:ring-2:focus {
  outline: none;
  box-shadow: 0 0 0 2px white, 0 0 0 4px var(--brand);
}

/* Grayscale adjustment for professional look */
.grayscale-25 {
  filter: grayscale(25%);
}
</style>
