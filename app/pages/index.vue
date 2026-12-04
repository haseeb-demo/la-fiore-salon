<script setup lang="ts">
/**
 * La Fiore Salon - Islamabad, Pakistan
 * Production-ready landing page generated for Nuxt 4.
 */

definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "La Fiore Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Adnan market, Street 59 Ibn-e-Sina Rd, G-11/2 G 11/2 G-11, Islamabad, Pakistan",
  complete_address: {
    borough: "G-11/2 G 11/2 G-11",
    street: "Adnan market, Street 59 Ibn-e-Sina Rd",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  phone: "+92 309 3099999",
  review_count: 230,
  review_rating: 4.3,
  reviews_per_rating: {
    "1": 29,
    "2": 7,
    "3": 6,
    "4": 21,
    "5": 167
  },
  latitude: 33.6720455,
  longitude: 72.9915146,
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLexcDcWcQJigpx478lv8mpjMU0Tpw4JJRmxTwvmGLBgvXTMQfwBIHFQ4ZvDPP09HkowbbqWES0Ihs9HcOVe0NIJnjztx7_THYHm42oUZAsgx3sKDIWzl-TK9DPoYQlpm1ytv7pNMqd3cHge=w1200-k-no",
  open_hours: {
    "Monday": ["10 AM–8:25 PM"],
    "Tuesday": ["10 AM–8:25 PM"],
    "Wednesday": ["10 AM–8:25 PM"],
    "Thursday": ["10 AM–8:25 PM"],
    "Friday": ["10 AM–8:25 PM"],
    "Saturday": ["10 AM–8:25 PM"],
    "Sunday": ["10 AM–8:25 PM"]
  },
  user_reviews: [
    {
      Name: "Mahvash Khalid",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI5qSzBSDaJMmY30xdfpG1O1BtJZbs2leuuGa2z6mJpaFtGaA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had an amazing experience with Raymond and his exceptional team! Raymond gave me a fantastic haircut and blow-dry, exactly as I wanted. The whole team was friendly, professional, and made me feel so welcome. I left feeling refreshed and absolutely loving my hair.\nHighly recommend Raymond and his wonderful team!",
      published_at: "2026-07-03T04:34:01.219674Z"
    },
    {
      Name: "schanze qureshi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLWKFB-zV4avAw6l6Jp1Dnf9OKBvcnzsW49fL2XGnrbmsSAwg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I got my cut and dye by Raymond about two weeks ago and am thrilled by the results! He makes sure to take his time with each client and will never rush through his work and will make sure you leave happy. Highly recommended!!",
      published_at: "2026-04-09T22:02:08.88891Z"
    },
    {
      Name: "kunza sarwar",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVuiAghI5EK6X7lHfwtmMTVoL22XigKpR-2bc2i0OjmbobV0W7glA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I got my hair cut from Raymond yesterday.\nWhat an amazing experience.\nSuch a skilled person. He gave attention to every detail, suggested what would look good on my face cut and did my cut exactly how i wanted it.\nThe staff is also v polite and humble. Would definately recommend❤️",
      published_at: "2026-01-07T08:33:55.9231Z"
    },
    {
      Name: "huma anjum",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKC-6K-7W_kGHeHjtTzJmmOl2mkRRsCgoVVnwi7ZJGJXbFhoQ=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "I have done my haircut by raymand (signature hair artist) high paid they have charged.\nit was first time I'm not satisfied with the services. He done my hair cut which is totally opposite I requested to him many a time. Moreover he said that he will cut 1 inches in length and cut 3 inches. I'm totally unsatisfied..",
      published_at: "2026-11-14T13:27:15.144404Z"
    },
    {
      Name: "Shams shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW8NjjsQVuhqIiE2I3qhZZ4UTT7JTCOmWZF-ZEf5cUHEslLOjwN4Q=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "Very bad experience\n\n\"I took my 5 month old baby, and they cut his hair without wetting it. Because of that, all the hair got stuck to the baby's body, and hair went into his eyes and mouth. And I got up without even getting a proper haircut.\"*",
      published_at: "2026-08-13T14:56:44.347214Z"
    }
  ],
  place_id: "ChIJ54VaKEu93zgR0v0ctj0Kpqo",
  link: "https://www.google.com/maps/place/La+Fiore+Salon/data=!4m7!3m6!1s0x38dfbd4b285a85e7:0xaaa60a3db61cfdd2!8m2!3d33.6720455!4d72.9915146!16s%2Fg%2F11qndpjgdf!19sChIJ54VaKEu93zgR0v0ctj0Kpqo?authuser=0&hl=en"
}

// Accent Color configuration (Rose/Pink for Beauty Salon)
const brandStyles = {
  '--brand': '#be185d',
  '--brand-dark': '#9d174d',
  '--brand-soft': '#fdf2f8',
  '--brand-ink': '#9d174d'
}

// SEO
const city = business.complete_address.city || "Islamabad"
const seoTitle = `${business.title} | Professional ${business.category} in ${city}`
const seoDescription = `Experience expert beauty and hair services at ${business.title} in ${city}. Highly rated salon featuring signature artists and personalized care for hair, styling, and more.`

useSeoMeta({
  title: seoTitle,
  ogTitle: seoTitle,
  description: seoDescription,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressCountry: business.complete_address.country,
      addressRegion: business.complete_address.state
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

// State & Logic
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const imagesWithErrors = ref(new Set<string>())

onMounted(() => {
  try {
    todayDay.value = new Intl.DateTimeFormat('en-US', { 
      weekday: 'long', 
      timeZone: business.timezone 
    }).format(new Date())
  } catch (e) {
    todayDay.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

const handleImageError = (url: string) => {
  imagesWithErrors.value.add(url)
}

// Derived Data
const formattedPhone = computed(() => business.phone.replace(/[^\d+]/g, ''))
const mapsUrl = computed(() => `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`)

const services = [
  { name: 'Signature Haircut', desc: 'Expert styling and cuts tailored to your face shape.', icon: 'i-lucide-scissors' },
  { name: 'Professional Coloring', desc: 'Vibrant hair dye and coloring services.', icon: 'i-lucide-palette' },
  { name: 'Wash & Blow-Dry', desc: 'Refreshing hair care followed by professional blow-drying.', icon: 'i-lucide-wind' },
  { name: 'Personalized Styling', desc: 'Consultations and styling for every occasion.', icon: 'i-lucide-sparkles' }
]

const weekdayOrder = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]

const formatDate = (iso: string) => {
  return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(new Date(iso))
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-gray-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-60 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-sm">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <NuxtLink to="/" class="text-2xl font-serif font-bold text-gray-900 tracking-tight" @click="closeMobileMenu">
          La Fiore <span class="text-(--brand-ink)">Salon</span>
        </NuxtLink>

        <!-- Desktop Navigation -->
        <div class="hidden md:flex items-center space-x-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand-ink) transition-colors">Contact</a>
          <a :href="`tel:${formattedPhone}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-full text-sm font-semibold transition-all shadow-sm hover:shadow-md flex items-center gap-2">
            <UIcon name="i-lucide-phone" class="size-4" />
            Call Now
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 rounded-md hover:bg-gray-100 transition-colors"
          @click="toggleMobileMenu"
          :aria-expanded="isMobileMenuOpen"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMobileMenuOpen" class="md:hidden absolute top-full inset-x-0 bg-white border-b border-gray-100 shadow-xl p-4 space-y-2">
          <a href="#about" class="block px-4 py-3 text-base font-medium rounded-lg hover:bg-(--brand-soft) hover:text-(--brand-ink)" @click="closeMobileMenu">About</a>
          <a href="#services" class="block px-4 py-3 text-base font-medium rounded-lg hover:bg-(--brand-soft) hover:text-(--brand-ink)" @click="closeMobileMenu">Services</a>
          <a href="#reviews" class="block px-4 py-3 text-base font-medium rounded-lg hover:bg-(--brand-soft) hover:text-(--brand-ink)" @click="closeMobileMenu">Reviews</a>
          <a href="#contact" class="block px-4 py-3 text-base font-medium rounded-lg hover:bg-(--brand-soft) hover:text-(--brand-ink)" @click="closeMobileMenu">Contact</a>
          <a :href="`tel:${formattedPhone}`" class="block px-4 py-4 text-center bg-(--brand) text-white font-bold rounded-lg mt-4">
            Call to Book
          </a>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative bg-stone-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 lg:py-24 grid lg:grid-cols-2 gap-12 items-center">
          <div class="space-y-8 max-w-2xl">
            <div class="inline-flex items-center gap-2 bg-white px-3 py-1 rounded-full border border-gray-100 shadow-xs">
              <div class="flex text-amber-400">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4 fill-current" />
              </div>
              <span class="text-xs font-bold uppercase tracking-wider text-gray-500">{{ business.review_rating }} / 5 ({{ business.review_count }} Reviews)</span>
            </div>
            
            <h1 class="text-5xl sm:text-6xl font-serif font-bold text-gray-900 leading-tight">
              Elevate Your Beauty at <span class="text-(--brand-ink)">{{ business.title }}</span>
            </h1>
            
            <p class="text-xl text-gray-600 leading-relaxed text-pretty">
              Professional hair artistry and beauty services in Islamabad. Led by signature artist Raymond, we specialize in personalized cuts, vibrant colors, and expert styling to make you feel refreshed and confident.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4 pt-4">
              <a :href="`tel:${formattedPhone}`" class="inline-flex justify-center items-center px-8 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white text-lg font-bold rounded-full transition-all shadow-lg hover:shadow-xl active:scale-95">
                Book an Appointment
              </a>
              <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex justify-center items-center px-8 py-4 bg-white border-2 border-gray-200 hover:border-(--brand) hover:text-(--brand-ink) text-lg font-bold rounded-full transition-all active:scale-95">
                Visit Us
              </a>
            </div>
          </div>

          <div class="relative group" v-if="!imagesWithErrors.has(business.thumbnail)">
            <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl -rotate-2 group-hover:rotate-0 transition-transform duration-500"></div>
            <div class="relative aspect-3/4 overflow-hidden rounded-2xl shadow-2xl border-4 border-white">
              <img 
                :src="business.thumbnail" 
                :alt="`${business.title} - ${business.category}`"
                class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                referrerpolicy="no-referrer"
                width="800"
                height="1067"
                loading="eager"
                fetchpriority="high"
                decoding="async"
                @error="handleImageError(business.thumbnail)"
              >
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-white border-y border-gray-100 py-8 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-wrap justify-center md:justify-between items-center gap-8 text-sm font-medium text-gray-500 uppercase tracking-widest">
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-star" class="size-5 text-amber-400 fill-current" />
              <span>4.3 Rating</span>
            </div>
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
              <span>G-11/2 Islamabad</span>
            </div>
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink)" />
              <span v-if="todayDay">Today: {{ business.open_hours[todayDay]?.[0] }}</span>
              <span v-else>Open Daily</span>
            </div>
            <div class="flex items-center gap-2">
              <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink)" />
              <span>Verified Salon</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold">A Tradition of <span class="text-(--brand-ink)">Excellence</span></h2>
              <div class="w-20 h-1 bg-(--brand) rounded-full"></div>
              <p class="text-lg text-gray-600 leading-relaxed">
                Located in the heart of Islamabad at Adnan Market, La Fiore Salon is more than just a beauty salon—it is a destination for those who value detail and artistry. Our team is dedicated to providing a welcoming, professional environment where every client leaves feeling refreshed.
              </p>
              <p class="text-lg text-gray-600 leading-relaxed italic border-l-4 border-(--brand-soft) pl-6">
                "Raymond is a highly skilled person. He gave attention to every detail, suggested what would look good on my face cut and did my cut exactly how I wanted it."
                <span class="block mt-2 font-bold text-gray-900 not-italic text-sm">— Kunza Sarwar, Google Reviewer</span>
              </p>
              <div class="grid grid-cols-2 gap-4 pt-4">
                <div class="p-4 bg-stone-50 rounded-xl">
                  <div class="text-3xl font-bold text-(--brand-ink)">230+</div>
                  <div class="text-sm text-gray-500 font-medium">Happy Clients</div>
                </div>
                <div class="p-4 bg-stone-50 rounded-xl">
                  <div class="text-3xl font-bold text-(--brand-ink)">4.3</div>
                  <div class="text-sm text-gray-500 font-medium">Average Rating</div>
                </div>
              </div>
            </div>
            <div class="bg-(--brand-soft) p-8 rounded-3xl">
              <h3 class="text-xl font-bold mb-6 text-(--brand-ink)">Review Highlights</h3>
              <ul class="space-y-4">
                <li class="flex items-start gap-3 bg-white p-4 rounded-xl shadow-xs">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <p class="text-gray-700 font-medium">Exceptional haircut and blow-dry results</p>
                </li>
                <li class="flex items-start gap-3 bg-white p-4 rounded-xl shadow-xs">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <p class="text-gray-700 font-medium">Professional and polite staff members</p>
                </li>
                <li class="flex items-start gap-3 bg-white p-4 rounded-xl shadow-xs">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <p class="text-gray-700 font-medium">Specialized care for hair dye and styling</p>
                </li>
                <li class="flex items-start gap-3 bg-white p-4 rounded-xl shadow-xs">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <p class="text-gray-700 font-medium">Expert consultations for personalized looks</p>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-stone-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold mb-4">Our Professional <span class="text-(--brand-ink)">Services</span></h2>
            <p class="text-gray-600 text-lg">We offer a full range of beauty treatments focused on hair health and modern styling techniques.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.name" class="bg-white p-8 rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 group border border-gray-100">
              <div class="size-14 bg-(--brand-soft) text-(--brand-ink) rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold mb-3">{{ service.name }}</h3>
              <p class="text-gray-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <a :href="`tel:${formattedPhone}`" class="inline-flex items-center gap-2 text-(--brand-ink) font-bold text-lg hover:gap-4 transition-all">
              Inquire about specific services
              <UIcon name="i-lucide-arrow-right" class="size-5" />
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16">
            <!-- Sidebar Stats -->
            <div class="lg:w-1/3 space-y-8">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold">Client <span class="text-(--brand-ink)">Feedback</span></h2>
              
              <div class="bg-white border border-gray-100 rounded-2xl p-8 shadow-sm">
                <div class="flex items-center gap-4 mb-6">
                  <div class="text-5xl font-bold">{{ business.review_rating }}</div>
                  <div>
                    <div class="flex text-amber-400 mb-1">
                      <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-5" :class="i <= Math.floor(business.review_rating) ? 'fill-current' : 'opacity-30'" />
                    </div>
                    <div class="text-sm font-medium text-gray-500">Based on {{ business.review_count }} reviews</div>
                  </div>
                </div>

                <div class="space-y-3">
                  <div v-for="star in ['5','4','3','2','1']" :key="star" class="flex items-center gap-3">
                    <span class="text-sm font-bold w-3">{{ star }}</span>
                    <div class="flex-1 h-2 bg-gray-100 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${(business.reviews_per_rating[star as keyof typeof business.reviews_per_rating] / business.review_count) * 100}%` }"></div>
                    </div>
                    <span class="text-xs font-medium text-gray-400 w-8">{{ business.reviews_per_rating[star as keyof typeof business.reviews_per_rating] }}</span>
                  </div>
                </div>
                
                <a :href="business.link" target="_blank" rel="noopener noreferrer" class="mt-8 block text-center py-3 bg-gray-50 hover:bg-gray-100 text-sm font-bold rounded-lg transition-colors">
                  View all Google Reviews
                </a>
              </div>
            </div>

            <!-- Review Cards -->
            <div class="lg:w-2/3 grid sm:grid-cols-2 gap-6">
              <div v-for="review in business.user_reviews" :key="review.published_at" class="bg-white border border-gray-100 p-6 rounded-2xl shadow-sm flex flex-col justify-between hover:border-(--brand-soft) transition-colors">
                <div>
                  <div class="flex items-center justify-between mb-4">
                    <div class="flex items-center gap-3">
                      <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="sm" class="border border-gray-100" />
                      <div>
                        <div class="text-sm font-bold truncate max-w-32">{{ review.Name }}</div>
                        <div class="text-xs text-gray-400">{{ formatDate(review.published_at) }}</div>
                      </div>
                    </div>
                    <div class="flex text-amber-400">
                      <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-3" :class="i <= review.Rating ? 'fill-current' : 'opacity-20'" />
                    </div>
                  </div>
                  <p class="text-sm text-gray-600 line-clamp-5 whitespace-pre-line leading-relaxed italic">
                    "{{ review.Description }}"
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours -->
      <section id="contact" class="py-20 bg-stone-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-10">
              <div class="space-y-4">
                <h2 class="text-4xl font-serif font-bold">Find Us in <span class="text-(--brand)">Islamabad</span></h2>
                <p class="text-stone-400 text-lg">We are conveniently located in G-11/2 at Adnan Market. Visit us for a luxury salon experience.</p>
              </div>

              <div class="grid gap-6">
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="flex items-start gap-4 p-6 bg-white/5 rounded-2xl hover:bg-white/10 transition-colors group">
                  <div class="size-12 bg-(--brand) text-white rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-stone-500 uppercase tracking-widest mb-1">Address</div>
                    <div class="text-lg leading-snug group-hover:text-(--brand)">{{ business.address }}</div>
                  </div>
                </a>

                <a :href="`tel:${formattedPhone}`" class="flex items-start gap-4 p-6 bg-white/5 rounded-2xl hover:bg-white/10 transition-colors group">
                  <div class="size-12 bg-(--brand) text-white rounded-xl flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-stone-500 uppercase tracking-widest mb-1">Phone</div>
                    <div class="text-lg leading-snug group-hover:text-(--brand)">{{ business.phone }}</div>
                  </div>
                </a>
              </div>

              <div class="bg-white/5 rounded-3xl p-8 overflow-hidden">
                <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  Opening Hours
                </h3>
                <div class="space-y-3">
                  <div 
                    v-for="day in weekdayOrder" 
                    :key="day" 
                    class="flex justify-between items-center py-2 border-b border-white/5 last:border-0"
                    :class="{ 'text-(--brand) font-bold': todayDay === day }"
                  >
                    <span class="text-sm uppercase tracking-wide">{{ day }}</span>
                    <span class="text-sm font-mono">{{ business.open_hours[day as keyof typeof business.open_hours]?.[0] }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="relative h-[600px] bg-stone-800 rounded-3xl overflow-hidden shadow-2xl">
              <iframe
                :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
                class="absolute inset-0 w-full h-full grayscale-[0.2] contrast-[1.1]"
                style="border:0"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :title="`Map showing ${business.title}`"
              ></iframe>
              <div class="absolute bottom-6 left-6 right-6">
                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-2 w-full py-4 bg-white text-stone-900 font-bold rounded-xl shadow-lg hover:bg-stone-100 transition-colors">
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  Get Directions
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final CTA -->
      <section class="py-20 text-center bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
          <h2 class="text-4xl font-serif font-bold text-gray-900">Ready for a <span class="text-(--brand-ink)">New Look</span>?</h2>
          <p class="text-xl text-gray-600">Join over 200 satisfied clients who trust La Fiore Salon for their hair and beauty needs.</p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <a :href="`tel:${formattedPhone}`" class="px-10 py-5 bg-(--brand) text-white font-bold text-xl rounded-full shadow-xl hover:bg-(--brand-dark) transition-all hover:scale-105 active:scale-95">
              Call to Book Now
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-50 pt-16 pb-8 border-t border-gray-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-1 space-y-6">
            <NuxtLink to="/" class="text-xl font-serif font-bold text-gray-900">
              La Fiore <span class="text-(--brand-ink)">Salon</span>
            </NuxtLink>
            <p class="text-gray-500 text-sm leading-relaxed">
              Professional beauty and hair artistry based in Islamabad, G-11. We specialize in signature cuts and coloring.
            </p>
          </div>
          
          <div>
            <h4 class="text-xs font-bold uppercase tracking-widest text-gray-400 mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm font-medium">
              <li><a href="#about" class="text-gray-600 hover:text-(--brand-ink)">About Us</a></li>
              <li><a href="#services" class="text-gray-600 hover:text-(--brand-ink)">Services</a></li>
              <li><a href="#reviews" class="text-gray-600 hover:text-(--brand-ink)">Reviews</a></li>
              <li><a href="#contact" class="text-gray-600 hover:text-(--brand-ink)">Location</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-widest text-gray-400 mb-6">Contact</h4>
            <ul class="space-y-4 text-sm text-gray-600">
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
                <a :href="`tel:${formattedPhone}`" class="hover:text-(--brand-ink)">{{ business.phone }}</a>
              </li>
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink) shrink-0 mt-0.5" />
                <span>{{ business.complete_address.street }}, {{ business.complete_address.borough }}, {{ business.complete_address.city }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-widest text-gray-400 mb-6">Business Hours</h4>
            <p class="text-sm text-gray-600 mb-2">Open Daily</p>
            <p class="text-sm font-bold text-gray-900">10:00 AM – 08:25 PM</p>
          </div>
        </div>

        <div class="pt-8 border-t border-gray-200 flex flex-col md:flex-row justify-between items-center gap-4 text-xs font-medium text-gray-400">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-gray-600">View on Google Maps</a>
            <span class="text-gray-300">|</span>
            <span class="uppercase">Islamabad, PK</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style>
@font-face {
  font-family: 'DM Serif Display';
  font-style: normal;
  font-weight: 400;
  font-display: swap;
  src: url(https://fonts.gstatic.com/s/dmserifdisplay/v15/-nFvOG829OoFr2woh9_SPlh_f58S899p.woff2) format('woff2');
}

.font-serif {
  font-family: 'DM Serif Display', Georgia, serif;
}

:root {
  --brand: v-bind('brandStyles["--brand"]');
  --brand-dark: v-bind('brandStyles["--brand-dark"]');
  --brand-soft: v-bind('brandStyles["--brand-soft"]');
  --brand-ink: v-bind('brandStyles["--brand-ink"]');
}

/* Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
</style>
</template>
