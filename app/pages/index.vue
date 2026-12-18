<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: -91.40087,
  title: "Pipes “R” Us",
  categories: ["Plumber", "Service establishment"],
  category: "Plumber",
  phone: "(504) 866-2730",
  review_count: 56,
  review_rating: 3.7,
  reviews_per_rating: { "1": 15, "2": 1, "3": 3, "4": 2, "5": 35 },
  latitude: 30.937373599999997,
  thumbnail: "https://images.unsplash.com/photo-1542013936693-893e3d6e1c2e?q=80&w=1000&auto=format&fit=crop",
  timezone: "America/Chicago",
  images: [
    { title: "Pipe", image: "https://images.unsplash.com/photo-1581092160607-ee22621dd758?q=80&w=1000&auto=format&fit=crop" },
    { title: "By owner", image: "https://images.unsplash.com/photo-1504328345606-18bbc8c9d7d1?q=80&w=1000&auto=format&fit=crop" }
  ],
  about: [{ id: "offerings", name: "Offerings", options: [{ name: "Repair services", enabled: true }] }],
  user_reviews: [
    {
      Name: "D Angela Hogan",
      Rating: 5,
      Description: "My mom had a leak underneath the kitchen sink and after calling several plumbers I decided to go with Pipes R Us and I'm glad I did. They were professional, fast, quick, reasonable and back up their work with a 30 day guarantee.",
      published_at: "2019-02-12T17:35:58Z"
    },
    {
      Name: "Cynthia Madden",
      Rating: 5,
      Description: "Pipes r Us is hands down the best plumbing company that I've worked with in New Orleans. We had a major spike in our water bill and needed to find the source of the hidden leak fast.",
      published_at: "2025-06-20T00:39:26Z"
    },
    {
      Name: "TTE H",
      Rating: 5,
      Description: "Needing a major plumbing issue resolved, I worked directly with the company owner Danny, who went above and beyond to ensure everything was handled properly from initial permitting to getting the job done.",
      published_at: "2026-02-04T21:23:33Z"
    }
  ]
}

const b = computed(() => live.value || fallbackData)

const cleanString = (value: unknown): string => {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

const safeArray = <T = unknown>(value: unknown): T[] => {
  return Array.isArray(value) ? value as T[] : []
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Pipes “R” Us')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Professional Plumber')
const bizPhone = computed(() => cleanString(b.value?.phone) || '(504) 866-2730')
const reviewCount = computed(() => Number(b.value?.review_count) || 56)
const reviewRating = computed(() => Number(b.value?.review_rating) || 3.7)

const mobileMenuOpen = ref(false)

const allImages = computed(() => {
  const imgs = safeArray<{ title?: string; image?: string }>(b.value?.images)
  const valid = imgs.map(i => cleanString(i?.image)).filter(Boolean)
  if (valid.length > 0) return valid
  return [
    "https://images.unsplash.com/photo-1581092160607-ee22621dd758?q=80&w=1000&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1504328345606-18bbc8c9d7d1?q=80&w=1000&auto=format&fit=crop",
    "https://images.unsplash.com/photo-1621905251189-08b45d6a269e?q=80&w=1000&auto=format&fit=crop"
  ]
})

const heroImage = computed(() => {
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) return thumb
  return allImages.value[0] || "https://images.unsplash.com/photo-1581092160607-ee22621dd758?q=80&w=1000&auto=format&fit=crop"
})

const customerReviews = computed(() => {
  const revs = safeArray<any>(b.value?.user_reviews)
  return revs
    .map(r => ({
      name: cleanString(r?.Name) || 'Verified Customer',
      rating: Number(r?.Rating) || 5,
      text: cleanString(r?.text_original || r?.Description),
      date: cleanString(r?.published_at || r?.When)
    }))
    .filter(r => r.text.length > 0)
    .slice(0, 6)
})

const enabledAttributes = computed(() => {
  const aboutList = safeArray<any>(b.value?.about)
  const options: string[] = []
  aboutList.forEach(group => {
    const opts = safeArray<any>(group?.options)
    opts.forEach(opt => {
      if (opt?.enabled && opt?.name) {
        options.push(cleanString(opt.name))
      }
    })
  })
  return options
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
const formMessage = ref('')

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    formMessage.value = 'Your email application should have opened. If it did not, contact us directly at support@pipesrus.example.'
    return
  }

  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields before submitting.'
    return
  }

  formStatus.value = 'sending'
  const recipient = 'info@pipesrus.example'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name.trim()} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name.trim()}\nEmail: ${form.value.email.trim()}\nPhone: ${form.value.phone.trim() || 'N/A'}\n\nMessage:\n${form.value.message.trim()}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formMessage.value = `Your email app should have opened with your message ready. If it did not, please call us directly at ${bizPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formMessage.value = 'Could not open email application. Please reach out to us by phone.'
  }
}

useSeoMeta({
  title: `${bizTitle.value} | Expert ${bizCategory.value} Services`,
  description: `Professional plumbing and repair services by ${bizTitle.value}. Fast response times, reliable leak detection, and professional repairs. Call ${bizPhone.value} today.`,
  ogTitle: `${bizTitle.value} | Expert ${bizCategory.value} Services`,
  ogDescription: `Professional plumbing and repair services by ${bizTitle.value}. Fast response times and reliable repairs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${bizTitle.value} | Expert ${bizCategory.value} Services`,
  twitterDescription: `Professional plumbing and repair services by ${bizTitle.value}.`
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

useSchemaOrg([
  defineLocalBusiness({
    name: bizTitle.value,
    image: heroImage.value,
    telephone: bizPhone.value,
    priceRange: '$$',
    address: {
      '@type': 'PostalAddress',
      addressLocality: 'New Orleans',
      addressRegion: 'LA',
      addressCountry: 'US'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: Number(b.value?.latitude) || 30.9373736,
      longitude: Number(b.value?.longitude) || -91.40087
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])

onMounted(() => {
  // Client-side initialization if required
})
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 selection:bg-blue-600 selection:text-white" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-blue-600">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-neutral-900 flex items-center gap-2">
          <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-black">P</span>
          {{ bizTitle }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#why-us" class="hover:text-(--brand) transition-colors">Why Us</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-900 hover:text-(--brand) transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            {{ bizPhone }}
          </a>
          <UButton :to="`tel:${bizPhone}`" label="Call Now" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2 rounded-lg transition-colors shadow-xs" />
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 text-neutral-600 hover:text-neutral-900 focus:outline-hidden"
          aria-label="Toggle Menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-neutral-600 hover:text-(--brand)">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-neutral-600 hover:text-(--brand)">Services</a>
        <a @click="mobileMenuOpen = false" href="#why-us" class="block py-2 text-base font-medium text-neutral-600 hover:text-(--brand)">Why Us</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-neutral-600 hover:text-(--brand)">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-base font-medium text-neutral-600 hover:text-(--brand)">FAQ</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-base font-medium text-neutral-600 hover:text-(--brand)">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 text-base font-semibold text-neutral-900 py-2 bg-(--brand-soft) rounded-lg">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            {{ bizPhone }}
          </a>
          <UButton :to="`tel:${bizPhone}`" label="Call Now" color="neutral" variant="solid" class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-lg" />
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 overflow-hidden bg-gradient-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-wrench" class="size-3.5" />
                Trusted Local Plumber
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-neutral-900 text-balance">
                Professional Plumbing & Repair Services in {{ b?.complete_address?.city || 'Your Area' }}
              </h1>
              <p class="text-lg text-neutral-600 max-w-2xl text-pretty leading-relaxed">
                When leaks, drainage issues, or urgent plumbing repairs arise, {{ bizTitle }} provides prompt, professional, and reliable solutions backed by expert workmanship and dedicated customer care.
              </p>
              
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <UButton :to="`tel:${bizPhone}`" label="Call Now for Immediate Assistance" icon="i-lucide-phone-call" color="neutral" variant="solid" class="justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3.5 rounded-xl shadow-sm transition-all" />
                <UButton to="#contact" label="Send a Message" icon="i-lucide-mail" color="neutral" variant="outline" class="justify-center border-neutral-300 hover:bg-neutral-50 text-neutral-700 font-medium px-6 py-3.5 rounded-xl transition-all" />
              </div>

              <div class="pt-6 flex items-center gap-6 border-t border-neutral-200/60">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <div>
                  <p class="text-sm font-semibold text-neutral-900">{{ reviewRating }} / 5.0 Rating</p>
                  <p class="text-xs text-neutral-500">Based on {{ reviewCount }} verified customer reviews</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -z-10 transform rotate-1"></div>
                <img 
                  :src="heroImage" 
                  alt="Professional plumbing services representation" 
                  class="rounded-2xl shadow-xl object-cover w-full aspect-4/5"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: Event) => { (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1581092160607-ee22621dd758?q=80&w=1000&auto=format&fit=crop' }"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-200 bg-neutral-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-2xl font-bold text-neutral-900">{{ reviewCount }}+</p>
              <p class="text-xs font-medium text-neutral-500 uppercase tracking-wider">Completed Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl font-bold text-neutral-900">{{ reviewRating }} ★</p>
              <p class="text-xs font-medium text-neutral-500 uppercase tracking-wider">Customer Score</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl font-bold text-neutral-900">Expert</p>
              <p class="text-xs font-medium text-neutral-500 uppercase tracking-wider">Licensed Technicians</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl font-bold text-neutral-900">Reliable</p>
              <p class="text-xs font-medium text-neutral-500 uppercase tracking-wider">Prompt Scheduling</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
                Dedicated to Precision Plumbing and Customer Satisfaction
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                At {{ bizTitle }}, we understand that plumbing issues can disrupt your daily routine and property integrity. Whether you are dealing with an unexpected leak underneath the kitchen sink, navigating complex sewer line maintenance, or scheduling routine home inspections, our team brings professionalism and technical thoroughness to every job.
              </p>
              <p class="text-neutral-600 leading-relaxed">
                Our technicians take pride in clear communication, transparent scheduling, and respecting your living space by leaving work areas clean and neat. We focus on getting the work done right the first time so you can have complete peace of mind.
              </p>

              <div v-if="enabledAttributes.length > 0" class="pt-4">
                <h3 class="text-sm font-semibold text-neutral-900 uppercase tracking-wider mb-3">Verified Service Attributes</h3>
                <div class="flex flex-wrap gap-2">
                  <span v-for="attr in enabledAttributes" :key="attr" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-neutral-100 text-neutral-700 text-xs font-medium">
                    <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-(--brand)" />
                    {{ attr }}
                  </span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <img 
                v-for="(imgUrl, idx) in allImages.slice(0, 2)" 
                :key="idx" 
                :src="imgUrl" 
                alt="Plumbing work example" 
                class="rounded-2xl shadow-md object-cover w-full aspect-square"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="(e: Event) => { (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1504328345606-18bbc8c9d7d1?q=80&w=1000&auto=format&fit=crop' }"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Core Offerings
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
              Professional Plumbing Solutions
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg text-pretty">
              Comprehensive repair and maintenance services tailored to residential and property requirements.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-200 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-wrench" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Repair Services</h3>
              <p class="text-neutral-600 leading-relaxed text-sm">
                Expert troubleshooting and repair for leaks, fixtures, pipes, and everyday plumbing malfunctions. Every repair is handled with thorough attention to detail.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-200 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-search" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Leak Detection & Inspection</h3>
              <p class="text-neutral-600 leading-relaxed text-sm">
                Specialized diagnostics to locate hidden leaks efficiently, protecting your property from unexpected water damage and high utility bills.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-200 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Maintenance & Permitting</h3>
              <p class="text-neutral-600 leading-relaxed text-sm">
                Full-service support for property acquisitions, sewer lines, inspections, and municipal plumbing requirements with complete transparency.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="allImages.length >= 3" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Visual Gallery
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
              Recent Work & Facilities
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg text-pretty">
              A glimpse into our professional projects and plumbing expertise.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(imgUrl, idx) in allImages.slice(0, 6)" :key="idx" class="overflow-hidden rounded-2xl shadow-sm aspect-4/3 bg-neutral-100">
              <img 
                :src="imgUrl" 
                alt="Plumbing work photography" 
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="(e: Event) => { (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1581092160607-ee22621dd758?q=80&w=1000&auto=format&fit=crop' }"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section id="why-us" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Our Commitment
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900 text-balance">
              Why Customers Rely on {{ bizTitle }}
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg text-pretty">
              Built on honest communication, reliable scheduling, and skilled workmanship.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-neutral-200 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                01
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Prompt Responsiveness</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                As noted by reviewers, our team is responsive to inquiries, often following up proactively to schedule visits at your earliest convenience.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                02
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Thorough & Honest</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                We take the time to inspect issues thoroughly, explain our findings clearly, and provide straightforward recommendations without runaround.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-neutral-200 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                03
              </div>
              <h3 class="text-xl font-bold text-neutral-900">Respectful of Your Home</h3>
              <p class="text-neutral-600 text-sm leading-relaxed">
                Our technicians maintain clean work areas, pick up after completing repairs, and treat your property with professional care.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-8">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Need Expert Plumbing Support in {{ b?.complete_address?.city || 'Your Area' }}?
          </h2>
          <p class="text-lg text-blue-100 max-w-2xl mx-auto text-pretty">
            Contact us today to discuss your plumbing needs or schedule a professional service visit with our experienced team.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <UButton :to="`tel:${bizPhone}`" label="Call Now" icon="i-lucide-phone" color="neutral" variant="solid" class="bg-white text-neutral-900 hover:bg-neutral-100 font-semibold px-8 py-4 rounded-xl shadow-md transition-colors" />
            <UButton to="#contact" label="Send an Enquiry" icon="i-lucide-mail" color="neutral" variant="outline" class="border-white text-white hover:bg-white/10 font-semibold px-8 py-4 rounded-xl transition-colors" />
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
            <div class="space-y-4 max-w-2xl">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Customer Feedback
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Selected Reviews
              </h2>
              <p class="text-neutral-600 text-base sm:text-lg">
                Read genuine experiences shared by customers who have worked with {{ bizTitle }}.
              </p>
            </div>

            <div class="flex items-center gap-3 bg-neutral-50 p-4 rounded-2xl border border-neutral-200">
              <div class="text-3xl font-bold text-neutral-900">{{ reviewRating }}</div>
              <div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <p class="text-xs text-neutral-500 mt-0.5">Based on {{ reviewCount }} reviews</p>
              </div>
            </div>
          </div>

          <div v-if="customerReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in customerReviews" :key="idx" class="bg-neutral-50 p-8 rounded-2xl border border-neutral-200 flex flex-col justify-between space-y-4">
              <div class="space-y-3">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-500" />
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-200/60 flex items-center justify-between text-xs text-neutral-500">
                <span class="font-semibold text-neutral-900">{{ rev.name }}</span>
                <span>{{ rev.date ? new Date(rev.date).toLocaleDateString() : 'Verified Review' }}</span>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-12 text-neutral-500">
            No customer reviews available at this moment.
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Common Questions
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Find answers to common inquiries about our plumbing services and appointment procedures.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                How can I schedule a plumbing service or inspection?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can easily reach us by calling {{ bizPhone }} or by filling out the contact form on this page to send an enquiry directly to our team.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                What types of plumbing services do you provide?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We specialize in professional repair services, hidden leak detection, inspections, and maintenance support for residential properties.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                Do you provide repair guarantees?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Yes, our completed repair services are backed by a standard 30-day guarantee to ensure your absolute satisfaction and peace of mind.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-neutral-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-neutral-900 text-lg">
                How quickly can a technician visit my property?
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Appointments are typically scheduled promptly depending on availability and request urgency. Please call us directly to check our earliest opening.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                  Get in Touch
                </div>
                <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                  Contact {{ bizTitle }}
                </h2>
                <p class="text-neutral-600 leading-relaxed text-sm sm:text-base">
                  Reach out to our team for reliable plumbing assistance, appointment scheduling, or service inquiries.
                </p>
              </div>

              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-neutral-900">Phone Number</h3>
                    <a :href="`tel:${bizPhone}`" class="text-neutral-600 hover:text-(--brand) text-sm transition-colors">{{ bizPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-neutral-900">Availability</h3>
                    <p class="text-neutral-600 text-sm">Professional scheduling upon request</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-neutral-900">Service Area</h3>
                    <p class="text-neutral-600 text-sm">Serving local clients and surrounding areas</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-neutral-50 p-8 sm:p-10 rounded-3xl border border-neutral-200">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-neutral-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      type="text" 
                      id="name" 
                      v-model="form.name" 
                      required 
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      placeholder="John Doe"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-semibold text-neutral-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="form.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-semibold text-neutral-900">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="form.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    placeholder="(504) 555-0199"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-semibold text-neutral-900">Message / Service Needed <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 bg-white text-neutral-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm"
                    placeholder="Describe your plumbing inquiry or repair needs..."
                  ></textarea>
                </div>

                <div v-if="formMessage" :class="['p-4 rounded-xl text-sm', formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-emerald-50 text-emerald-700 border border-emerald-200']" aria-live="polite">
                  {{ formMessage }}
                </div>

                <div>
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 px-6 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-xl shadow-sm transition-colors flex items-center justify-center gap-2 cursor-pointer disabled:opacity-50"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    Send Message
                  </button>
                  <p class="mt-3 text-xs text-center text-neutral-500">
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
    <footer class="bg-neutral-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-neutral-800">
          <div class="md:col-span-6 space-y-4">
            <div class="text-xl font-bold tracking-tight text-white flex items-center gap-2">
              <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-black">P</span>
              {{ bizTitle }}
            </div>
            <p class="text-neutral-400 text-sm max-w-md leading-relaxed">
              Professional plumbing and repair services dedicated to providing prompt, honest, and reliable solutions for all your residential and property requirements.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h3 class="text-sm font-semibold uppercase tracking-wider text-neutral-300">Quick Links</h3>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h3 class="text-sm font-semibold uppercase tracking-wider text-neutral-300">Contact Info</h3>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a :href="`tel:${bizPhone}`" class="hover:text-white transition-colors">Phone: {{ bizPhone }}</a></li>
              <li>Professional Plumbing & Repair</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <p>Professional Plumbing Services</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-neutral-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3">
      <UButton :to="`tel:${bizPhone}`" label="Call Now" icon="i-lucide-phone" color="neutral" variant="solid" class="flex-1 justify-center bg-(--brand) text-white font-semibold py-3 rounded-xl shadow-xs" />
      <UButton to="#contact" label="Enquiry" icon="i-lucide-mail" color="neutral" variant="outline" class="flex-1 justify-center border-neutral-300 text-neutral-700 font-semibold py-3 rounded-xl" />
    </div>
  </div>
</template>

<style>
html {
  scroll-behavior: smooth;
}
</style>
