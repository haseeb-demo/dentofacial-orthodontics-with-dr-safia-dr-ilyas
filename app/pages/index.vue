<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

/**
 * DATA ACQUISITION & NORMALIZATION
 */
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = live.value
  return {
    title: cleanString(data?.title || 'Dentofacial Orthodontics'),
    category: cleanString(data?.category || 'Orthodontist'),
    description: cleanString(data?.description),
    phone: cleanString(data?.phone),
    address: cleanString(data?.address),
    street: cleanString(data?.complete_address?.street),
    city: cleanString(data?.complete_address?.city),
    country: cleanString(data?.complete_address?.country),
    postalCode: cleanString(data?.complete_address?.postal_code),
    lat: safeNumber(data?.latitude),
    lng: safeNumber(data?.longtitude || data?.longitude),
    rating: safeNumber(data?.review_rating) || 5,
    reviewCount: safeNumber(data?.review_count) || 0,
    reviews: safeArray(data?.user_reviews).map(r => ({
      id: r?.review_id,
      name: cleanString(r?.Name || 'Anonymous'),
      rating: safeNumber(r?.Rating) || 5,
      text: cleanString(r?.text_original || r?.text_translated || r?.Description),
      date: cleanString(r?.published_at || r?.When),
      avatar: r?.ProfilePicture
    })).filter(r => r.text),
    thumbnail: data?.thumbnail,
    hours: data?.open_hours || {},
    timezone: data?.timezone || 'Asia/Karachi'
  }
})

/**
 * HELPERS
 */
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const number = Number(value)
  return Number.isFinite(number) ? number : null
}

/**
 * SEO & METADATA
 */
const pageTitle = `${b.value.title} | Specialized Orthodontics in ${b.value.city || 'Karachi'}`
const pageDesc = `Professional dental care with Dr. Safia and Dr. Ilyas. Specialized in ${b.value.category.toLowerCase()} and orthodontics in ${b.value.city}. 5-star rated expert services.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineWebSite({ name: b.value.title }),
  defineWebPage(),
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.street,
      addressLocality: b.value.city,
      postalCode: b.value.postalCode,
      addressCountry: b.value.country
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.reviewCount > 0 ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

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

/**
 * INTERFACE STATE
 */
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const imageError = ref(false)

onMounted(() => {
  const date = new Date()
  const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: b.value.timezone }
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', options).format(date)
  } catch {
    todayDay.value = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'][date.getDay()]
  }
  
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

/**
 * CONTACT FORM LOGIC
 */
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.name.trim()} via the website`)
  const body = encodeURIComponent(
    `Name: ${form.name.trim()}\n` +
    `Email: ${form.email.trim()}\n` +
    `Phone: ${form.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${form.message.trim()}`
  )

  const mailtoUrl = `mailto:${b.value.phone ? 'info@example.com' : ''}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

/**
 * MAPS & NAVIGATION
 */
const mapsUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/search/?api=1&query=${b.value.lat},${b.value.lng}`
  }
  if (b.value.address) {
    return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
  }
  return '#'
})

const embedUrl = computed(() => {
  if (b.value.lat && b.value.lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACEME&q=${b.value.lat},${b.value.lng}`.replace('REPLACEME', '') // Iframe fallback often works without key for simple queries or we use search
  }
  return null
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Accessibility: Skip Link -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100 h-16 md:h-20">
      <div class="max-w-7xl mx-auto px-4 h-full flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl md:text-2xl font-bold tracking-tight text-slate-900">
            Dento<span class="text-(--brand)">facial</span>
          </span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in ['Services', 'Reviews', 'About', 'Contact']" :key="link" :href="`#${link.toLowerCase()}`" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
            {{ link }}
          </a>
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen" 
          class="md:hidden p-2 text-slate-600 outline-hidden focus:ring-2 focus:ring-teal-500 rounded-lg"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Toggle Menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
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
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute top-16 left-0 right-0 bg-white border-b border-slate-100 shadow-xl md:hidden">
          <nav class="flex flex-col p-4 gap-4">
            <a v-for="link in ['Services', 'Reviews', 'About', 'Contact']" :key="link" :href="`#${link.toLowerCase()}`" @click="isMenuOpen = false" class="text-lg font-medium p-2 text-slate-800 border-b border-slate-50">
              {{ link }}
            </a>
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" block class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 mt-2">
              Call {{ b.phone }}
            </UButton>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative pt-32 pb-16 md:pt-48 md:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="z-10 text-center lg:text-left">
            <UBadge variant="subtle" color="primary" class="mb-6 px-4 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) font-semibold uppercase tracking-wider text-xs">
              {{ b.category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 leading-[1.1] mb-6 text-balance">
              Expert Smiles with <br class="hidden md:block" /> 
              <span class="text-(--brand)">Dr. Safia & Dr. Ilyas</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0">
              Specialized dentofacial orthodontics and emergency dental care in the heart of Karachi. Providing professional, compassionate treatment for your family's dental needs.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton :to="`tel:${b.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 rounded-full shadow-lg shadow-teal-500/20">
                Call for Appointment
              </UButton>
              <UButton v-if="b.address" :to="mapsUrl" target="_blank" size="xl" color="neutral" variant="outline" class="px-8 rounded-full border-slate-200 hover:bg-slate-50">
                Get Directions
              </UButton>
            </div>
            
            <div v-if="b.reviewCount > 0" class="mt-10 flex items-center justify-center lg:justify-start gap-3">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-sm font-medium text-slate-700">5.0 / 5.0 based on customer reviews</span>
            </div>
          </div>

          <div class="relative group">
            <div class="absolute inset-0 bg-(--brand) rounded-3xl rotate-3 opacity-10 group-hover:rotate-1 transition-transform duration-500"></div>
            <div class="relative bg-slate-100 rounded-3xl overflow-hidden aspect-[4/3] shadow-2xl">
              <img 
                v-if="b.thumbnail && !imageError" 
                :src="b.thumbnail" 
                :alt="b.title" 
                class="w-full h-full object-cover" 
                loading="eager" 
                fetchpriority="high"
                referrerpolicy="no-referrer"
                @error="imageError = true"
              />
              <div v-else class="w-full h-full flex items-center justify-center bg-linear-to-br from-teal-500 to-emerald-600">
                <UIcon name="i-lucide-stethoscope" class="size-24 text-white/40" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center">
            <div class="text-3xl font-bold text-slate-900 mb-1">5.0</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-tight">Average Rating</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-slate-900 mb-1">Emergency</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-tight">Specialized Care</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-slate-900 mb-1">DHA Phase V</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-tight">Prime Location</div>
          </div>
          <div class="text-center">
            <div class="text-3xl font-bold text-slate-900 mb-1">Expert</div>
            <div class="text-sm text-slate-500 font-medium uppercase tracking-tight">Orthodontists</div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Our Specialized Services</h2>
            <p class="text-slate-600 max-w-2xl mx-auto">Providing comprehensive dental solutions with a focus on facial aesthetics and long-term oral health.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-teal-100 rounded-xl flex items-center justify-center text-teal-600 mb-6">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Orthodontic Braces</h3>
              <p class="text-slate-600 leading-relaxed">Correction of misaligned teeth and jaw irregularities using advanced orthodontic techniques tailored for both children and adults.</p>
            </div>
            <div class="p-8 rounded-2xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-rose-100 rounded-xl flex items-center justify-center text-rose-600 mb-6">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Emergency Care</h3>
              <p class="text-slate-600 leading-relaxed">Prompt assistance for dental emergencies, including loose wires, pain management, and urgent repairs, often available even after hours.</p>
            </div>
            <div class="p-8 rounded-2xl bg-white border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div class="size-12 bg-sky-100 rounded-xl flex items-center justify-center text-sky-600 mb-6">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Facial Aesthetics</h3>
              <p class="text-slate-600 leading-relaxed">Specialized dentofacial treatments that focus on the harmony between your teeth and facial structure for a confident, natural smile.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-(--brand-soft) scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Expert Dental Care You Can Trust</h2>
            <div class="space-y-4 text-slate-700 leading-relaxed">
              <p>
                Located in the Saba Commercial Area of Defence Phase V, Karachi, Dentofacial Orthodontics is led by the dedicated team of **Dr. Safia and Dr. Ilyas**. We specialize in providing high-quality orthodontic solutions and are recognized for our commitment to patient well-being.
              </p>
              <p>
                Our clinic is designed to be a welcoming space for the community. We take pride in our "best ever service" as noted by our patients, ensuring that every visit is comfortable and effective. Whether it's a routine consultation or a late-night emergency, we strive to facilitate the public with prompt and kind assistance.
              </p>
            </div>
            <div class="mt-8 grid sm:grid-cols-2 gap-4">
              <div class="flex items-center gap-3 text-slate-800 font-medium">
                <UIcon name="i-lucide-check-circle-2" class="text-teal-600 size-5" />
                DHA Phase V Location
              </div>
              <div class="flex items-center gap-3 text-slate-800 font-medium">
                <UIcon name="i-lucide-check-circle-2" class="text-teal-600 size-5" />
                Emergency Availability
              </div>
              <div class="flex items-center gap-3 text-slate-800 font-medium">
                <UIcon name="i-lucide-check-circle-2" class="text-teal-600 size-5" />
                Specialized Orthodontics
              </div>
              <div class="flex items-center gap-3 text-slate-800 font-medium">
                <UIcon name="i-lucide-check-circle-2" class="text-teal-600 size-5" />
                5-Star Patient Reviews
              </div>
            </div>
          </div>
          <div class="bg-white p-8 rounded-3xl shadow-xl shadow-teal-900/5">
            <h3 class="text-2xl font-bold mb-6">Why Patients Choose Us</h3>
            <div class="space-y-6">
              <div class="flex gap-4">
                <div class="shrink-0 size-10 rounded-full bg-teal-100 flex items-center justify-center text-teal-700 font-bold">1</div>
                <div>
                  <h4 class="font-bold text-slate-900">Compassionate Care</h4>
                  <p class="text-sm text-slate-600">Reviewers frequently mention the kindness and promptness of our doctors, especially during urgent situations.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="shrink-0 size-10 rounded-full bg-teal-100 flex items-center justify-center text-teal-700 font-bold">2</div>
                <div>
                  <h4 class="font-bold text-slate-900">Modern Facilities</h4>
                  <p class="text-sm text-slate-600">Our clinic provides a "Good Space" to facilitate the public with the best possible environment for treatment.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="shrink-0 size-10 rounded-full bg-teal-100 flex items-center justify-center text-teal-700 font-bold">3</div>
                <div>
                  <h4 class="font-bold text-slate-900">Convenient Access</h4>
                  <p class="text-sm text-slate-600">Situated opposite McDonald's on Sea View Road, we are easily accessible for residents of DHA and surrounding areas.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Patient Experiences</h2>
              <p class="text-slate-600">What our patients say about their journey to a perfect smile.</p>
            </div>
            <div class="flex items-center gap-4 bg-slate-50 px-6 py-3 rounded-2xl border border-slate-100">
              <span class="text-3xl font-bold text-slate-900">5.0</span>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <div class="text-xs text-slate-500 font-semibold uppercase tracking-wider">{{ b.reviewCount }} Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b.reviews" :key="review.id" class="p-8 bg-white border border-slate-100 rounded-3xl shadow-xs hover:shadow-lg transition-all">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.avatar" :alt="review.name" size="lg" class="bg-teal-50 text-teal-700 font-bold" />
                <div>
                  <div class="font-bold text-slate-900 line-clamp-1">{{ review.name }}</div>
                  <div class="text-xs text-slate-400">{{ review.date }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
              </div>
              <blockquote class="text-slate-600 text-sm leading-relaxed italic">
                "{{ review.text }}"
              </blockquote>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid CTA -->
      <section class="py-20 bg-slate-900 text-white relative overflow-hidden">
        <div class="absolute top-0 right-0 w-96 h-96 bg-teal-500/20 blur-[120px] -translate-y-1/2 translate-x-1/2"></div>
        <div class="absolute bottom-0 left-0 w-64 h-64 bg-emerald-500/10 blur-[100px] translate-y-1/2 -translate-x-1/2"></div>
        
        <div class="max-w-4xl mx-auto px-4 text-center relative z-10">
          <h2 class="text-3xl md:text-5xl font-bold mb-8 text-balance">Ready to Transform Your Smile?</h2>
          <p class="text-teal-100 text-lg md:text-xl mb-12 opacity-90">
            Book your consultation today with Karachi's specialized orthodontic experts.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-6">
            <UButton :to="`tel:${b.phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 rounded-full h-14 text-lg">
              Call {{ b.phone }}
            </UButton>
            <a href="#contact" class="text-white hover:text-teal-300 font-semibold transition-colors text-lg flex items-center gap-2">
              Send an Enquiry <UIcon name="i-lucide-arrow-right" />
            </a>
          </div>
        </div>
      </section>

      <!-- Contact & Hours & Map -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            
            <!-- Contact Info & Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit Our Clinic</h2>
              
              <div class="space-y-8 mb-12">
                <div class="flex gap-4">
                  <div class="size-10 rounded-full bg-slate-50 flex items-center justify-center text-teal-600 shrink-0">
                    <UIcon name="i-lucide-map-pin" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Location</h4>
                    <p class="text-slate-600 leading-relaxed">{{ b.address }}</p>
                    <a :href="mapsUrl" target="_blank" class="text-(--brand) font-semibold text-sm inline-flex items-center gap-1 mt-2 hover:underline">
                      Open in Google Maps <UIcon name="i-lucide-external-link" class="size-3" />
                    </a>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="size-10 rounded-full bg-slate-50 flex items-center justify-center text-teal-600 shrink-0">
                    <UIcon name="i-lucide-phone" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 mb-1">Phone</h4>
                    <p class="text-slate-600">{{ b.phone }}</p>
                  </div>
                </div>
              </div>

              <!-- Hours -->
              <div class="bg-slate-50 p-8 rounded-3xl border border-slate-100">
                <h3 class="font-bold text-slate-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="text-teal-600" />
                  Opening Hours
                </h3>
                <div v-if="Object.keys(b.hours).length > 0" class="space-y-3">
                  <div 
                    v-for="(time, day) in b.hours" 
                    :key="day" 
                    class="flex justify-between items-center text-sm py-1 border-b border-slate-200/50 last:border-0"
                    :class="{ 'font-bold text-teal-700': todayDay === day }"
                  >
                    <span>{{ day }}</span>
                    <span v-if="todayDay === day" class="ml-2 text-[10px] bg-teal-100 text-teal-800 px-1.5 py-0.5 rounded uppercase">Today</span>
                    <span class="text-slate-600">{{ time }}</span>
                  </div>
                </div>
                <div v-else class="text-slate-600 text-sm italic">
                  Please call {{ b.phone }} to confirm current availability or for emergency assistance.
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-10 rounded-3xl border border-slate-100 shadow-sm">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send a Message</h3>
              <p class="text-slate-500 mb-8 text-sm">Have a question or want to book? Fill out the form below.</p>

              <form @submit.prevent="submitForm" class="space-y-5">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" name="website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-5">
                  <div>
                    <label for="name" class="block text-sm font-semibold text-slate-700 mb-2">Your Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required 
                      maxlength="100"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden transition-all"
                      placeholder="John Doe"
                      autocomplete="name"
                    />
                  </div>
                  <div>
                    <label for="email" class="block text-sm font-semibold text-slate-700 mb-2">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required 
                      maxlength="254"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden transition-all"
                      placeholder="john@example.com"
                      autocomplete="email"
                    />
                  </div>
                </div>

                <div>
                  <label for="phone" class="block text-sm font-semibold text-slate-700 mb-2">Phone Number</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden transition-all"
                    placeholder="+92 XXX XXXXXXX"
                    autocomplete="tel"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-700 mb-2">How can we help? *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden transition-all resize-none"
                    placeholder="Tell us about your dental needs..."
                  ></textarea>
                </div>

                <div class="pt-2">
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :disabled="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 rounded-xl font-bold shadow-lg shadow-teal-500/10"
                  >
                    {{ formStatus === 'sending' ? 'Preparing Email...' : 'Open Email Application' }}
                  </UButton>
                  <p class="text-[11px] text-slate-400 mt-3 text-center leading-relaxed">
                    This form opens your email app with your message ready to send. We never store your data.
                  </p>
                </div>

                <Transition
                  enter-active-class="transition duration-300 ease-out"
                  enter-from-class="opacity-0 translate-y-2"
                  enter-to-class="opacity-100 translate-y-0"
                >
                  <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-800 rounded-xl text-sm font-medium border border-emerald-100 flex gap-3">
                    <UIcon name="i-lucide-check-circle" class="shrink-0 size-5" />
                    <div>
                      <p class="font-bold">Message Ready!</p>
                      <p class="text-xs opacity-90">Your email app should have opened. If it didn't, please contact us directly at our phone number.</p>
                    </div>
                  </div>
                  <div v-else-if="formStatus === 'error'" class="p-4 bg-rose-50 text-rose-800 rounded-xl text-sm font-medium border border-rose-100 flex gap-3">
                    <UIcon name="i-lucide-alert-circle" class="shrink-0 size-5" />
                    <p>Please fill in all required fields correctly.</p>
                  </div>
                </Transition>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="b.reviewCount > 0" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-center text-slate-900 mb-12">Frequently Asked Questions</h2>
          <UAccordion 
            :items="[
              { label: 'Where is the clinic located?', content: `We are located at ${b.address}, conveniently opposite McDonald\\'s in the Saba Commercial Area, DHA Phase V, Karachi.` },
              { label: 'Do you handle dental emergencies?', content: 'Yes, we are specialists in emergency dental care. If you have a loose wire, broken brace, or sudden pain, please call Dr. Ilyas at ' + b.phone + ' immediately.' },
              { label: 'What dental insurance or payment methods do you accept?', content: 'We accept various payment methods. For specific insurance queries or cost estimates for orthodontic treatment, please contact us directly.' },
              { label: 'How can I book an appointment?', content: 'You can book an appointment by calling us directly at ' + b.phone + '. We recommend calling ahead to ensure a timely consultation with Dr. Safia or Dr. Ilyas.' }
            ]" 
            color="primary" 
            variant="ghost"
            class="bg-white rounded-2xl border border-slate-100 p-2"
          />
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="col-span-2">
            <div class="text-white text-2xl font-bold mb-6">
              Dento<span class="text-teal-500">facial</span> Orthodontics
            </div>
            <p class="max-w-md mb-8 leading-relaxed">
              Specialized dental care led by Dr. Safia and Dr. Ilyas. Committed to providing Karachi with elite orthodontic solutions and prompt emergency services.
            </p>
            <div class="flex gap-4">
              <a v-if="b.phone" :href="`tel:${b.phone}`" class="size-10 rounded-full bg-slate-900 flex items-center justify-center text-white hover:bg-teal-600 transition-colors">
                <UIcon name="i-lucide-phone" />
              </a>
              <a v-if="b.address" :href="mapsUrl" target="_blank" class="size-10 rounded-full bg-slate-900 flex items-center justify-center text-white hover:bg-teal-600 transition-colors">
                <UIcon name="i-lucide-map-pin" />
              </a>
            </div>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li><a href="#services" class="hover:text-white transition-colors">Specialized Services</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About the Doctors</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Visit & Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Our Location</h4>
            <p class="text-sm leading-relaxed mb-4">
              {{ b.address }}
            </p>
            <div class="text-teal-500 font-bold text-sm">{{ b.city }}, {{ b.country }}</div>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-900 flex flex-col md:flex-row justify-between gap-4 text-xs">
          <div>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</div>
          <div class="flex gap-6">
            <span>Specialized Orthodontic Practice</span>
            <span>Karachi, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-[0_-8px_20px_rgba(0,0,0,0.05)]">
      <div class="flex gap-4">
        <UButton v-if="b.phone" :to="`tel:${b.phone}`" block class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white h-12 font-bold rounded-xl">
          Call Now
        </UButton>
        <UButton v-if="b.address" :to="mapsUrl" target="_blank" color="neutral" variant="outline" class="h-12 w-14 flex items-center justify-center rounded-xl border-slate-200">
          <UIcon name="i-lucide-map" class="size-5" />
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}
</style>
</template>
