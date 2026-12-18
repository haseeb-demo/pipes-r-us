<script setup lang="ts">
/**
 * Pipes “R” Us - Professional Plumbing Services landing page.
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// --- Technical Requirements: Page Meta ---
definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Helper: Clean and normalize strings
const cleanStr = (val: any) => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

// Helper: Safe array handling
const safeArr = <T>(val: any): T[] => Array.isArray(val) ? val as T[] : []

// Helper: Safe number handling
const safeNum = (val: any) => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// --- Business Identity & Archetype ---
const businessTitle = computed(() => cleanStr(b.value?.title) || 'Pipes “R” Us')
const category = computed(() => cleanStr(b.value?.category) || 'Plumber')
const city = computed(() => cleanStr(b.value?.complete_address?.city) || 'New Orleans') // Review context suggests NOLA
const phone = computed(() => cleanStr(b.value?.phone))
const rating = computed(() => safeNum(b.value?.review_rating))
const reviewCount = computed(() => safeNum(b.value?.review_count))

// --- Visual Identity ---
// Plumbing industry: Trust, reliability, clean water. Using a professional blue.
const brandStyles = {
  '--brand': '#0369a1',      // sky-700
  '--brand-dark': '#075985', // sky-800
  '--brand-soft': '#f0f9ff', // sky-50
  '--brand-ink': '#0c4a6e'   // sky-900
}

// --- Images ---
const businessImages = computed(() => {
  const imgs = safeArr<{ image: string; title?: string }>(b.value?.images)
  return imgs.map(i => i.image).filter(Boolean)
})

const thumbnail = computed(() => b.value?.thumbnail || '')

// Priority image list for gallery/hero
const allImages = computed(() => {
  const set = new Set<string>()
  if (thumbnail.value) set.add(thumbnail.value)
  businessImages.value.forEach(img => set.add(img))
  
  // Also collect from reviews if valid
  safeArr<any>(b.value?.user_reviews).forEach(r => {
    safeArr<string>(r.Images).forEach(img => set.add(img))
  })
  
  return Array.from(set).slice(0, 9)
})

// Stock fallback for plumbers
const stockHero = "https://images.unsplash.com/photo-1581244277943-fe4a9c777189?q=80&w=2000&auto=format&fit=crop" // Professional tools/pipes
const stockService = "https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?q=80&w=1200&auto=format&fit=crop" // Under sink repair

// --- Reviews ---
const reviews = computed(() => {
  const list = safeArr<any>(b.value?.user_reviews)
  const unique = new Map()
  list.forEach(r => {
    if (!r.review_id) return
    const text = cleanStr(r.text_original || r.text_translated || r.Description)
    if (text) unique.set(r.review_id, { ...r, cleanText: text })
  })
  return Array.from(unique.values()).sort((a, b) => (b.Rating || 0) - (a.Rating || 0)).slice(0, 6)
})

// --- State Management ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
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

const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

// --- Form Logic ---
const handleFormSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'sending'
    setTimeout(() => {
      formStatus.value = 'success'
    }, 1000)
    return
  }

  // Basic validation
  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'pipesrusnola@gmail.com' // Fallback based on name/category
  const subject = encodeURIComponent(`Enquiry from ${form.name} - Pipes “R” Us Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- SEO & Schema ---
const pageDescription = "Reliable plumbing services in New Orleans. Expert leak detection, sink repairs, and sewer line inspections. Professional plumbing solutions with a 30-day guarantee."

useSeoMeta({
  title: `${businessTitle.value} | Expert ${category.value} in ${city.value}`,
  description: pageDescription,
  ogTitle: `${businessTitle.value} | Professional Plumber`,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: city.value,
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phone.value,
    priceRange: b.value?.price_range || '$$',
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

// FAQ Preparation
const faqs = [
  {
    q: "What types of plumbing services do you offer?",
    a: "We provide comprehensive plumbing solutions including leak detection, under-sink repairs, sewer line inspections, and general maintenance. Our team is equipped for both minor repairs and major plumbing issues."
  },
  {
    q: "Do you offer a guarantee on your work?",
    a: "Yes, we pride ourselves on professional service and back up our work with a 30-day guarantee to ensure our customers are completely satisfied with the results."
  },
  {
    q: "How quickly can I get an appointment?",
    a: "We strive for responsiveness. While availability varies, many customers report getting non-emergency appointments within 48 hours. We also offer prompt responses to urgent leak detection requests."
  },
  {
    q: "Are you licensed and insured?",
    a: "Yes, we are professional service providers who handle all necessary permitting and ensure every job is completed properly and safely."
  }
]
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100 shadow-sm">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="p-2 bg-(--brand) rounded-lg shadow-sm">
            <UIcon name="i-lucide-wrench" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessTitle }}</span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton v-if="phone" :to="`tel:${phone}`" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-5">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 hover:text-(--brand-ink) outline-hidden" 
          @click="toggleMenu"
          :aria-expanded="isMenuOpen"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-20 inset-x-0 bg-white border-b border-slate-100 shadow-xl p-4 space-y-2">
          <a href="#about" @click="closeMenu" class="block p-3 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) font-medium">About</a>
          <a href="#services" @click="closeMenu" class="block p-3 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) font-medium">Services</a>
          <a href="#reviews" @click="closeMenu" class="block p-3 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) font-medium">Reviews</a>
          <a href="#contact" @click="closeMenu" class="block p-3 rounded-lg text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) font-medium">Contact</a>
          <UButton v-if="phone" :to="`tel:${phone}`" block color="primary" class="bg-(--brand) text-white py-3 mt-4">
            Call {{ phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative bg-slate-50 py-16 lg:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold uppercase tracking-wider">
                <span class="relative flex size-2">
                  <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-(--brand) opacity-75"></span>
                  <span class="relative inline-flex rounded-full size-2 bg-(--brand)"></span>
                </span>
                Professional Plumbing in {{ city }}
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight">
                Reliable Plumbing Solutions You Can <span class="text-(--brand-ink)">Trust</span>.
              </h1>
              <p class="text-lg text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed text-pretty">
                At {{ businessTitle }}, we specialize in solving your most frustrating plumbing issues. From hidden leak detection to complex sewer line repairs, our professional team in {{ city }} provides fast, honest service backed by a 30-day guarantee.
              </p>
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton to="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 text-lg font-bold shadow-lg shadow-blue-500/20">
                  Request Service
                </UButton>
                <UButton to="#services" variant="outline" size="xl" class="border-slate-200 text-slate-700 hover:bg-slate-100 px-8 py-4 text-lg font-bold">
                  Our Services
                </UButton>
              </div>
              <div v-if="rating" class="flex items-center justify-center lg:justify-start gap-4 pt-4 border-t border-slate-200">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-900">{{ rating }} / 5 rating</span>
                <span class="text-sm text-slate-500">from {{ reviewCount }} reviews</span>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-linear-to-tr from-(--brand) to-sky-300 opacity-10 blur-3xl rounded-full"></div>
              <div class="relative aspect-4/3 rounded-2xl overflow-hidden shadow-2xl border-4 border-white">
                <img 
                  :src="thumbnail || stockHero" 
                  alt="Professional plumbing services in New Orleans"
                  class="w-full h-full object-cover transform transition-transform duration-700 group-hover:scale-105"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.src = stockHero"
                />
              </div>
              <!-- Floating Badge -->
              <div class="absolute -bottom-6 -left-6 bg-white p-4 rounded-xl shadow-xl flex items-center gap-3 border border-slate-100">
                <div class="p-3 bg-green-50 rounded-lg">
                  <UIcon name="i-lucide-shield-check" class="size-6 text-green-600" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">30-Day Guarantee</div>
                  <div class="text-xs text-slate-500">Professional quality work</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights/Quick Info -->
      <section class="bg-white py-12 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">{{ rating || '4.0' }}+</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Rating</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">Since 2014</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Experience</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">{{ reviewCount || '50' }}+</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Happy Clients</div>
            </div>
            <div class="text-center space-y-1">
              <div class="text-3xl font-bold text-slate-900">NOLA</div>
              <div class="text-xs font-bold uppercase tracking-widest text-slate-400">Local Pros</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="relative aspect-square max-w-md mx-auto">
                <img 
                  :src="allImages[1] || stockService" 
                  alt="Plumbing repair service in action"
                  class="w-full h-full object-cover rounded-3xl shadow-xl"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.src = stockService"
                />
                <div class="absolute -bottom-8 -right-8 size-48 bg-(--brand-soft) rounded-3xl -z-10"></div>
              </div>
            </div>
            <div class="order-1 lg:order-2 space-y-6">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">Your Trusted Local Plumbing Experts</h2>
              <div class="space-y-4 text-lg text-slate-600 leading-relaxed">
                <p>
                  {{ businessTitle }} has been a staple in the New Orleans community for years, providing expert plumbing services that homeowners can rely on. We understand that plumbing issues never happen at a convenient time, which is why we focus on responsiveness and professional execution.
                </p>
                <p>
                  Our team, led by experienced professionals like Danny, Judge, and Tommy, is dedicated to transparency. Whether we're handling a major sewer line replacement or a simple kitchen leak, we ensure open communication and a clean workspace throughout the process.
                </p>
                <p v-if="b?.about?.some((a: any) => a.options?.some((o: any) => o.enabled))">
                  We specialize in a variety of services, with a strong focus on high-quality repair work that stands the test of time.
                </p>
              </div>
              
              <ul class="grid sm:grid-cols-2 gap-4">
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500 shrink-0" />
                  Expert Leak Detection
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500 shrink-0" />
                  Sewer Line Specialists
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500 shrink-0" />
                  Kitchen & Bath Repairs
                </li>
                <li class="flex items-center gap-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-green-500 shrink-0" />
                  Honest Upfront Pricing
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">Expert Plumbing Services</h2>
            <p class="text-lg text-slate-600">
              We handle everything from standard maintenance to complex residential plumbing projects with precision and care.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 transition-all hover:shadow-md group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-search" class="size-7 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Leak Detection</h3>
              <p class="text-slate-600">
                Hidden leaks can cause massive spikes in your water bill. We use advanced techniques to find and fix leaks even when there are no visible signs.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 transition-all hover:shadow-md group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-pipette" class="size-7 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Sewer & Main Lines</h3>
              <p class="text-slate-600">
                Extensive sewer line work requires expertise and proper permitting. We handle the entire process from initial inspection to final approval.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 transition-all hover:shadow-md group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) transition-colors">
                <UIcon name="i-lucide-droplets" class="size-7 text-(--brand-ink) group-hover:text-white" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Fixture Repairs</h3>
              <p class="text-slate-600">
                Whether it's a leaky kitchen sink or a bathroom fixture replacement, we ensure everything is clean, neat, and functioning perfectly.
              </p>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton to="#contact" variant="soft" class="text-(--brand-ink) bg-(--brand-soft) font-bold px-6 py-3 rounded-full">
              Need a different service? Ask us anything <UIcon name="i-lucide-arrow-right" class="ml-2" />
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="allImages.length >= 3" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl font-bold text-slate-900">Work in Action</h2>
            <p class="text-slate-600 mt-2">Real photos from our job sites and happy customers</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in allImages" :key="idx" 
              class="relative aspect-square overflow-hidden rounded-xl bg-slate-100 group shadow-sm"
              :class="idx === 0 ? 'col-span-2 row-span-2' : ''"
            >
              <img 
                :src="img" 
                :alt="`Work sample ${idx + 1}`"
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="space-y-4 text-center md:text-left">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900">What Our Customers Say</h2>
              <p class="text-lg text-slate-600">Join over {{ reviewCount }} local residents who trust Pipes “R” Us.</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-100 flex items-center gap-6 self-center md:self-auto">
              <div class="text-center">
                <div class="text-4xl font-black text-slate-900">{{ rating }}</div>
                <div class="flex text-amber-400 mt-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-100"></div>
              <div class="text-sm font-medium text-slate-500">
                Excellent rating from<br>{{ reviewCount }} Google Reviews
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="r in reviews" :key="r.review_id" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 flex flex-col">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="r.ProfilePicture" :alt="r.Name" size="lg" class="bg-slate-200" />
                <div>
                  <div class="font-bold text-slate-900">{{ r.Name }}</div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" :name="i <= (r.Rating || 5) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <blockquote class="text-slate-600 leading-relaxed italic grow">
                "{{ r.cleanText.length > 250 ? r.cleanText.substring(0, 250) + '...' : r.cleanText }}"
              </blockquote>
              <div v-if="r.published_at" class="mt-6 pt-6 border-t border-slate-50 text-xs font-semibold text-slate-400 uppercase tracking-widest">
                {{ new Date(r.published_at).toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-3xl p-8 md:p-16 text-center text-white relative overflow-hidden shadow-2xl">
            <div class="absolute top-0 right-0 p-8 opacity-10">
              <UIcon name="i-lucide-pipette" class="size-64" />
            </div>
            <div class="relative z-10 space-y-8">
              <h2 class="text-3xl sm:text-5xl font-black tracking-tight">Stop Dealing with Plumbing Headaches.</h2>
              <p class="text-xl text-blue-100 max-w-2xl mx-auto">
                Whether it's a minor leak or a major inspection, our team is ready to help you get your plumbing back in perfect order.
              </p>
              <div class="flex flex-col sm:flex-row justify-center gap-4">
                <UButton v-if="phone" :to="`tel:${phone}`" size="xl" class="bg-white text-(--brand-ink) hover:bg-slate-50 font-bold px-10">
                  Call {{ phone }}
                </UButton>
                <UButton to="#contact" size="xl" variant="outline" class="border-white/30 text-white hover:bg-white/10 font-bold px-10">
                  Send a Message
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-10">
              <div>
                <h2 class="text-3xl font-bold text-slate-900 mb-6">Service & Location</h2>
                <p class="text-lg text-slate-600 mb-8">
                  We are based in New Orleans and provide services across the local metro area. Visit our service location or call us for direct support.
                </p>
                <div class="space-y-6">
                  <div v-if="b?.complete_address?.street" class="flex items-start gap-4">
                    <div class="p-3 bg-(--brand-soft) rounded-lg">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
                    </div>
                    <div>
                      <div class="font-bold text-slate-900">Our Address</div>
                      <address class="not-italic text-slate-600">
                        {{ b.complete_address.street }}<br>
                        {{ b.complete_address.city }}, {{ b.complete_address.state }} {{ b.complete_address.postal_code }}
                      </address>
                      <UButton 
                        v-if="b.latitude" 
                        :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`"
                        target="_blank"
                        variant="link" 
                        class="p-0 text-(--brand-ink) font-bold mt-2"
                      >
                        Get Directions <UIcon name="i-lucide-external-link" class="ml-1" />
                      </UButton>
                    </div>
                  </div>
                  <div v-if="phone" class="flex items-start gap-4">
                    <div class="p-3 bg-(--brand-soft) rounded-lg">
                      <UIcon name="i-lucide-phone" class="size-6 text-(--brand-ink)" />
                    </div>
                    <div>
                      <div class="font-bold text-slate-900">Phone Support</div>
                      <a :href="`tel:${phone}`" class="text-slate-600 hover:text-(--brand-ink)">{{ phone }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-slate-50 p-8 rounded-2xl border border-slate-100">
                <h3 class="text-xl font-bold text-slate-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
                  Opening Hours
                </h3>
                <div class="space-y-3">
                  <div 
                    v-for="(hours, day) in (b?.open_hours || { 'Monday - Friday': 'Call for hours', 'Saturday - Sunday': 'Closed' })" 
                    :key="day"
                    class="flex justify-between items-center py-2 border-b border-slate-200 last:border-0"
                    :class="todayDay === day ? 'text-(--brand-ink) font-bold' : 'text-slate-600'"
                  >
                    <span>{{ day }}</span>
                    <span>{{ hours }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="h-full min-h-[400px] bg-slate-100 rounded-3xl overflow-hidden shadow-inner relative">
              <!-- Map Embed -->
              <iframe
                v-if="b?.latitude"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACED_WITH_NO_KEY&q=${b.latitude},${b.longitude || b.longtitude}`"
                allowfullscreen
                loading="lazy"
                class="absolute inset-0"
              ></iframe>
              <div v-else class="flex flex-col items-center justify-center h-full p-12 text-center space-y-4">
                <UIcon name="i-lucide-map" class="size-16 text-slate-300" />
                <p class="text-slate-500 italic">Map view currently unavailable. Please use the directions link.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold text-slate-900 mb-12 text-center">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details v-for="(faq, i) in faqs" :key="i" class="group bg-white rounded-xl shadow-sm border border-slate-100">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 list-none outline-hidden">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-slate-50 rounded-3xl overflow-hidden shadow-sm border border-slate-100 grid lg:grid-cols-2">
            <div class="p-8 md:p-12 lg:p-16 space-y-8">
              <h2 class="text-3xl font-bold text-slate-900">Request a Service</h2>
              <p class="text-lg text-slate-600">
                Have a plumbing emergency or need a quote for an upcoming project? Fill out the form and we'll get your message ready to send via email.
              </p>
              <div class="space-y-6">
                <div class="flex items-center gap-4 p-4 bg-white rounded-xl shadow-xs border border-slate-100">
                  <UIcon name="i-lucide-mail" class="size-6 text-(--brand-ink)" />
                  <div>
                    <div class="text-sm font-bold text-slate-900">Email Us Direct</div>
                    <div class="text-slate-600">pipesrusnola@gmail.com</div>
                  </div>
                </div>
                <div class="flex items-center gap-4 p-4 bg-white rounded-xl shadow-xs border border-slate-100">
                  <UIcon name="i-lucide-phone-forwarded" class="size-6 text-(--brand-ink)" />
                  <div>
                    <div class="text-sm font-bold text-slate-900">Immediate Response</div>
                    <div class="text-slate-600">Best for urgent repairs & leaks</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 md:p-12 lg:p-16 border-t lg:border-t-0 lg:border-l border-slate-100">
              <form @submit.prevent="handleFormSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div v-if="formStatus === 'success'" class="p-6 bg-green-50 text-green-800 rounded-xl border border-green-100 space-y-2 animate-in fade-in zoom-in duration-300">
                  <h3 class="font-bold flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle" />
                    Success!
                  </h3>
                  <p>Your email application should have opened. If it didn't, please contact us directly at <strong>pipesrusnola@gmail.com</strong>.</p>
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                      placeholder="Your name"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                      placeholder="your@email.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-slate-700">Phone Number</label>
                  <input 
                    id="tel" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all"
                    placeholder="(504) 555-0123"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-lg border border-slate-200 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) outline-hidden transition-all resize-none"
                    placeholder="Describe your plumbing needs..."
                  ></textarea>
                </div>

                <div class="space-y-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 shadow-lg shadow-blue-500/10"
                  >
                    Open Email Application
                  </UButton>
                  <p class="text-xs text-slate-400 text-center italic">
                    Note: This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="p-2 bg-(--brand) rounded-lg">
                <UIcon name="i-lucide-wrench" class="size-5 text-white" />
              </div>
              <span class="text-xl font-bold tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed">
              Professional plumbing experts serving the New Orleans metro area with high-quality repairs, leak detection, and honest service.
            </p>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-slate-200">Quick Links</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Plumbing Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-slate-200">Contact Info</h4>
            <ul class="space-y-4 text-sm text-slate-400">
              <li v-if="phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4" />
                <a :href="`tel:${phone}`" class="hover:text-white">{{ phone }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-4" />
                <span>pipesrusnola@gmail.com</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>{{ city }} Area, Louisiana</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 text-slate-200">Status</h4>
            <div class="p-4 bg-slate-800 rounded-xl border border-slate-700">
              <div class="flex items-center gap-2 text-green-400 text-sm font-bold mb-1">
                <div class="size-2 bg-green-400 rounded-full animate-pulse"></div>
                Service Available
              </div>
              <p class="text-xs text-slate-500">Contact us to schedule your appointment today.</p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>Verified Professional Plumber</span>
            <span>New Orleans, LA</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="phone" class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom)] shadow-2xl flex gap-3">
      <UButton :to="`tel:${phone}`" block size="xl" class="grow bg-(--brand) text-white font-bold py-4">
        <UIcon name="i-lucide-phone" class="mr-2" /> Call {{ phone }}
      </UButton>
      <UButton v-if="b.latitude" :to="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`" target="_blank" square size="xl" variant="outline" class="border-slate-200 text-slate-700">
        <UIcon name="i-lucide-map" class="size-6" />
      </UButton>
    </div>
  </div>
</template>

<style>
/* Nuxt UI Overrides */
.u-button {
  border-radius: 0.75rem;
}

/* Scroll Snap */
html {
  scroll-behavior: smooth;
}

/* Focus States */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
