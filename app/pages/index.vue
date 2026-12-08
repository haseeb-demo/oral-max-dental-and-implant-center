<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Defensive helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Business data computed properties
const title = computed(() => cleanString(b.value?.title) || 'Dental & Implant Center')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const phone = computed(() => cleanString(b.value?.phone))
const rawAddress = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const country = computed(() => cleanString(b.value?.complete_address?.country) || 'PK')
const thumbnail = computed(() => cleanString(b.value?.thumbnail))
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 4)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5.0)

const addressObj = computed(() => b.value?.complete_address || {})
const fullAddressString = computed(() => {
  const parts = [
    cleanString(addressObj.value.street),
    cleanString(addressObj.value.borough),
    cleanString(addressObj.value.city),
    cleanString(addressObj.value.state),
    cleanString(addressObj.value.country)
  ].filter(Boolean)
  return parts.join(', ') || rawAddress.value || 'Karachi, Pakistan'
})

const lat = computed(() => safeNumber(b.value?.latitude) || 24.881225)
const lon = computed(() => safeNumber(b.value?.longtitude ?? b.value?.longitude) || 67.084177)

const openHours = computed(() => {
  const hours = b.value?.open_hours
  if (hours && typeof hours === 'object' && !Array.isArray(hours)) {
    return hours as Record<string, string[]>
  }
  return {
    Monday: ['4–9 PM'],
    Tuesday: ['4–9 PM'],
    Wednesday: ['4–9 PM'],
    Thursday: ['4–9 PM'],
    Friday: ['4–9 PM'],
    Saturday: ['4–9 PM'],
    Sunday: ['Closed']
  }
})

const reviews = computed(() => {
  const list = safeArray(b.value?.user_reviews)
  return list.filter((r: any) => {
    const desc = cleanString(r?.Description || r?.text_original)
    return desc.length > 0
  })
})

const images = computed(() => {
  const list = safeArray(b.value?.images)
  const cleaned = list.map((img: any) => cleanString(typeof img === 'string' ? img : img?.url)).filter(Boolean)
  if (thumbnail.value && !cleaned.includes(thumbnail.value)) {
    cleaned.unshift(thumbnail.value)
  }
  return cleaned
})

// Current day highlighting
const currentDay = ref<string | null>(null)
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDay.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDay.value = days[new Date().getDay()]
  }
})

// SEO & Metadata
useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care and implant services at ${title.value} in ${city.value}. Expert surgeons, caring staff, and top-rated patient reviews.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional dental care and implant services at ${title.value} in ${city.value}. Expert surgeons, caring staff, and top-rated patient reviews.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value} | ${category.value}`,
  twitterDescription: `Professional dental care and implant services at ${title.value} in ${city.value}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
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

// Mobile Menu State
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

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
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()
  const phoneVal = form.value.phone.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill in all required fields.'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(email)) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  formErrorMsg.value = ''

  const recipient = cleanString(b.value?.emails?.[0]) || 'info@dentalclinic.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Could not open your email application automatically. Please contact us directly.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-500 selection:text-white pb-16 md:pb-0" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to main content
    </a>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) border border-teal-200 flex items-center justify-center text-(--brand-ink) font-bold text-xl group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" />
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight text-slate-900 block leading-tight">{{ title }}</span>
            <span class="text-xs text-slate-500 font-medium">{{ category }}</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-2 text-sm font-semibold text-slate-700 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="px-5 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-colors">
            Book Consultation
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden absolute top-20 inset-x-0 bg-white border-b border-slate-200 shadow-lg px-6 py-6 flex flex-col gap-4 animate-in fade-in slide-in-from-top-2 duration-200"
      >
        <a href="#about" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand) py-1">About</a>
        <a href="#services" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand) py-1">Services</a>
        <a href="#highlights" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand) py-1">Highlights</a>
        <a href="#reviews" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand) py-1">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand) py-1">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand) py-1">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="text-base font-medium text-slate-700 hover:text-(--brand) py-1">FAQ</a>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-2 text-base font-semibold text-slate-800">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" @click="closeMobileMenu" class="w-full text-center py-3 rounded-xl bg-(--brand) text-white font-medium shadow-xs">
            Book Consultation
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section id="hero" class="relative overflow-hidden py-20 lg:py-28 bg-linear-to-b from-teal-50/60 via-white to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 flex flex-col items-start gap-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider border border-teal-200">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>{{ category }} in {{ city }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1]">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 text-pretty max-w-2xl leading-relaxed">
                Dedicated dental and implant care led by qualified specialists. Providing professional, caring clinical treatments in a comfortable and modern environment.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-7 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md hover:shadow-lg transition-all flex items-center gap-2">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="px-7 py-3.5 rounded-xl bg-white hover:bg-slate-50 text-slate-800 font-semibold text-base border border-slate-200 shadow-xs transition-colors flex items-center gap-2">
                  <UIcon name="i-lucide-phone-call" class="size-5 text-(--brand)" />
                  <span>Call Now</span>
                </a>
              </div>

              <!-- Rating badge -->
              <div v-if="reviewCount > 0" class="flex items-center gap-3 pt-4 border-t border-slate-200/80 w-full">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <div class="text-sm font-medium text-slate-700">
                  <span class="font-bold text-slate-900">{{ reviewRating.toFixed(1) }}</span> rating based on <span class="font-bold text-slate-900">{{ reviewCount }}</span> Google reviews
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-teal-500/10 rounded-3xl blur-2xl -z-10"></div>
                <div class="aspect-4/3 sm:aspect-square rounded-3xl overflow-hidden shadow-2xl border-4 border-white bg-slate-100 relative">
                  <img 
                    v-if="thumbnail" 
                    :src="thumbnail" 
                    :alt="title" 
                    class="w-full h-full object-cover" 
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-teal-900 text-white p-6 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 text-teal-300 mb-3" />
                    <span class="text-xl font-bold">{{ title }}</span>
                    <span class="text-sm text-teal-200 mt-1">{{ category }}</span>
                  </div>

                  <!-- Floating Badge -->
                  <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-md p-4 rounded-2xl shadow-lg border border-slate-100 flex items-center gap-3">
                    <div class="size-10 rounded-xl bg-teal-50 flex items-center justify-center text-teal-600 shrink-0">
                      <UIcon name="i-lucide-shield-check" class="size-6" />
                    </div>
                    <div>
                      <h3 class="text-sm font-bold text-slate-900">Qualified Specialists</h3>
                      <p class="text-xs text-slate-500">Professional surgical & dental care</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section id="highlights" class="py-12 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 lg:gap-8">
            
            <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="size-12 rounded-xl bg-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                <UIcon name="i-lucide-star" class="size-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Patient Rating</span>
                <span class="text-xl font-bold text-slate-900 mt-0.5 block">{{ reviewRating.toFixed(1) }} / 5.0</span>
                <span class="text-xs text-slate-500">{{ reviewCount }} verified reviews</span>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="size-12 rounded-xl bg-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Operating Hours</span>
                <span class="text-xl font-bold text-slate-900 mt-0.5 block">4:00 PM – 9:00 PM</span>
                <span class="text-xs text-slate-500">Mon – Sat (Except Sun)</span>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="size-12 rounded-xl bg-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Location</span>
                <span class="text-xl font-bold text-slate-900 mt-0.5 block truncate max-w-[180px]">{{ city }}</span>
                <span class="text-xs text-slate-500 truncate max-w-[180px] block">{{ addressObj.borough || 'Adamjee Nagar' }}</span>
              </div>
            </div>

            <div class="flex items-start gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100">
              <div class="size-12 rounded-xl bg-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <div>
                <span class="block text-xs font-semibold text-slate-400 uppercase tracking-wider">Care Quality</span>
                <span class="text-xl font-bold text-slate-900 mt-0.5 block">Expert Surgeons</span>
                <span class="text-xs text-slate-500">Caring staff & doctors</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Committed to Exceptional Dental & Implant Care in {{ city }}
              </h2>
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                Located in the heart of {{ city }} at {{ fullAddressString }}, <span class="font-semibold text-slate-900">{{ title }}</span> provides professional dental treatments and implant procedures. Our qualified surgeons and caring medical staff are dedicated to ensuring a comfortable, high-standard clinical experience for every patient.
              </p>
              
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 flex items-center justify-center text-teal-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Qualified Surgeons & Specialists</h3>
                    <p class="text-sm text-slate-500">Experienced professionals offering advanced dental and implant care.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 flex items-center justify-center text-teal-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Caring & Patient-Centric Staff</h3>
                    <p class="text-sm text-slate-500">Friendly environment focused on your comfort and long-term oral health.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 flex items-center justify-center text-teal-700 shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-sm">Convenient Evening Hours</h3>
                    <p class="text-sm text-slate-500">Open Monday through Saturday from 4:00 PM to 9:00 PM to fit your busy schedule.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-slate-100">
                    <img 
                      v-if="images[0]" 
                      :src="images[0]" 
                      alt="Clinic interior or equipment" 
                      class="w-full h-full object-cover" 
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="w-full h-full bg-slate-200 flex items-center justify-center text-slate-400">
                      <UIcon name="i-lucide-image" class="size-10" />
                    </div>
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="aspect-4/5 rounded-2xl overflow-hidden shadow-lg bg-slate-100">
                    <img 
                      v-if="images[1]" 
                      :src="images[1]" 
                      alt="Dental care environment" 
                      class="w-full h-full object-cover" 
                      loading="lazy"
                      referrerpolicy="no-referrer"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="w-full h-full bg-slate-200 flex items-center justify-center text-slate-400">
                      <UIcon name="i-lucide-image" class="size-10" />
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Our Core Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-4 tracking-tight">Professional Dental Services</h2>
            <p class="text-base sm:text-lg text-slate-600 mt-4">
              Comprehensive oral care delivered with precision, advanced surgical expertise, and personalized patient attention.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-3xl shadow-xs border border-slate-200/80 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div>
                <div class="size-14 rounded-2xl bg-teal-50 flex items-center justify-center text-teal-600 mb-6">
                  <UIcon name="i-lucide-sparkles" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Dental Implants</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Advanced surgical implant solutions designed to restore function, confidence, and natural aesthetics with qualified surgical expertise.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700 uppercase tracking-wider">Specialized Care</span>
                <a href="#contact" class="text-sm font-semibold text-slate-900 hover:text-teal-600 flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-slate-200/80 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div>
                <div class="size-14 rounded-2xl bg-teal-50 flex items-center justify-center text-teal-600 mb-6">
                  <UIcon name="i-lucide-smile" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">General Dentistry</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Routine check-ups, preventive care, cleanings, and restorative treatments administered by our caring and professional clinical staff.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700 uppercase tracking-wider">Routine Care</span>
                <a href="#contact" class="text-sm font-semibold text-slate-900 hover:text-teal-600 flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-slate-200/80 flex flex-col justify-between hover:shadow-md transition-shadow">
              <div>
                <div class="size-14 rounded-2xl bg-teal-50 flex items-center justify-center text-teal-600 mb-6">
                  <UIcon name="i-lucide-heart-pulse" class="size-7" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">Oral Surgery</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Expert surgical procedures performed by qualified surgeons in a safe, controlled, and patient-focused environment.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center justify-between">
                <span class="text-xs font-semibold text-teal-700 uppercase tracking-wider">Advanced Treatment</span>
                <a href="#contact" class="text-sm font-semibold text-slate-900 hover:text-teal-600 flex items-center gap-1">
                  <span>Enquire</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Gallery Section (if images >= 3) -->
      <section v-if="images.length >= 3" id="gallery" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Visual Tour</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-4 tracking-tight">Clinic Gallery</h2>
            <p class="text-base sm:text-lg text-slate-600 mt-4">
              Take a look inside our clean, modern dental facility located in {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in images.slice(0, 9)" :key="idx" class="aspect-4/3 rounded-2xl overflow-hidden shadow-sm bg-slate-100 border border-slate-200">
              <img 
                :src="img" 
                :alt="`${title} photo ${idx + 1}`" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-20 lg:py-28 bg-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-300 bg-teal-800/80 px-3 py-1 rounded-full">Why Patients Recommend Us</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white">
                Exceptional Standards in Dental Healthcare
              </h2>
              <p class="text-teal-100 text-base leading-relaxed">
                Reviewers consistently highlight our qualified surgeons, welcoming staff, and dedication to patient comfort. Experience professional dental care tailored to your needs.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center gap-2 px-7 py-3.5 rounded-xl bg-white text-teal-900 font-semibold hover:bg-teal-50 transition-colors shadow-lg">
                  <span>Book Your Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-5" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="bg-teal-800/60 border border-teal-700/60 p-6 rounded-2xl backdrop-blur-xs">
                <div class="size-12 rounded-xl bg-teal-700 flex items-center justify-center text-teal-200 mb-4">
                  <UIcon name="i-lucide-user-check" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Qualified Surgeons</h3>
                <p class="text-teal-200 text-sm">Patients frequently mention our skilled and qualified surgeons available on-site.</p>
              </div>

              <div class="bg-teal-800/60 border border-teal-700/60 p-6 rounded-2xl backdrop-blur-xs">
                <div class="size-12 rounded-xl bg-teal-700 flex items-center justify-center text-teal-200 mb-4">
                  <UIcon name="i-lucide-heart" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Caring Staff</h3>
                <p class="text-teal-200 text-sm">Friendly and supportive staff dedicated to making every visit comfortable and stress-free.</p>
              </div>

              <div class="bg-teal-800/60 border border-teal-700/60 p-6 rounded-2xl backdrop-blur-xs">
                <div class="size-12 rounded-xl bg-teal-700 flex items-center justify-center text-teal-200 mb-4">
                  <UIcon name="i-lucide-star" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">5-Star Rated</h3>
                <p class="text-teal-200 text-sm">Maintained a stellar 5.0 rating across verified Google reviews from our patients.</p>
              </div>

              <div class="bg-teal-800/60 border border-teal-700/60 p-6 rounded-2xl backdrop-blur-xs">
                <div class="size-12 rounded-xl bg-teal-700 flex items-center justify-center text-teal-200 mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-white mb-2">Accessible Location</h3>
                <p class="text-teal-200 text-sm">Conveniently situated in Adamjee Nagar Society, Block B, Karachi.</p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Patient Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-4 tracking-tight">Selected Reviews</h2>
            <p class="text-base sm:text-lg text-slate-600 mt-4">
              Read what our patients have to say about their experience at {{ title }}.
            </p>
          </div>

          <div v-if="reviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in reviews.slice(0, 6)" :key="rev.review_id || idx" class="bg-slate-50 border border-slate-200/80 p-8 rounded-3xl flex flex-col justify-between shadow-xs">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ rev.When || 'Verified patient' }}</span>
                </div>
                
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center gap-3">
                <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm shrink-0">
                  {{ (rev.Name || 'Patient').charAt(0) }}
                </div>
                <div>
                  <h3 class="text-sm font-bold text-slate-900">{{ rev.Name || 'Patient' }}</h3>
                  <span class="text-xs text-slate-500">Verified Google Review</span>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-slate-500">
            <p>Our patients consistently rate us 5 stars for our caring staff and qualified surgeons.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-4 tracking-tight">Opening Hours</h2>
            <p class="text-base sm:text-lg text-slate-600 mt-4">
              Visit our clinic during our regular operating hours.
            </p>
          </div>

          <div class="bg-white rounded-3xl shadow-xs border border-slate-200 overflow-hidden divide-y divide-slate-100">
            <div 
              v-for="(times, day) in openHours" 
              :key="day" 
              class="px-8 py-4 flex items-center justify-between text-sm sm:text-base"
              :class="{ 'bg-teal-50/60 font-semibold text-teal-900': currentDay === day }"
            >
              <div class="flex items-center gap-3">
                <span class="w-28 text-slate-900 font-medium">{{ day }}</span>
                <span v-if="currentDay === day" class="text-xs bg-teal-200 text-teal-900 px-2 py-0.5 rounded-full font-semibold">Today</span>
              </div>
              <div class="text-slate-600 font-medium">
                <span v-if="Array.isArray(times)">
                  {{ times.join(', ') || 'Closed' }}
                </span>
                <span v-else>
                  {{ times || 'Closed' }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Visit Us</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Clinic Location</h2>
              <p class="text-slate-600 text-base leading-relaxed">
                {{ fullAddressString }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 flex items-center justify-center text-teal-700 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 block font-medium">Phone Number</span>
                    <a :href="`tel:${phone}`" class="text-sm font-bold text-slate-900 hover:text-teal-600">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-50 flex items-center justify-center text-teal-700 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 block font-medium">Timing</span>
                    <span class="text-sm font-bold text-slate-900">Monday – Saturday: 4:00 PM – 9:00 PM</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddressString)}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-map" class="size-5" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden shadow-lg border border-slate-200 bg-slate-100 relative">
                <iframe
                  v-if="lat && lon"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`"
                  title="Clinic location map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-slate-400">
                  <p>Map location coordinates unavailable.</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Common Questions</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 mt-4 tracking-tight">Frequently Asked Questions</h2>
            <p class="text-base sm:text-lg text-slate-600 mt-4">
              Everything you need to know about visiting our clinic.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-white rounded-2xl p-6 shadow-xs border border-slate-200/80">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base">
                <span>What are your operating hours?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-600">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are open Monday through Saturday from 4:00 PM to 9:00 PM. We are closed on Sundays.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 shadow-xs border border-slate-200/80">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-600">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Our clinic is located at {{ fullAddressString }}.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 shadow-xs border border-slate-200/80">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base">
                <span>How can I book an appointment or consultation?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-600">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                You can easily reach us by phone at {{ phone || 'our listed contact number' }} or by filling out the contact form below to send an enquiry directly to our team.
              </p>
            </details>

            <details class="group bg-white rounded-2xl p-6 shadow-xs border border-slate-200/80">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base">
                <span>What services do you offer?</span>
                <span class="transition-transform group-open:rotate-180 text-teal-600">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We offer professional dental care, dental implants, oral surgery, and general dentistry procedures performed by qualified surgeons.
              </p>
            </details>

          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-full">Get In Touch</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Book Your Visit or Send an Enquiry</h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Have questions or want to schedule an appointment? Reach out to our friendly staff today.
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="phone" class="flex items-center gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-12 rounded-xl bg-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 block font-semibold uppercase tracking-wider">Call Us</span>
                    <a :href="`tel:${phone}`" class="text-base font-bold text-slate-900 hover:text-teal-600">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-12 rounded-xl bg-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 block font-semibold uppercase tracking-wider">Address</span>
                    <span class="text-sm font-bold text-slate-900">{{ fullAddressString }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-100">
                  <div class="size-12 rounded-xl bg-teal-100 flex items-center justify-center text-teal-700 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-400 block font-semibold uppercase tracking-wider">Hours</span>
                    <span class="text-sm font-bold text-slate-900">Mon–Sat: 4:00 PM – 9:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-slate-50 border border-slate-200/80 p-8 sm:p-10 rounded-3xl shadow-xs">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send Us a Message</h3>
              <p class="text-sm text-slate-600 mb-6">Fill out the form below to prepare your enquiry.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold text-slate-700 mb-1.5">Your Name <span class="text-red-500">*</span></label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="form.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500"
                    placeholder="Enter your full name"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div>
                    <label for="email" class="block text-sm font-semibold text-slate-700 mb-1.5">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500"
                      placeholder="you@example.com"
                    />
                  </div>
                  <div>
                    <label for="phone_input" class="block text-sm font-semibold text-slate-700 mb-1.5">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone_input" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500"
                      placeholder="+92 ..."
                    />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-700 mb-1.5">Your Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-slate-200 text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500"
                    placeholder="Tell us how we can help you..."
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-3 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium space-y-1" aria-live="polite">
                  <p class="font-bold">Your email app should have opened.</p>
                  <p class="text-xs">If it did not, please contact us directly by phone or email.</p>
                </div>

                <div>
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md transition-colors flex items-center justify-center gap-2 cursor-pointer disabled:opacity-50"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-5" />
                  </button>
                  <p class="text-xs text-slate-500 text-center mt-3">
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
    <footer class="bg-slate-900 text-white pt-16 pb-24 md:pb-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-slate-800">
          
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-teal-600 flex items-center justify-center text-white font-bold text-xl">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <span class="font-bold text-xl tracking-tight text-white">{{ title }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed max-w-sm">
              Professional dental care and implant services in {{ city }}. Dedicated to patient comfort, qualified surgical expertise, and clinical excellence.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h3 class="text-sm font-bold text-slate-200 uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h3 class="text-sm font-bold text-slate-200 uppercase tracking-wider">Contact Information</h3>
            <div class="space-y-3 text-sm text-slate-400">
              <p v-if="fullAddressString" class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-5 text-teal-400 shrink-0 mt-0.5" />
                <span>{{ fullAddressString }}</span>
              </p>
              <p v-if="phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-5 text-teal-400 shrink-0" />
                <a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a>
              </p>
              <p class="flex items-center gap-2">
                <UIcon name="i-lucide-clock" class="size-5 text-teal-400 shrink-0" />
                <span>Mon–Sat: 4:00 PM – 9:00 PM</span>
              </p>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>{{ category }} &bull; {{ city }}, {{ country }}</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="phone" 
        :href="`tel:${phone}`" 
        class="flex-1 py-3 px-4 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-900 font-semibold text-sm flex items-center justify-center gap-2 transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm flex items-center justify-center gap-2 transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
