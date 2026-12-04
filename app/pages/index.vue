<script setup lang="ts">
import { computed, ref } from 'vue'

// --- Business Data Source of Truth ---
const business = {
  title: "La Fiore Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Adnan market, Street 59 Ibn-e-Sina Rd, G-11/2 G 11/2 G-11, Islamabad, Pakistan",
  phone: "+92 309 3099999",
  review_count: 230,
  review_rating: 4.3,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLexcDcWcQJigpx478lv8mpjMU0Tpw4JJRmxTwvmGLBgvXTMQfwBIHFQ4ZvDPP09HkowbbqWES0Ihs9HcOVe0NIJnjztx7_THYHm42oUZAsgx3sKDIWzl-TK9DPoYQlpm1ytv7pNMqd3cHge=w408-h544-k-no",
  open_hours: {
    "Monday": ["10 AM–8:25 PM"],
    "Tuesday": ["10 AM–8:25 PM"],
    "Wednesday": ["10 AM–8:25 PM"],
    "Thursday": ["10 AM–8:25 PM"],
    "Friday": ["10 AM–8:25 PM"],
    "Saturday": ["10 AM–8:25 PM"],
    "Sunday": ["10 AM–8:25 PM"]
  },
  latitude: 33.6720455,
  longitude: 72.9915146,
  google_maps_link: "https://www.google.com/maps/place/La+Fiore+Salon/data=!4m7!3m6!1s0x38dfbd4b285a85e7:0xaaa60a3db61cfdd2!8m2!3d33.6720455!4d72.9915146!16s%2Fg%2F11qndpjgdf!19sChIJ54VaKEu93zgR0v0ctj0Kpqo",
  user_reviews: [
    {
      "Name": "Mahvash Khalid",
      "Rating": 5,
      "Description": "I had an amazing experience with Raymond and his exceptional team! Raymond gave me a fantastic haircut and blow-dry, exactly as I wanted. The whole team was friendly, professional, and made me feel so welcome.",
      "When": "5 months ago"
    },
    {
      "Name": "schanze qureshi",
      "Rating": 5,
      "Description": "I got my cut and dye by Raymond about two weeks ago and am thrilled by the results! He makes sure to take his time with each client and will never rush through his work.",
      "When": "7 months ago"
    },
    {
      "Name": "kunza sarwar",
      "Rating": 5,
      "Description": "I got my hair cut from Raymond yesterday. What an amazing experience. Such a skilled person. He gave attention to every detail, suggested what would look good on my face cut.",
      "When": "10 months ago"
    }
  ]
}

// --- SEO & Metadata ---
useSeoMeta({
  title: `${business.title} | Premium ${business.category} in Islamabad`,
  description: `Experience exceptional hair artistry and beauty treatments at ${business.title}. Led by Signature Hair Artist Raymond, we offer professional haircuts, coloring, and blow-dries in Islamabad.`,
  ogTitle: `${business.title} - Islamabad's Premier Salon`,
  ogDescription: `Book your appointment with Raymond and the expert team at ${business.title} for world-class hair and beauty services.`,
  ogImage: business.thumbnail,
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: { lang: 'en' },
  link: [{ rel: 'canonical', href: 'https://lafiore-salon.com' }] // Fallback placeholder if no website in JSON
})

// --- MANDATORY OG IMAGE ---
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

// --- Logic & Helpers ---
const isMenuOpen = ref(false)
const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
]

const services = [
  { title: 'Signature Haircuts', description: 'Expertly crafted cuts tailored to your face shape and personal style by Raymond.', icon: 'i-lucide-scissors' },
  { title: 'Premium Coloring', description: 'Professional dye and highlights using high-quality products for lasting radiance.', icon: 'i-lucide-palette' },
  { title: 'Blow-Dry & Styling', description: 'Professional styling for everyday elegance or special occasions.', icon: 'i-lucide-wind' },
  { title: 'Hair Consultations', description: 'Personalized advice on hair health, maintenance, and trend-focused transformations.', icon: 'i-lucide-sparkles' }
]

const today = computed(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  return days[new Date().getDay()]
})

const formatPhone = (phone: string) => phone.replace(/\s+/g, '')

const scrollTo = (id: string) => {
  isMenuOpen.value = false
  const el = document.querySelector(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans selection:bg-rose-100 selection:text-rose-900">
    <!-- Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-20 items-center">
          <div class="flex-shrink-0 flex items-center">
            <span class="text-2xl font-bold tracking-tight text-gray-900">
              LA FIORE<span class="text-rose-600">.</span>
            </span>
          </div>

          <!-- Desktop Links -->
          <div class="hidden md:flex space-x-8 items-center">
            <a 
              v-for="link in navLinks" 
              :key="link.name" 
              :href="link.href"
              @click.prevent="scrollTo(link.href)"
              class="text-sm font-medium text-gray-600 hover:text-rose-600 transition-colors"
            >
              {{ link.name }}
            </a>
            <UButton
              size="lg"
              color="black"
              variant="solid"
              class="rounded-full px-6"
              :to="`tel:${formatPhone(business.phone)}`"
            >
              Book Now
            </UButton>
          </div>

          <!-- Mobile Toggle -->
          <div class="md:hidden">
            <UButton
              color="gray"
              variant="ghost"
              :icon="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'"
              @click="isMenuOpen = !isMenuOpen"
            />
          </div>
        </div>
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
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-gray-100 py-4 px-4 space-y-4">
          <a 
            v-for="link in navLinks" 
            :key="link.name" 
            :href="link.href"
            @click.prevent="scrollTo(link.href)"
            class="block text-base font-medium text-gray-700 py-2"
          >
            {{ link.name }}
          </a>
          <UButton
            block
            size="lg"
            color="black"
            class="rounded-xl"
            :to="`tel:${formatPhone(business.phone)}`"
          >
            Call to Book
          </UButton>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section id="home" class="relative pt-10 pb-20 lg:pt-20 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-8 text-center lg:text-left">
              <div class="inline-flex items-center px-3 py-1 rounded-full bg-rose-50 text-rose-700 text-sm font-medium">
                <UIcon name="i-lucide-star" class="mr-2" />
                {{ business.review_rating }} Rating ({{ business.review_count }} Reviews)
              </div>
              <h1 class="text-5xl lg:text-7xl font-bold text-gray-900 tracking-tight leading-tight">
                Sculpting Beauty with <span class="text-rose-600 italic">Signature Artistry.</span>
              </h1>
              <p class="text-lg text-gray-600 max-w-xl mx-auto lg:mx-0">
                Islamabad's premier destination for high-end hair design and beauty. Led by the renowned Signature Hair Artist Raymond, we transform your look with precision and care.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton
                  size="xl"
                  color="rose"
                  class="rounded-full px-10 py-4 shadow-lg shadow-rose-100"
                  :to="`tel:${formatPhone(business.phone)}`"
                >
                  Book Appointment
                </UButton>
                <UButton
                  size="xl"
                  color="gray"
                  variant="outline"
                  class="rounded-full px-10 py-4 bg-white"
                  @click="scrollTo('#services')"
                >
                  View Services
                </UButton>
              </div>
            </div>
            <div class="relative">
              <div class="absolute -top-12 -right-12 w-64 h-64 bg-rose-50 rounded-full blur-3xl opacity-60"></div>
              <div class="relative rounded-3xl overflow-hidden shadow-2xl aspect-[4/5] lg:aspect-[3/4]">
                <img 
                  :src="business.thumbnail" 
                  :alt="business.title"
                  class="w-full h-full object-cover"
                />
              </div>
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:block border border-gray-50">
                <p class="text-sm font-semibold text-gray-900">Raymond</p>
                <p class="text-xs text-gray-500">Signature Hair Artist</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">4.3/5</p>
              <p class="text-sm text-gray-500 uppercase tracking-wider">Average Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">{{ business.review_count }}+</p>
              <p class="text-sm text-gray-500 uppercase tracking-wider">Happy Clients</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">Expert</p>
              <p class="text-sm text-gray-500 uppercase tracking-wider">Hair Artists</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-gray-900">G-11/2</p>
              <p class="text-sm text-gray-500 uppercase tracking-wider">Islamabad Location</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="h-64 rounded-2xl bg-gray-100 overflow-hidden shadow-sm">
                    <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?q=80&w=1000&auto=format&fit=crop" alt="Salon Interior" class="w-full h-full object-cover" />
                  </div>
                  <div class="h-48 rounded-2xl bg-gray-100 overflow-hidden shadow-sm">
                    <img src="https://images.unsplash.com/photo-1521590832167-7bcbfaa6381f?q=80&w=1000&auto=format&fit=crop" alt="Hair styling" class="w-full h-full object-cover" />
                  </div>
                </div>
                <div class="pt-12">
                  <div class="h-96 rounded-2xl bg-gray-100 overflow-hidden shadow-sm">
                    <img src="https://images.unsplash.com/photo-1522335789203-aabd1fc54bc9?q=80&w=1000&auto=format&fit=crop" alt="Hair detail" class="w-full h-full object-cover" />
                  </div>
                </div>
              </div>
            </div>
            <div class="space-y-6 order-1 lg:order-2">
              <h2 class="text-sm font-bold text-rose-600 uppercase tracking-widest">Our Story</h2>
              <h3 class="text-4xl font-bold text-gray-900 leading-tight">Mastering the Art of Hair Design in the Heart of Islamabad.</h3>
              <p class="text-lg text-gray-600 leading-relaxed">
                At {{ business.title }}, we believe that hair is the ultimate form of self-expression. Our salon in G-11/2 is built on a foundation of technical excellence and creative passion. 
              </p>
              <p class="text-lg text-gray-600 leading-relaxed">
                Led by Raymond, a renowned signature hair artist, our team specializes in creating looks that are as unique as our clients. From the perfect haircut to high-fashion coloring, we dedicate ourselves to ensuring every guest leaves feeling refreshed and confident.
              </p>
              <div class="pt-4 flex items-center space-x-6 text-gray-900 font-medium">
                <div class="flex items-center">
                  <UIcon name="i-lucide-check-circle" class="text-rose-600 mr-2" />
                  Precision Cutting
                </div>
                <div class="flex items-center">
                  <UIcon name="i-lucide-check-circle" class="text-rose-600 mr-2" />
                  Luxury Atmosphere
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-sm font-bold text-rose-600 uppercase tracking-widest">Our Expertise</h2>
            <h3 class="text-4xl font-bold text-gray-900">Tailored Beauty Services</h3>
            <p class="text-gray-600 text-lg">Explore our range of professional hair and beauty treatments designed to enhance your natural beauty.</p>
          </div>
          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="service in services" 
              :key="service.title"
              class="bg-white p-8 rounded-3xl border border-gray-100 hover:border-rose-200 hover:shadow-xl transition-all duration-300 group"
            >
              <div class="w-14 h-14 rounded-2xl bg-rose-50 flex items-center justify-center text-rose-600 mb-6 group-hover:bg-rose-600 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="text-2xl" />
              </div>
              <h4 class="text-xl font-bold text-gray-900 mb-3">{{ service.title }}</h4>
              <p class="text-gray-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between mb-12 gap-6">
            <div class="space-y-4">
              <h2 class="text-sm font-bold text-rose-600 uppercase tracking-widest">Testimonials</h2>
              <h3 class="text-4xl font-bold text-gray-900">What Our Clients Say</h3>
            </div>
            <div class="flex items-center space-x-2 bg-gray-50 p-4 rounded-2xl border border-gray-100">
              <div class="flex text-rose-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="fill-current" />
              </div>
              <span class="font-bold text-gray-900">4.3 out of 5</span>
              <span class="text-gray-500 text-sm">({{ business.review_count }} total reviews)</span>
            </div>
          </div>
          <div class="grid md:grid-cols-3 gap-8">
            <div 
              v-for="review in business.user_reviews" 
              :key="review.Name"
              class="bg-gray-50 p-8 rounded-3xl border border-gray-100 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex text-rose-500">
                  <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="fill-current text-xs" />
                </div>
                <p class="text-gray-700 italic leading-relaxed">"{{ review.Description }}"</p>
              </div>
              <div class="mt-8 flex items-center space-x-4">
                <div class="w-12 h-12 rounded-full bg-rose-200 flex items-center justify-center font-bold text-rose-700">
                  {{ review.Name.charAt(0) }}
                </div>
                <div>
                  <p class="font-bold text-gray-900">{{ review.Name }}</p>
                  <p class="text-xs text-gray-500">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section id="location" class="py-24 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-start">
            <!-- Details -->
            <div class="space-y-12">
              <div class="space-y-6">
                <h3 class="text-3xl font-bold text-gray-900">Visit Us</h3>
                <div class="space-y-4">
                  <div class="flex items-start">
                    <div class="w-10 h-10 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 mr-4 flex-shrink-0">
                      <UIcon name="i-lucide-map-pin" />
                    </div>
                    <div>
                      <p class="font-semibold text-gray-900">Address</p>
                      <p class="text-gray-600">{{ business.address }}</p>
                      <a :href="business.google_maps_link" target="_blank" class="text-rose-600 font-medium hover:underline text-sm mt-1 inline-block">Get Directions</a>
                    </div>
                  </div>
                  <div class="flex items-start">
                    <div class="w-10 h-10 rounded-full bg-rose-50 flex items-center justify-center text-rose-600 mr-4 flex-shrink-0">
                      <UIcon name="i-lucide-phone" />
                    </div>
                    <div>
                      <p class="font-semibold text-gray-900">Phone</p>
                      <a :href="`tel:${formatPhone(business.phone)}`" class="text-gray-600 hover:text-rose-600 transition-colors">{{ business.phone }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <div class="bg-white p-8 rounded-3xl border border-gray-100 shadow-sm">
                <h4 class="text-xl font-bold text-gray-900 mb-6 flex items-center">
                  <UIcon name="i-lucide-clock" class="mr-2 text-rose-600" />
                  Opening Hours
                </h4>
                <div class="space-y-3">
                  <div 
                    v-for="(hours, day) in business.open_hours" 
                    :key="day"
                    class="flex justify-between items-center py-1"
                    :class="{'text-rose-600 font-bold': day === today}"
                  >
                    <span class="text-sm lg:text-base">{{ day }}</span>
                    <span class="text-sm font-medium">{{ hours[0] }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Placeholder -->
            <div class="h-full min-h-[400px] bg-white rounded-3xl overflow-hidden border border-gray-200 shadow-sm relative group">
              <div class="absolute inset-0 bg-gray-100 flex flex-col items-center justify-center space-y-4 p-8 text-center">
                <div class="w-16 h-16 rounded-full bg-rose-100 flex items-center justify-center text-rose-600">
                  <UIcon name="i-lucide-map" class="text-3xl" />
                </div>
                <h4 class="text-xl font-bold text-gray-900">Find us in G-11/2</h4>
                <p class="text-gray-500 max-w-xs">Adnan Market, Islamabad. Conveniently located for all your beauty needs.</p>
                <UButton
                  color="black"
                  size="lg"
                  class="rounded-full"
                  :to="business.google_maps_link"
                  target="_blank"
                >
                  Open in Google Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA Bottom -->
      <section class="py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-rose-600 rounded-[3rem] p-12 lg:p-20 text-center relative overflow-hidden shadow-2xl shadow-rose-200">
            <div class="absolute top-0 right-0 w-64 h-64 bg-white/10 rounded-full -mr-32 -mt-32 blur-3xl"></div>
            <div class="absolute bottom-0 left-0 w-64 h-64 bg-black/10 rounded-full -ml-32 -mb-32 blur-3xl"></div>
            
            <div class="relative z-10 space-y-8 max-w-2xl mx-auto">
              <h2 class="text-4xl lg:text-5xl font-bold text-white leading-tight">Ready for your transformation?</h2>
              <p class="text-rose-100 text-lg">Join hundreds of satisfied clients and book your session with our expert team today.</p>
              <div class="pt-4">
                <UButton
                  size="xl"
                  color="white"
                  class="rounded-full px-12 py-4 text-rose-600 font-bold text-lg hover:scale-105 transition-transform"
                  :to="`tel:${formatPhone(business.phone)}`"
                >
                  Call Now to Book
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-100 pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1 space-y-6">
            <span class="text-2xl font-bold text-gray-900 tracking-tight">
              LA FIORE<span class="text-rose-600">.</span>
            </span>
            <p class="text-gray-500 text-sm leading-relaxed">
              Premium hair and beauty services in Islamabad. Experience the touch of signature hair artist Raymond.
            </p>
          </div>
          <div>
            <h5 class="text-sm font-bold text-gray-900 uppercase tracking-widest mb-6">Quick Links</h5>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" @click.prevent="scrollTo(link.href)" class="text-sm text-gray-500 hover:text-rose-600 transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>
          <div>
            <h5 class="text-sm font-bold text-gray-900 uppercase tracking-widest mb-6">Contact</h5>
            <ul class="space-y-4">
              <li class="flex items-center text-sm text-gray-500">
                <UIcon name="i-lucide-map-pin" class="mr-3 text-rose-600" />
                G-11/2, Islamabad
              </li>
              <li class="flex items-center text-sm text-gray-500">
                <UIcon name="i-lucide-phone" class="mr-3 text-rose-600" />
                {{ business.phone }}
              </li>
            </ul>
          </div>
          <div>
            <h5 class="text-sm font-bold text-gray-900 uppercase tracking-widest mb-6">Social</h5>
            <div class="flex space-x-4">
              <UButton color="gray" variant="ghost" icon="i-lucide-instagram" class="rounded-full" />
              <UButton color="gray" variant="ghost" icon="i-lucide-facebook" class="rounded-full" />
            </div>
          </div>
        </div>
        <div class="pt-8 border-t border-gray-50 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-xs text-gray-400">© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex items-center text-xs text-gray-400">
            Design with excellence in Islamabad
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
html {
  scroll-behavior: smooth;
}
</style>
