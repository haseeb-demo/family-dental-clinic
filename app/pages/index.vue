<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// SEO & Head Metadata
const businessTitle = computed(() => b.value?.title || 'Family Dental Clinic')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessCity = computed(() => b.value?.complete_address?.city || 'Karachi')
const seoTitle = computed(() => `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`)
const seoDescription = computed(() => `Professional and clean dental care at ${businessTitle.value} located in ${b.value?.complete_address?.borough || businessCity.value}. View reviews, opening hours, and contact details.`)

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription,
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth font-sans text-gray-900 bg-white antialiased'
  }
})

// Mandatory Open Graph Images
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

// Schema.org Structured Data
import { defineLocalBusiness, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address || undefined,
      addressLocality: businessCity,
      postalCode: b.value?.complete_address?.postal_code || undefined,
      addressCountry: b.value?.complete_address?.country || 'PK',
    },
    geo: {
      latitude: b.value?.latitude || 24.8430982,
      longitude: b.value?.longitude || 67.0825004,
    },
    openingHoursSpecification: b.value?.open_hours ? Object.entries(b.value.open_hours).map(([day, times]) => ({
      dayOfWeek: day,
      opens: Array.isArray(times) && times[0] ? times[0].split('–')[0]?.trim() || '05:00' : '05:00',
      closes: Array.isArray(times) && times[0] ? times[0].split('–')[1]?.trim() || '21:00' : '21:00',
    })) : undefined,
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Current Day Highlight for Opening Hours
const currentDay = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()] || ''
  }
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

const handleContactSubmit = () => {
  if (form.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill in all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Input exceeds maximum allowed length.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'

  const recipient = b.value?.emails?.[0] || 'info@familydentalclinic.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const bodyText = `Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone.trim() || 'N/A'}\n\nMessage:\n${message}`
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formErrorMsg.value = ''
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Unable to open email application. Please contact us directly.'
  }
}

// Helpers
const cleanStr = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

const formattedAddress = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanStr(b.value?.address)
  const parts = [
    addr.street,
    addr.borough,
    addr.city,
    addr.postal_code,
    addr.country
  ]
  return parts.filter(Boolean).join(', ')
})

const validReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return reviews.filter(r => r && typeof r.Description === 'string' && r.Description.trim().length > 0)
})

const validImages = computed(() => {
  const imgs = Array.isArray(b.value?.images) ? b.value.images : []
  const thumb = b.value?.thumbnail
  const list = [...imgs]
  if (thumb && !list.includes(thumb)) list.unshift(thumb)
  return list.filter(img => typeof img === 'string' && img.startsWith('http'))
})

const latitudeVal = computed(() => {
  const lat = b.value?.latitude
  return typeof lat === 'number' && Number.isFinite(lat) ? lat : 24.8430982
})

const longitudeVal = computed(() => {
  const lon = b.value?.longitude ?? b.value?.longtitude
  return typeof lon === 'number' && Number.isFinite(lon) ? lon : 67.0825004
})
</script>

<template>
  <div class="min-h-dvh flex flex-col bg-white text-gray-900 selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-800">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-100 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-cyan-600 rounded-lg">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-bold text-xl group-hover:scale-105 transition-transform">
            {{ (b?.title || 'F')[0] }}
          </div>
          <div>
            <span class="font-semibold text-lg text-gray-900 tracking-tight block leading-none">{{ b?.title || 'Family Dental Clinic' }}</span>
            <span class="text-xs text-gray-500 font-medium mt-1 block">{{ b?.category || 'Dental Clinic' }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-gray-900 transition-colors">About</a>
          <a href="#highlights" class="hover:text-gray-900 transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-gray-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-gray-900 transition-colors">Hours</a>
          <a href="#location" class="hover:text-gray-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-gray-900 transition-colors">Contact</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl text-sm font-semibold text-gray-700 bg-gray-50 hover:bg-gray-100 transition-colors focus:outline-hidden focus:ring-2 focus:ring-gray-300">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-gray-500" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand)">
            <span>Get in Touch</span>
            <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-xl text-gray-700 hover:bg-gray-100 focus:outline-hidden focus:ring-2 focus:ring-cyan-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-gray-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="closeMobileMenu" href="#about" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">About</a>
        <a @click="closeMobileMenu" href="#highlights" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Highlights</a>
        <a @click="closeMobileMenu" href="#reviews" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Reviews</a>
        <a @click="closeMobileMenu" href="#hours" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Hours</a>
        <a @click="closeMobileMenu" href="#location" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Location</a>
        <a @click="closeMobileMenu" href="#contact" class="block py-2 text-base font-medium text-gray-700 hover:text-gray-900">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full flex items-center justify-center gap-2 py-3 rounded-xl font-semibold text-gray-700 bg-gray-50">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ b.phone }}</span>
          </a>
          <a @click="closeMobileMenu" href="#contact" class="w-full flex items-center justify-center gap-2 py-3 rounded-xl font-semibold text-white bg-(--brand)">
            <span>Get in Touch</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content" class="flex-grow">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-gray-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="w-4 h-4" />
                <span>{{ b?.category || 'Professional Dental Care' }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-gray-900 tracking-tight text-balance">
                {{ b?.title || 'Family Dental Clinic' }}
              </h1>

              <p class="text-lg sm:text-xl text-gray-600 max-w-2xl mx-auto lg:mx-0 text-pretty font-normal leading-relaxed">
                Dedicated to providing exceptionally clean, well-maintained dental care with proper sterilization protocols and a highly competent professional team in {{ businessCity }}.
              </p>

              <!-- Rating & Review Badge -->
              <div v-if="b?.review_rating" class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center gap-1.5 bg-amber-50 px-3.5 py-2 rounded-xl border border-amber-100">
                  <div class="flex text-amber-400">
                    <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="font-bold text-gray-900 text-sm ml-1">{{ b.review_rating }}.0</span>
                  <span class="text-gray-500 text-sm" v-if="b.review_count">({{ b.review_count }} verified reviews)</span>
                </div>
                <div v-if="formattedAddress" class="flex items-center gap-2 text-sm text-gray-500 bg-gray-50 px-3.5 py-2 rounded-xl border border-gray-100">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-gray-400 shrink-0" />
                  <span class="truncate max-w-xs">{{ b?.complete_address?.borough || businessCity }}</span>
                </div>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md shadow-cyan-600/20 transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand)">
                  <span>Contact Clinic</span>
                  <UIcon name="i-lucide-arrow-right" class="w-5 h-5" />
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl font-semibold text-gray-700 bg-white hover:bg-gray-50 border border-gray-200 transition-all focus:outline-hidden focus:ring-2 focus:ring-gray-200">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-gray-500" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-cyan-100 to-blue-50 rounded-3xl -z-10 blur-xl opacity-70"></div>
                <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-xl border border-gray-100 bg-gray-100 flex items-center justify-center">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="b?.title || 'Clinic'" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="flex flex-col items-center justify-center p-8 text-center text-gray-400">
                    <UIcon name="i-lucide-stethoscope" class="w-16 h-16 text-cyan-600 mb-2 stroke-1" />
                    <span class="text-sm font-medium text-gray-600">{{ b?.title || 'Family Dental Clinic' }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section id="highlights" class="py-12 border-y border-gray-100 bg-gray-50/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-6 bg-white rounded-2xl border border-gray-100 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-3 rounded-xl bg-cyan-50 flex items-center justify-center text-cyan-600">
                <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
              </div>
              <h3 class="text-sm font-medium text-gray-500">Sterilization</h3>
              <p class="text-base font-semibold text-gray-900 mt-1">Strict Protocols</p>
            </div>

            <div class="p-6 bg-white rounded-2xl border border-gray-100 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-3 rounded-xl bg-cyan-50 flex items-center justify-center text-cyan-600">
                <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
              </div>
              <h3 class="text-sm font-medium text-gray-500">Facility</h3>
              <p class="text-base font-semibold text-gray-900 mt-1">Clean & Modern</p>
            </div>

            <div class="p-6 bg-white rounded-2xl border border-gray-100 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-3 rounded-xl bg-cyan-50 flex items-center justify-center text-cyan-600">
                <UIcon name="i-lucide-users" class="w-5 h-5" />
              </div>
              <h3 class="text-sm font-medium text-gray-500">Staff</h3>
              <p class="text-base font-semibold text-gray-900 mt-1">Competent Team</p>
            </div>

            <div class="p-6 bg-white rounded-2xl border border-gray-100 shadow-xs">
              <div class="w-10 h-10 mx-auto mb-3 rounded-xl bg-cyan-50 flex items-center justify-center text-cyan-600">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <h3 class="text-sm font-medium text-gray-500">Location</h3>
              <p class="text-base font-semibold text-gray-900 mt-1 truncate px-2">{{ b?.complete_address?.borough || businessCity }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase">About Our Practice</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">
                Committed to your dental health and comfort
              </h2>
              <p class="text-gray-600 text-base sm:text-lg leading-relaxed">
                {{ b?.description || `Located in ${formattedAddress || businessCity}, Family Dental Clinic provides professional dental care with an emphasis on cleanliness, safety, and patient comfort.` }}
              </p>
              <p class="text-gray-600 text-base leading-relaxed">
                Our clinic maintains proper sterilization protocols and features a competent staff ready to assist you with your dental care needs.
              </p>

              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-cyan-50 text-cyan-600 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Proper Sterilization</h3>
                    <p class="text-sm text-gray-500">Strict hygiene protocols for your safety.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-cyan-50 text-cyan-600 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-gray-900">Competent Staff</h3>
                    <p class="text-sm text-gray-500">Experienced professionals dedicated to care.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gray-50 p-8 sm:p-10 rounded-3xl border border-gray-100 space-y-6">
                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-(--brand) text-white flex items-center justify-center font-bold text-xl">
                    <UIcon name="i-lucide-award" class="w-6 h-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-gray-900">Patient Satisfaction</h3>
                    <p class="text-sm text-gray-500">Rated {{ b?.review_rating || 5 }}.0 out of 5 stars</p>
                  </div>
                </div>
                <blockquote class="text-gray-700 italic border-l-2 border-(--brand) pl-4 py-1">
                  "The facility is exceptionally clean and well-maintained, with proper sterilization protocols in place and a highly competent staff."
                </blockquote>
                <p class="text-xs text-gray-400 font-medium">— Verified Patient Review</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section class="py-24 bg-gray-50/50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase">Our Expertise</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">Dental Clinic Services</h2>
            <p class="text-gray-600 text-base">Comprehensive dental care delivered with precision and attention to hygiene.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-50 flex items-center justify-center text-cyan-600">
                <UIcon name="i-lucide-activity" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">General Checkups</h3>
              <p class="text-gray-600 text-sm leading-relaxed">Routine examinations and preventive care to maintain your long-term dental health.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-50 flex items-center justify-center text-cyan-600">
                <UIcon name="i-lucide-shield" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Sterilization & Safety</h3>
              <p class="text-gray-600 text-sm leading-relaxed">Rigorous infection control and sterilization standards ensuring a safe environment for every visitor.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-50 flex items-center justify-center text-cyan-600">
                <UIcon name="i-lucide-user-check" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">Patient Consultation</h3>
              <p class="text-gray-600 text-sm leading-relaxed">Attentive consultations with our competent staff addressing your individual dental care concerns.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="validImages.length >= 3" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase">Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">Clinic & Facility</h2>
            <p class="text-gray-600 text-base">A glimpse into our clean and professional environment.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in validImages.slice(0, 6)" :key="idx" class="aspect-4/3 rounded-2xl overflow-hidden shadow-xs border border-gray-100 bg-gray-100">
              <img 
                :src="img" 
                :alt="`${b?.title || 'Clinic'} photo ${idx + 1}`" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-gray-50/50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4">
              <span class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase">Testimonials</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">Selected patient reviews</h2>
              <p class="text-gray-600 text-base">Read feedback from patients who have visited our clinic.</p>
            </div>
            <div v-if="b?.review_rating" class="flex items-center gap-3 bg-white px-6 py-4 rounded-2xl border border-gray-100 shadow-xs">
              <div class="text-3xl font-extrabold text-gray-900">{{ b.review_rating }}.0</div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="w-4 h-4 fill-current" />
                </div>
                <div class="text-xs text-gray-500 mt-0.5" v-if="b?.review_count">Based on {{ b.review_count }} reviews</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(review, index) in validReviews" :key="review.review_id || index" class="bg-white p-8 rounded-2xl border border-gray-100 shadow-xs flex flex-col justify-between space-y-4">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="n in (review.Rating || 5)" :key="n" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-gray-400">{{ review.When || 'Recent' }}</span>
                </div>
                <p class="text-gray-700 text-sm leading-relaxed italic">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-gray-50">
                <div class="w-10 h-10 rounded-full bg-cyan-50 text-cyan-700 font-bold flex items-center justify-center text-sm shrink-0">
                  {{ review.Name ? review.Name[0] : 'P' }}
                </div>
                <div>
                  <h3 class="text-sm font-semibold text-gray-900">{{ review.Name || 'Patient' }}</h3>
                  <span class="text-xs text-gray-400 block">Verified Google Review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase">Schedule</span>
              <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">Opening Hours</h2>
              <p class="text-gray-600 text-base leading-relaxed">
                We are open throughout the week to accommodate your schedule. Please feel free to reach out or visit us during our working hours.
              </p>
              <div v-if="b?.phone" class="pt-2">
                <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-cyan-700 font-semibold hover:underline">
                  <UIcon name="i-lucide-phone" class="w-4 h-4" />
                  <span>Call us at {{ b.phone }}</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-gray-50 p-8 sm:p-10 rounded-3xl border border-gray-100 shadow-xs">
                <div v-if="b?.open_hours" class="space-y-4">
                  <div 
                    v-for="(times, day) in b.open_hours" 
                    :key="day" 
                    class="flex items-center justify-between py-3 border-b border-gray-200/60 last:border-0"
                    :class="{ 'bg-cyan-50/60 px-4 -mx-4 rounded-xl': currentDay === day }"
                  >
                    <span class="font-medium text-gray-900 flex items-center gap-2">
                      <span>{{ day }}</span>
                      <span v-if="currentDay === day" class="text-xs bg-cyan-600 text-white px-2 py-0.5 rounded-md font-normal">Today</span>
                    </span>
                    <span class="text-gray-600 font-medium text-sm">
                      {{ Array.isArray(times) ? times.join(', ') : 'Closed' }}
                    </span>
                  </div>
                </div>
                <div v-else class="text-gray-500 text-center py-6">
                  Opening hours not currently specified. Please contact us directly.
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="formattedAddress" id="location" class="py-24 bg-gray-50/50 border-t border-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase">Find Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">Our Location</h2>
            <p class="text-gray-600 text-base">{{ formattedAddress }}</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-3xl border border-gray-100 shadow-xs">
              <div class="flex items-start gap-4">
                <div class="w-10 h-10 rounded-xl bg-cyan-50 flex items-center justify-center text-cyan-600 shrink-0 mt-1">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                </div>
                <div>
                  <h3 class="font-bold text-gray-900">Address</h3>
                  <p class="text-sm text-gray-600 mt-1 leading-relaxed">{{ formattedAddress }}</p>
                </div>
              </div>

              <div v-if="b?.phone" class="flex items-start gap-4 pt-4 border-t border-gray-100">
                <div class="w-10 h-10 rounded-xl bg-cyan-50 flex items-center justify-center text-cyan-600 shrink-0 mt-1">
                  <UIcon name="i-lucide-phone" class="w-5 h-5" />
                </div>
                <div>
                  <h3 class="font-bold text-gray-900">Phone</h3>
                  <a :href="`tel:${b.phone}`" class="text-sm text-cyan-700 hover:underline mt-1 block font-medium">{{ b.phone }}</a>
                </div>
              </div>

              <div v-if="b?.link" class="pt-4">
                <a 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs"
                >
                  <UIcon name="i-lucide-external-link" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-96 rounded-3xl overflow-hidden border border-gray-100 shadow-xs bg-gray-100">
              <iframe
                class="w-full h-full border-0"
                loading="lazy"
                :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(formattedAddress)}`"
                allowfullscreen
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section & Form -->
      <section id="contact" class="py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold tracking-wider text-(--brand-ink) uppercase">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold text-gray-900 tracking-tight">Contact Us</h2>
            <p class="text-gray-600 text-base">Have questions or want to reach out? Send us a message or contact us directly.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-gray-50 p-8 rounded-3xl border border-gray-100 space-y-6">
                <h3 class="text-xl font-bold text-gray-900">Contact Information</h3>
                
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="w-10 h-10 rounded-xl bg-white flex items-center justify-center text-cyan-600 shadow-xs">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs text-gray-400 block">Phone</span>
                    <a :href="`tel:${b.phone}`" class="text-sm font-semibold text-gray-900 hover:text-cyan-700">{{ b.phone }}</a>
                  </div>
                </div>

                <div v-if="formattedAddress" class="flex items-center gap-4">
                  <div class="w-10 h-10 rounded-xl bg-white flex items-center justify-center text-cyan-600 shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs text-gray-400 block">Location</span>
                    <span class="text-sm font-semibold text-gray-900">{{ formattedAddress }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="w-10 h-10 rounded-xl bg-white flex items-center justify-center text-cyan-600 shadow-xs">
                    <UIcon name="i-lucide-clock" class="w-5 h-5" />
                  </div>
                  <div>
                    <span class="text-xs text-gray-400 block">Status</span>
                    <span class="text-sm font-semibold text-emerald-600">Open Daily (See Hours)</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-3xl border border-gray-100 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-gray-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      placeholder="John Doe"
                      class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-gray-50/50"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-gray-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="john@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-gray-50/50"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-gray-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="form.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 1234567"
                    class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-gray-50/50"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-gray-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4"
                    maxlength="2000"
                    placeholder="How can we help you?"
                    class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-gray-50/50"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm space-y-1" aria-live="polite">
                  <p class="font-semibold">Your email application should have opened.</p>
                  <p>If it did not, contact us directly at <span class="underline">info@familydentalclinic.example</span> or call <span class="font-medium">{{ b?.phone }}</span>.</p>
                </div>

                <div class="space-y-3 pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 px-6 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md shadow-cyan-600/20 transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand) disabled:opacity-50"
                  >
                    Send Message
                  </button>
                  <p class="text-xs text-gray-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white pt-16 pb-24 border-t border-gray-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-gray-800">
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-(--brand) flex items-center justify-center text-white font-bold text-xl">
                {{ (b?.title || 'F')[0] }}
              </div>
              <span class="font-bold text-lg text-white tracking-tight">{{ b?.title || 'Family Dental Clinic' }}</span>
            </div>
            <p class="text-gray-400 text-sm max-w-sm leading-relaxed">
              Professional dental care providing proper sterilization protocols, clean facilities, and dedicated patient support in {{ businessCity }}.
            </p>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2.5 text-sm text-gray-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider">Contact Info</h3>
            <ul class="space-y-3 text-sm text-gray-400">
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="w-4 h-4 text-cyan-400 shrink-0" />
                <a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a>
              </li>
              <li v-if="formattedAddress" class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-cyan-400 shrink-0 mt-0.5" />
                <span class="leading-relaxed">{{ formattedAddress }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ b?.title || 'Family Dental Clinic' }}. All rights reserved.</p>
          <p>Professional dental clinic services.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-gray-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold text-gray-700 bg-gray-100 hover:bg-gray-200 text-sm">
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-gray-600" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) text-sm shadow-xs">
        <UIcon name="i-lucide-mail" class="w-4 h-4" />
        <span>Contact</span>
      </a>
    </div>
  </div>
</template>
