<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// 1. Data Fetching
const { data: info } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Normalization Helpers
const b = computed(() => info.value || {})

function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return res.toLowerCase() === 'n/a' ? '' : res
}

function getArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

// 3. SEO & Meta
const title = computed(() => {
  const name = clean(b.value?.title) || 'La Fiore Salon'
  const city = clean(b.value?.complete_address?.city) || 'Islamabad'
  return `${name} | Beauty Salon in ${city}`
})

const description = computed(() => {
  const name = clean(b.value?.title) || 'La Fiore Salon'
  const rating = b.value?.review_rating
  const count = b.value?.review_count
  return `Experience signature hair artistry at ${name} in Islamabad. Rated ${rating}/5 by ${count} customers. Specialists in haircuts, styling, and coloring.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// 4. Schema Org
useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'La Fiore Salon',
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone || '',
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    priceRange: '$$'
  })
])

// 5. Reactive UI State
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

// 6. Navigation
const navLinks = computed(() => {
  const links = [
    { label: 'About', to: '#about' },
    { label: 'Services', to: '#services' }
  ]
  if (getArray(b.value?.user_reviews).length > 0) links.push({ label: 'Reviews', to: '#reviews' })
  links.push({ label: 'Hours', to: '#hours' })
  links.push({ label: 'Contact', to: '#contact' })
  return links
})

// 7. Form Submission
async function handleSubmit() {
  if (formStatus.value === 'sending') return
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  // Basic validation
  if (!form.name || !form.email || !form.message) {
    formStatus.value = 'error'
    return
  }

  const subject = encodeURIComponent(`Enquiry from ${form.name} via La Fiore Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const recipient = b.value?.emails?.[0] || 'info@lafiore.example'
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 8. Visual Helpers
const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&t=&z=15&ie=UTF8&iwloc=&output=embed`
  }
  const addr = encodeURIComponent(b.value?.address || '')
  return addr ? `https://maps.google.com/maps?q=${addr}&t=&z=15&ie=UTF8&iwloc=&output=embed` : null
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.value?.address || '')}`
})

const primaryAction = computed(() => {
  if (b.value?.phone) return { label: 'Call Now', to: `tel:${b.value.phone}`, icon: 'i-lucide-phone' }
  return { label: 'Get Directions', to: directionsUrl.value, icon: 'i-lucide-map-pin' }
})

const reviews = computed(() => {
  return getArray(b.value?.user_reviews)
    .filter(r => clean(r.Description || r.text_original))
    .slice(0, 6)
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 selection:bg-rose-100 selection:text-rose-900" 
    style="--brand: #be185d; --brand-dark: #9d174d; --brand-soft: #fff1f2; --brand-ink: #881337;">
    
    <!-- Accessibility: Skip to Content -->
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:border-2 focus:border-(--brand) focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100 transition-shadow duration-300" :class="{ 'shadow-sm': !isMenuOpen }">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-slate-900 uppercase">La Fiore Salon</span>
        </div>

        <!-- Desktop Navigation -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="primaryAction.to" size="md" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) text-white border-0 px-5">
            {{ primaryAction.label }}
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
          class="md:hidden p-2 rounded-md text-slate-600 hover:bg-slate-50 transition-colors"
          :aria-expanded="isMenuOpen" aria-controls="mobile-menu" aria-label="Toggle navigation">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 px-4 pt-2 pb-6 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="isMenuOpen = false" class="text-lg font-medium text-slate-700 py-2">
            {{ link.label }}
          </a>
          <UButton :to="primaryAction.to" size="lg" block color="primary" class="bg-(--brand) hover:bg-(--brand-dark) text-white border-0 mt-2">
            {{ primaryAction.label }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="max-w-2xl">
              <UBadge v-if="b.category" color="primary" variant="subtle" class="mb-6 bg-(--brand-soft) text-(--brand-ink) border-0 rounded-full px-4 py-1">
                {{ b.category }}
              </UBadge>
              <h1 class="text-5xl md:text-7xl font-bold tracking-tight text-slate-900 mb-6 leading-[1.1]">
                {{ b.title || 'La Fiore Salon' }}
              </h1>
              <p class="text-xl text-slate-600 mb-10 text-pretty leading-relaxed">
                Elevate your look with premium hair artistry in the heart of Islamabad. Experience personalized styling by Raymond and our expert team of professionals.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton :to="primaryAction.to" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white border-0 px-8 py-4 text-lg">
                  <template #leading>
                    <UIcon :name="primaryAction.icon" />
                  </template>
                  {{ primaryAction.label }}
                </UButton>
                <UButton href="#services" variant="outline" size="xl" class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 text-lg">
                  Explore Services
                </UButton>
              </div>

              <div v-if="b.review_rating" class="mt-12 flex items-center gap-4">
                <div class="flex gap-0.5 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-medium text-slate-900">{{ b.review_rating }} / 5.0 rating</span>
                <span class="text-slate-300">|</span>
                <span class="text-sm text-slate-500">{{ b.review_count }}+ reviews</span>
              </div>
            </div>

            <div class="relative">
              <div class="aspect-[3/4] rounded-3xl overflow-hidden shadow-2xl bg-slate-100 ring-8 ring-(--brand-soft)">
                <img 
                  v-if="b.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  decoding="async"
                  @error="(e) => (e.target as HTMLImageElement).classList.add('opacity-0')"
                />
                <div v-else class="w-full h-full flex items-center justify-center p-12 text-slate-300">
                  <UIcon name="i-lucide-flower-2" class="size-32" />
                </div>
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-slate-100 hidden sm:block max-w-[200px]">
                <p class="text-xs font-bold text-(--brand-ink) uppercase tracking-widest mb-1">Location</p>
                <p class="text-sm text-slate-600 leading-snug">{{ b.complete_address?.borough || 'G-11/2, Islamabad' }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="about" class="bg-slate-50 py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid md:grid-cols-3 gap-8 text-center">
            <div class="p-8 bg-white rounded-3xl shadow-sm border border-slate-100 transition-transform hover:-translate-y-1">
              <div class="size-12 bg-rose-50 rounded-2xl flex items-center justify-center text-rose-600 mx-auto mb-6">
                <UIcon name="i-lucide-scissors" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-2">Signature Artistry</h3>
              <p class="text-slate-600">Expert hair artist Raymond and the team focus on every detail to ensure you leave happy.</p>
            </div>
            <div class="p-8 bg-white rounded-3xl shadow-sm border border-slate-100 transition-transform hover:-translate-y-1">
              <div class="size-12 bg-blue-50 rounded-2xl flex items-center justify-center text-blue-600 mx-auto mb-6">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-2">Refreshed Style</h3>
              <p class="text-slate-600">Specializing in haircuts, blow-dries, and professional coloring tailored to your look.</p>
            </div>
            <div class="p-8 bg-white rounded-3xl shadow-sm border border-slate-100 transition-transform hover:-translate-y-1">
              <div class="size-12 bg-emerald-50 rounded-2xl flex items-center justify-center text-emerald-600 mx-auto mb-6">
                <UIcon name="i-lucide-users" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-2">Welcoming Team</h3>
              <p class="text-slate-600">Experience polite, humble, and professional service designed to make you feel comfortable.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-end justify-between gap-6 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-4xl md:text-5xl font-bold tracking-tight text-slate-900 mb-6">Our Services</h2>
              <p class="text-lg text-slate-600">Specialized beauty and hair treatments performed by our highly skilled team. We use high-quality products and modern techniques to achieve your desired look.</p>
            </div>
            <UButton :to="primaryAction.to" variant="link" class="text-(--brand-ink) font-bold text-lg p-0">
              Book your appointment <UIcon name="i-lucide-arrow-right" class="ml-2" />
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in ['Haircut & Styling', 'Professional Color', 'Blow-dry', 'Bespoke Treatments']" :key="service" 
              class="group relative aspect-square rounded-3xl overflow-hidden bg-slate-100 flex items-center justify-center p-8 text-center transition-all hover:bg-slate-200">
              <div class="relative z-10">
                <UIcon name="i-lucide-star" class="size-8 text-(--brand) mb-4 opacity-40 group-hover:opacity-100 transition-opacity" />
                <h3 class="text-2xl font-bold text-slate-900 mb-2">{{ service }}</h3>
                <p class="text-sm text-slate-500 uppercase tracking-widest font-bold">Signature Service</p>
              </div>
              <div class="absolute inset-0 bg-linear-to-b from-transparent to-white/50 opacity-0 group-hover:opacity-100 transition-opacity"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviews.length > 0" id="reviews" class="bg-slate-900 py-24 scroll-mt-24 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-bold mb-4">What Our Clients Say</h2>
            <div class="flex justify-center items-center gap-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <span class="text-lg font-medium">{{ b.review_rating }} Avg Rating</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" 
              class="bg-white/5 border border-white/10 p-8 rounded-3xl flex flex-col justify-between hover:border-white/20 transition-colors">
              <div>
                <div class="flex gap-1 text-amber-400 mb-6">
                  <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <p class="text-lg text-slate-300 italic mb-8 leading-relaxed">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>
              <div class="flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" class="border-2 border-white/10" />
                <div>
                  <p class="font-bold text-white">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500 uppercase tracking-widest">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
          
          <div class="mt-16 text-center">
            <UButton :to="b.link" target="_blank" variant="outline" class="text-white border-white/20 hover:bg-white/10 px-8">
              Read all {{ b.review_count }} reviews
            </UButton>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="hours" class="py-24 scroll-mt-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-start">
            <!-- Opening Hours -->
            <div>
              <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="text-(--brand)" />
                Opening Hours
              </h2>
              <div class="divide-y divide-slate-100 border-t border-slate-100">
                <div v-for="(hours, day) in b.open_hours" :key="day" 
                  class="py-4 flex justify-between items-center transition-colors"
                  :class="{ 'bg-(--brand-soft)/50 -mx-4 px-4 rounded-xl font-bold text-(--brand-ink)': todayDay === day }">
                  <span class="text-slate-700">{{ day }}</span>
                  <div class="flex flex-col items-end">
                    <span v-for="slot in hours" :key="slot" class="text-slate-900">{{ slot }}</span>
                    <span v-if="getArray(hours).length === 0" class="text-slate-400">Closed</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Location -->
            <div id="location">
              <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                Find Us
              </h2>
              <p class="text-slate-600 mb-6 leading-relaxed">
                {{ b.address }}
              </p>
              
              <div class="aspect-video rounded-3xl overflow-hidden bg-slate-100 shadow-inner mb-8 border border-slate-100">
                <iframe 
                  v-if="mapUrl" 
                  :src="mapUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Business location map"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center text-slate-400">
                  <UIcon name="i-lucide-map" class="size-12 mb-4" />
                  <p>Map unavailable</p>
                </div>
              </div>

              <UButton :to="directionsUrl" target="_blank" size="lg" block class="bg-slate-900 hover:bg-black text-white px-6">
                Open in Google Maps
              </UButton>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div>
              <h2 class="text-4xl font-bold mb-6">Get in Touch</h2>
              <p class="text-lg text-slate-600 mb-12">
                Have questions about our services or want to book a transformation? Reach out to us through any of the following methods or fill out the form.
              </p>

              <div class="space-y-8">
                <div v-if="b.phone" class="flex items-start gap-4">
                  <div class="size-10 bg-white rounded-xl shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold hover:text-(--brand-ink) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 bg-white rounded-xl shadow-sm border border-slate-100 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="text-(--brand)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest mb-1">Address</p>
                    <p class="text-slate-900 font-medium">{{ b.address }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-slate-100">
              <h3 class="text-2xl font-bold mb-2">Send a Message</h3>
              <p class="text-slate-500 mb-8">This form opens your email app with your message ready to send.</p>

              <form @submit.prevent="handleSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="flex flex-col gap-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input id="name" v-model="form.name" required type="text" maxlength="100" class="h-12 px-4 rounded-xl bg-slate-50 border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all" />
                  </div>
                  <div class="flex flex-col gap-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input id="email" v-model="form.email" required type="email" maxlength="254" class="h-12 px-4 rounded-xl bg-slate-50 border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all" />
                  </div>
                </div>

                <div class="flex flex-col gap-2">
                  <label for="tel" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                  <input id="tel" v-model="form.phone" type="tel" maxlength="30" class="h-12 px-4 rounded-xl bg-slate-50 border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all" />
                </div>

                <div class="flex flex-col gap-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000" class="p-4 rounded-xl bg-slate-50 border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all resize-none"></textarea>
                </div>

                <UButton type="submit" size="xl" block :loading="formStatus === 'sending'" :disabled="formStatus === 'success'" class="bg-(--brand) hover:bg-(--brand-dark) text-white h-14 text-lg">
                  {{ formStatus === 'success' ? 'Email App Opened' : 'Open Email App' }}
                </UButton>

                <p v-if="formStatus === 'success'" class="text-center text-emerald-600 font-medium" aria-live="polite">
                  Your email application should have opened. If it did not, contact us directly at {{ b.emails?.[0] || b.phone }}.
                </p>
                <p v-if="formStatus === 'error'" class="text-center text-rose-600 font-medium" aria-live="polite">
                  Please complete all required fields correctly.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-100 pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <span class="text-2xl font-bold tracking-tight text-slate-900 uppercase mb-6 block">La Fiore Salon</span>
            <p class="text-slate-500 max-w-sm mb-8 leading-relaxed">
              Signature beauty artistry in Islamabad. Experience exceptional styling and personalized service from Raymond and our professional team.
            </p>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-sm">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.to">
                <a :href="link.to" class="text-slate-600 hover:text-(--brand-ink) transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold text-slate-900 mb-6 uppercase tracking-widest text-sm">Business Info</h4>
            <ul class="space-y-4">
              <li class="text-slate-600 flex gap-2">
                <UIcon name="i-lucide-map-pin" class="shrink-0" />
                {{ b.complete_address?.city || 'Islamabad' }}, Pakistan
              </li>
              <li v-if="b.phone" class="text-slate-600 flex gap-2">
                <UIcon name="i-lucide-phone" class="shrink-0" />
                {{ b.phone }}
              </li>
              <li v-if="b.review_rating" class="text-slate-600 flex gap-2">
                <UIcon name="i-lucide-star" class="shrink-0 text-amber-400" />
                {{ b.review_rating }} Rating
              </li>
            </ul>
          </div>
        </div>
        <div class="pt-8 border-t border-slate-50 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-400 text-sm">
          <p>© {{ new Date().getFullYear() }} {{ b.title || 'La Fiore Salon' }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-slate-600">Maps</a>
            <a v-if="b.reviews_link" :href="b.reviews_link" target="_blank" rel="noopener noreferrer" class="hover:text-slate-600">Reviews</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-50 md:hidden bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[calc(env(safe-area-inset-bottom)+12px)] flex gap-3 shadow-2xl">
      <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="lg" block class="flex-1 bg-(--brand) hover:bg-(--brand-dark) text-white h-12">
        <template #leading><UIcon name="i-lucide-phone" /></template>
        Call
      </UButton>
      <UButton :to="directionsUrl" target="_blank" size="lg" block class="flex-1 bg-slate-900 hover:bg-black text-white h-12">
        <template #leading><UIcon name="i-lucide-map-pin" /></template>
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #be185d;
  --brand-dark: #9d174d;
  --brand-soft: #fff1f2;
  --brand-ink: #881337;
}

.text-balance {
  text-wrap: balance;
}

.text-pretty {
  text-wrap: pretty;
}
</style>
