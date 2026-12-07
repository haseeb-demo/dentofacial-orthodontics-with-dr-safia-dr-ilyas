<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Normalization Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function safeNumber(val: unknown): number | null {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const businessName = computed(() => cleanString(b.value?.title) || 'Dentofacial Orthodontics')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Care')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const fullAddress = computed(() => {
  const addr = b.value?.complete_address
  return addr ? [addr.street, addr.borough, addr.city, addr.postal_code].filter(Boolean).join(', ') : cleanString(b.value?.address)
})

const seoTitle = `${businessName.value} | ${businessCategory.value} in ${city.value}`
const seoDescription = `Professional orthodontic and emergency dental services in ${city.value}. Committed to high-quality patient care and expert dental treatment.`

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: seoTitle
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Form Logic
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${encodeURIComponent('info@example.com')}?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via the website')}&body=${encodeURIComponent('Name: ' + form.value.name + '\nEmail: ' + form.value.email + '\nPhone: ' + form.value.phone + '\n\nMessage:\n' + form.value.message)}`
  window.location.href = mailto
  status.value = 'success'
}

const isMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    <header class="sticky top-0 z-50 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <span class="text-xl font-bold tracking-tight text-(--brand-ink)">{{ businessName }}</span>
        
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${b?.phone}`" variant="solid" color="primary">Call Now</UButton>
        </div>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 md:py-32">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <UBadge variant="subtle" class="mb-4">{{ businessCategory }}</UBadge>
            <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight mb-6 text-balance">{{ businessName }}</h1>
            <p class="text-xl text-gray-600 mb-8 max-w-lg">Expert orthodontic care and emergency dental services in the heart of {{ city }}. Dedicated to your smile's health and comfort.</p>
            <div class="flex gap-4">
              <UButton to="#contact" size="xl">Book Appointment</UButton>
              <UButton to="https://www.google.com/maps/search/?api=1&query=Dentofacial+Orthodontics+Karachi" target="_blank" variant="outline" size="xl">Get Directions</UButton>
            </div>
          </div>
          <div v-if="b?.thumbnail" class="rounded-2xl overflow-hidden shadow-2xl">
            <img :src="b.thumbnail" :alt="businessName" class="w-full h-auto object-cover aspect-video" loading="eager" fetchpriority="high" referrerpolicy="no-referrer">
          </div>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="max-w-3xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold mb-6">About Our Practice</h2>
          <p class="text-lg leading-relaxed text-gray-700">Providing specialized dentofacial orthodontic treatments and urgent care to the community. Our practice is committed to delivering personalized dental solutions with professionalism and kindness.</p>
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold text-center mb-12">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in (b?.user_reviews || []).slice(0, 3)" :key="review.review_id" class="p-6 rounded-xl border border-gray-100 shadow-sm bg-white">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-semibold text-sm">{{ review.Name }}</p>
                <div class="flex text-(--brand)">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
                </div>
              </div>
            </div>
            <p class="text-gray-600 italic line-clamp-4">"{{ review.Description }}"</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="mb-8 text-gray-600">Have an emergency or need an orthodontic consultation? Reach out directly.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone || 'Not available' }}</div>
              <div class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ fullAddress }}</div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
            <div class="space-y-4">
              <input type="hidden" name="website" v-model="form.website" tabindex="-1" aria-hidden="true" />
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full border rounded-md p-2" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full border rounded-md p-2" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required rows="4" class="w-full border rounded-md p-2" />
              </div>
              <button type="submit" class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-3 rounded-md transition-colors" :disabled="status === 'sending'">
                {{ status === 'sending' ? 'Opening Email...' : 'Send Message' }}
              </button>
              <p class="text-xs text-gray-500 text-center">This form opens your email app with your message ready to send.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-10 border-t border-gray-100 text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t border-gray-200 pb-[env(safe-area-inset-bottom)] flex gap-4">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center">Call</UButton>
      <UButton to="#contact" variant="outline" class="flex-1 justify-center">Message</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
