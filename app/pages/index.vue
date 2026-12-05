`<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

interface AddressInfo {
  street?: string
  city?: string
  state?: string
  postal_code?: string
  country?: string
  borough?: string
}

interface ReviewItem {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  rating_float?: number
  Description?: string
  text_original?: string
  text_translated?: string
  When?: string
  published_at?: string
  author_url?: string
}

interface BusinessInfo {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  status?: string
  price_range?: string
  address?: string
  complete_address?: AddressInfo
  latitude?: number
  longitude?: number
  longtitude?: number
  place_id?: string
  link?: string
  phone?: string
  web_site?: string
  emails?: string[]
  open_hours?: Record<string, string[]>
  timezone?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  user_reviews?: ReviewItem[]
  user_reviews_extended?: ReviewItem[]
  thumbnail?: string
  images?: string[]
}

const EMBEDDED_DATA: BusinessInfo = {
  title: "La Fiore Salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Adnan market, Street 59 Ibn-e-Sina Rd, G-11/2 G 11/2 G-11, Islamabad, Pakistan",
  phone: "+92 309 3099999",
  review_count: 230,
  review_rating: 4.3,
  reviews_per_rating: { "1": 29, "2": 7, "3": 6, "4": 21, "5": 167 },
  latitude: 33.6720455,
  longitude: 72.9915146,
  longtitude: 72.9915146,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLexcDcWcQJigpx478lv8mpjMU0Tpw4JJRmxTwvmGLBgvXTMQfwBIHFQ4ZvDPP09HkowbbqWES0Ihs9HcOVe0NIJnjztx7_THYHm42oUZAsgx3sKDIWzl-TK9DPoYQlpm1ytv7pNMqd3cHge=w408-h544-k-no",
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "G-11/2 G 11/2 G-11",
    street: "Adnan market, Street 59 Ibn-e-Sina Rd",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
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
      When: "5 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25keFVraFJTVTV4U0hGSVJXTlliWG8wT1VkTlluYxAB",
      published_at: "2026-07-03T04:34:01.219674Z"
    },
    {
      Name: "schanze qureshi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLWKFB-zV4avAw6l6Jp1Dnf9OKBvcnzsW49fL2XGnrbmsSAwg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I got my cut and dye by Raymond about two weeks ago and am thrilled by the results! He makes sure to take his time with each client and will never rush through his work and will make sure you leave happy. Highly recommended!!",
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xwblIyaEdibVpoTjJNd2JITkJUa1pvYVVaSFRGRRAB",
      published_at: "2026-04-09T22:02:08.88891Z"
    },
    {
      Name: "kunza sarwar",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVuiAghI5EK6X7lHfwtmMTVoL22XigKpR-2bc2i0OjmbobV0W7glA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I got my hair cut from Raymond yesterday.\nWhat an amazing experience.\nSuch a skilled person. He gave attention to every detail, suggested what would look good on my face cut and did my cut exactly how i wanted it.\nThe staff is also v polite and humble. Would definately recommend❤️",
      When: "10 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25adlZsSm1WR0YyZVhKRFpsZFBaVnBzTlhKelpWRRAB",
      published_at: "2026-01-07T08:33:55.9231Z"
    },
    {
      Name: "huma anjum",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKC-6K-7W_kGHeHjtTzJmmOl2mkRRsCgoVVnwi7ZJGJXbFhoQ=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "I have done my haircut by raymand (signature hair artist) high paid they have charged.\nit was first time I'm not satisfied with the services. He done my hair cut which is totally opposite I requested to him many a time. Moreover he said that he will cut 1 inches in length and cut 3 inches. I'm totally unsatisfied..",
      When: "2 weeks ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tWTGIxbGtXUzB4ZUV4V1YxVktaWGQwZWtaaVUzYxAB",
      published_at: "2026-11-14T13:27:15.144404Z"
    },
    {
      Name: "Shams shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW8NjjsQVuhqIiE2I3qhZZ4UTT7JTCOmWZF-ZEf5cUHEslLOjwN4Q=s120-c-rp-mo-br100",
      Rating: 1,
      Description: "Very bad experience\n\n\"I took my 5 month old baby, and they cut his hair without wetting it. Because of that, all the hair got stuck to the baby's body, and hair went into his eyes and mouth. And I got up without even getting a proper haircut.\"*",
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21RNVJGUjRYMjVNWW01cmFWSTJhVXhMVm5CbVJHYxAB",
      published_at: "2026-08-13T14:56:44.347214Z"
    }
  ],
  link: "https://www.google.com/maps/place/La+Fiore+Salon/data=!4m7!3m6!1s0x38dfbd4b285a85e7:0xaaa60a3db61cfdd2!8m2!3d33.6720455!4d72.9915146!16s%2Fg%2F11qndpjgdf!19sChIJ54VaKEu93zgR0v0ctj0Kpqo?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1"
}

// Fetch live API info with fallback
const { data: liveData } = await useFetch<BusinessInfo>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessInfo>(() => {
  return liveData.value || EMBEDDED_DATA
})

// Defensive helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived business facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'La Fiore Salon')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Beauty salon')
const businessAddress = computed(() => cleanString(b.value?.address) || 'Adnan market, Street 59 Ibn-e-Sina Rd, G-11/2, Islamabad, Pakistan')
const businessCity = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 309 3099999')
const phoneTelUri = computed(() => businessPhone.value.replace(/[^+\d]/g, ''))
const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 4.3)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 230)
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}`)
const heroThumbnail = computed(() => cleanString(b.value?.thumbnail))

const latitudeVal = computed(() => safeNumber(b.value?.latitude) ?? 33.6720455)
const longitudeVal = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude) ?? 72.9915146)

const mapEmbedUrl = computed(() => {
  if (latitudeVal.value !== null && longitudeVal.value !== null) {
    return `https://maps.google.com/maps?q=${latitudeVal.value},${longitudeVal.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(businessAddress.value)}&z=16&output=embed`
})

// Star breakdown calculations
const ratingDistribution = computed(() => {
  const perRating = b.value?.reviews_per_rating || {}
  const total = reviewCountVal.value || 1
  return [5, 4, 3, 2, 1].map(star => {
    const count = safeNumber(perRating[star.toString()]) || 0
    const pct = Math.round((count / total) * 100)
    return { star, count, pct }
  })
})

// Deduplicated reviews
const allReviews = computed(() => {
  const raw = [...safeArray<ReviewItem>(b.value?.user_reviews), ...safeArray<ReviewItem>(b.value?.user_reviews_extended)]
  const seen = new Set<string>()
  const result: ReviewItem[] = []

  for (const item of raw) {
    if (!item) continue
    const text = cleanString(item.text_original || item.text_translated || item.Description)
    if (!text) continue

    const id = item.review_id || `${item.Name}-${item.published_at || item.When}`
    if (!seen.has(id)) {
      seen.add(id)
      result.push(item)
    }
  }
  return result.slice(0, 6)
})

// Expanded state for long reviews
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Days of week order & today's highlighting
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const fallbackDays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = fallbackDays[new Date().getDay()]
  }
})

const formattedHoursList = computed(() => {
  const rawHours = b.value?.open_hours || {}
  return daysOfWeek.map(day => {
    const times = safeArray<string>(rawHours[day])
    const timeStr = times.map(t => cleanString(t)).filter(Boolean).join(', ')
    return {
      day,
      hours: timeStr || '10:00 AM – 8:25 PM',
      isToday: todayDayName.value === day
    }
  })
})

// Image error handling
const heroImageFailed = ref(false)
function onHeroImageError() {
  heroImageFailed.value = true
}

// Mobile menu state
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// FAQ data
const faqList = [
  {
    q: 'What are the opening hours at La Fiore Salon?',
    a: 'La Fiore Salon is open 7 days a week, Monday through Sunday, from 10:00 AM to 8:25 PM.'
  },
  {
    q: 'Where is La Fiore Salon located?',
    a: 'We are located at Adnan market, Street 59 Ibn-e-Sina Rd, G-11/2, Islamabad, Pakistan.'
  },
  {
    q: 'How can I book an appointment or enquire about services?',
    a: 'You can call us directly at +92 309 3099999 or send an enquiry message using the contact form on this page.'
  },
  {
    q: 'What salon services are available?',
    a: 'We offer professional hair cutting, hair coloring and dye, blow-dry, styling, and hair care treatments tailored to your style.'
  },
  {
    q: 'What do clients say about La Fiore Salon?',
    a: 'La Fiore Salon has an average rating of 4.3 stars based on over 230 customer reviews praising our skilled hair styling and attentive service.'
  }
]

// Contact form state & validation
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMsg = ref('')

function validateForm(): boolean {
  let valid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = cleanString(form.value.name)
  if (!trimmedName) {
    formErrors.value.name = 'Please enter your name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must be under 100 characters.'
    valid = false
  }

  const trimmedEmail = cleanString(form.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please enter your email address.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    valid = false
  }

  const trimmedMsg = form.value.message.trim()
  if (!trimmedMsg) {
    formErrors.value.message = 'Please enter your message.'
    valid = false
  } else if (trimmedMsg.length > 2000) {
    formErrors.value.message = 'Message must be under 2000 characters.'
    valid = false
  }

  return valid
}

function handleFormSubmit() {
  // Silent check for honeypot
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedbackMsg.value = 'Thank you for your message.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMsg.value = 'Please correct the highlighted errors above.'
    return
  }

  formStatus.value = 'sending'

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const phone = cleanString(form.value.phone)
  const msg = form.value.message.trim()

  let mailBody = `Name: ${name}\nEmail: ${email}\n`
  if (phone) mailBody += `Phone: ${phone}\n`
  mailBody += `\nMessage:\n${msg}`

  const subject = `Enquiry from ${name} via Website`
  const recipientEmail = cleanString(b.value?.emails?.[0]) || ''
  const mailtoUrl = `mailto:${recipientEmail}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(mailBody)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMsg.value = `Your email app should have opened with your message ready to send. If it did not open, please call us directly at ${businessPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMsg.value = `Unable to launch your email client automatically. Please call us directly at ${businessPhone.value}.`
  }
}

// SEO & Metadata setup
const pageTitle = `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`
const pageDescription = `La Fiore Salon in ${businessCity.value} offers expert haircut, blow-dry, hair coloring, and salon styling services. Rated ${ratingVal.value} stars by over ${reviewCountVal.value} clients.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

// Mandatory Open Graph Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: pageTitle
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'BeautySalon',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || businessAddress.value,
      addressLocality: businessCity.value,
      addressCountry: 'PK'
    },
    telephone: businessPhone.value,
    url: mapsUrl.value,
    image: heroThumbnail.value || undefined,
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latitudeVal.value,
      longitude: longitudeVal.value
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 antialiased selection:bg-pink-100 selection:text-pink-900 font-sans"
    style="--brand: #db2777; --brand-dark: #be185d; --brand-soft: #fdf2f8; --brand-ink: #9d174d;"
  >
    <!-- Skip to content link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-pink-600 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Brand Name -->
        <a href="#hero" class="flex items-center gap-2 group focus:outline-hidden focus:ring-2 focus:ring-pink-500 rounded-lg p-1">
          <div class="size-10 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center font-serif text-xl font-bold group-hover:bg-pink-200 transition-colors">
            F
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-xl font-bold tracking-tight text-slate-900 group-hover:text-pink-700 transition-colors">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 uppercase tracking-widest font-medium">
              {{ businessCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-pink-700 transition-colors py-2 focus:outline-hidden focus:text-pink-700">About</a>
          <a href="#services" class="hover:text-pink-700 transition-colors py-2 focus:outline-hidden focus:text-pink-700">Services</a>
          <a href="#reviews" class="hover:text-pink-700 transition-colors py-2 focus:outline-hidden focus:text-pink-700">Reviews</a>
          <a href="#hours" class="hover:text-pink-700 transition-colors py-2 focus:outline-hidden focus:text-pink-700">Hours</a>
          <a href="#location" class="hover:text-pink-700 transition-colors py-2 focus:outline-hidden focus:text-pink-700">Location</a>
          <a href="#faq" class="hover:text-pink-700 transition-colors py-2 focus:outline-hidden focus:text-pink-700">FAQ</a>
          <a href="#contact" class="hover:text-pink-700 transition-colors py-2 focus:outline-hidden focus:text-pink-700">Contact</a>
        </nav>

        <!-- Desktop Header CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a
            :href="`tel:${phoneTelUri}`"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-full bg-pink-600 hover:bg-pink-700 text-white font-medium text-sm transition-all shadow-sm hover:shadow-md focus:outline-hidden focus:ring-2 focus:ring-pink-500 focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-pink-500"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-navigation"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-pink-50 hover:text-pink-700"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-pink-50 hover:text-pink-700"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-pink-50 hover:text-pink-700"
          @click="closeMobileMenu"
        >
          Reviews
        </a>
        <a
          href="#hours"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-pink-50 hover:text-pink-700"
          @click="closeMobileMenu"
        >
          Hours
        </a>
        <a
          href="#location"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-pink-50 hover:text-pink-700"
          @click="closeMobileMenu"
        >
          Location
        </a>
        <a
          href="#faq"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-pink-50 hover:text-pink-700"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-pink-50 hover:text-pink-700"
          @click="closeMobileMenu"
        >
          Contact
        </a>
        <div class="pt-2">
          <a
            :href="`tel:${phoneTelUri}`"
            class="flex items-center justify-center gap-2 w-full px-4 py-3 rounded-xl bg-pink-600 text-white font-medium text-center shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section id="hero" class="scroll-mt-24 relative overflow-hidden bg-linear-to-b from-pink-50/60 via-slate-50 to-slate-50 py-16 lg:py-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Text Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-pink-100/80 border border-pink-200 text-pink-900 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-4 text-pink-600" />
                <span>Premier Hair &amp; Beauty Experience in {{ businessCity }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 tracking-tight leading-tight text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed max-w-2xl text-pretty">
                Welcome to {{ businessTitle }}, your dedicated beauty salon in {{ businessCity }}. Experiencing tailored haircuts, signature styling, blow-drys, and hair coloring from experienced stylists.
              </p>

              <!-- Rating Badge & Address -->
              <div class="flex flex-wrap items-center gap-4 text-sm pt-1">
                <div class="flex items-center gap-1.5 bg-white px-3.5 py-2 rounded-xl border border-slate-200 shadow-xs">
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="font-bold text-slate-900 ml-1">{{ ratingVal }}</span>
                  <span class="text-slate-500">({{ reviewCountVal }} reviews)</span>
                </div>

                <div class="flex items-center gap-2 text-slate-600 bg-white px-3.5 py-2 rounded-xl border border-slate-200 shadow-xs">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-pink-600 shrink-0" />
                  <span class="truncate max-w-xs">{{ businessAddress }}</span>
                </div>
              </div>

              <!-- Hero CTAs -->
              <div class="pt-4 flex flex-wrap items-center gap-4">
                <a
                  :href="`tel:${phoneTelUri}`"
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl bg-pink-600 hover:bg-pink-700 text-white font-semibold text-base shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-pink-500 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call to Book Appointment</span>
                </a>

                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white hover:bg-slate-100 text-slate-800 font-semibold text-base border border-slate-300 shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <span>Send Enquiry</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4 text-slate-500" />
                </a>
              </div>
            </div>

            <!-- Right Hero Image Showcase -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden shadow-2xl border-4 border-white bg-pink-100 aspect-4/5 flex items-center justify-center">
                <img
                  v-if="heroThumbnail && !heroImageFailed"
                  :src="heroThumbnail"
                  :alt="`${businessTitle} showcase image`"
                  width="408"
                  height="544"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  class="w-full h-full object-cover"
                  @error="onHeroImageError"
                />
                
                <!-- Fallback elegant graphic if image fails or missing -->
                <div v-else class="w-full h-full p-8 flex flex-col items-center justify-center text-center bg-linear-to-br from-pink-100 to-pink-50 text-pink-900">
                  <div class="size-20 rounded-full bg-white text-pink-600 flex items-center justify-center shadow-md mb-4">
                    <UIcon name="i-lucide-scissors" class="size-10" />
                  </div>
                  <span class="font-serif text-2xl font-bold">{{ businessTitle }}</span>
                  <span class="text-sm text-pink-700 mt-2">{{ businessCategory }}</span>
                </div>

                <!-- Floating info badge -->
                <div class="absolute bottom-4 left-4 right-4 bg-white/95 backdrop-blur-md p-4 rounded-xl shadow-lg border border-slate-100 flex items-center gap-3">
                  <div class="size-10 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-500 font-medium uppercase tracking-wider">Open Daily</div>
                    <div class="text-sm font-bold text-slate-900">10:00 AM – 8:25 PM</div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-y border-slate-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-bold text-pink-600 font-serif">{{ ratingVal }} / 5</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Customer Rating</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-bold text-slate-900 font-serif">{{ reviewCountVal }}+</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Verified Reviews</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-bold text-slate-900 font-serif">7 Days</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Weekly Availability</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-bold text-slate-900 font-serif">G-11/2</div>
              <div class="text-xs font-medium text-slate-500 uppercase tracking-wider mt-1">Islamabad Location</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-pink-700 font-semibold text-sm uppercase tracking-wider">
                <UIcon name="i-lucide-scissors" class="size-4" />
                <span>About Our Salon</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight leading-tight">
                Dedicated to Crafting Your Perfect Hair &amp; Style
              </h2>

              <p class="text-slate-600 leading-relaxed text-base">
                Located in Adnan Market, G-11/2 Islamabad, <strong class="text-slate-800">{{ businessTitle }}</strong> provides personal beauty and hair styling care. Our salon team takes time with every client to deliver haircuts, blow-drys, and hair coloring treatments tailored to individual face shapes and hair textures.
              </p>

              <p class="text-slate-600 leading-relaxed text-base">
                Whether you are seeking a fresh haircut, a customized color transformation, or professional styling for a special occasion, our goal is to ensure you leave feeling confident, refreshed, and delighted with your look.
              </p>

              <!-- Feature bullets -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Experienced Hair Styling</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Tailored Consultations</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Hair Coloring &amp; Dye</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-pink-100 text-pink-700 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Welcoming Salon Environment</span>
                </div>
              </div>
            </div>

            <!-- Right Editorial Card -->
            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-md space-y-6">
                <div class="border-b border-slate-100 pb-4">
                  <h3 class="text-xl font-serif font-bold text-slate-900">Salon Quick Facts</h3>
                  <p class="text-xs text-slate-500">Essential details for your visit</p>
                </div>

                <div class="space-y-4 text-sm">
                  <div class="flex justify-between py-2 border-b border-slate-50">
                    <span class="text-slate-500 font-medium">Category</span>
                    <span class="font-semibold text-slate-800">{{ businessCategory }}</span>
                  </div>

                  <div class="flex justify-between py-2 border-b border-slate-50">
                    <span class="text-slate-500 font-medium">City &amp; Sector</span>
                    <span class="font-semibold text-slate-800">Islamabad, G-11/2</span>
                  </div>

                  <div class="flex justify-between py-2 border-b border-slate-50">
                    <span class="text-slate-500 font-medium">Weekly Schedule</span>
                    <span class="font-semibold text-slate-800">Mon – Sun (10:00 AM – 8:25 PM)</span>
                  </div>

                  <div class="flex justify-between py-2 border-b border-slate-50">
                    <span class="text-slate-500 font-medium">Direct Phone</span>
                    <a :href="`tel:${phoneTelUri}`" class="font-semibold text-pink-700 hover:underline">{{ businessPhone }}</a>
                  </div>

                  <div class="flex justify-between py-2">
                    <span class="text-slate-500 font-medium">Google Rating</span>
                    <span class="font-semibold text-slate-800">{{ ratingVal }} ★ ({{ reviewCountVal }} reviews)</span>
                  </div>
                </div>

                <div class="pt-2">
                  <a
                    href="#contact"
                    class="block w-full text-center py-3 rounded-xl bg-pink-50 hover:bg-pink-100 text-pink-700 font-semibold text-sm transition-colors border border-pink-200"
                  >
                    Contact Salon Team
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-pink-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-sparkles" class="size-4" />
              <span>Salon Services</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Hair Styling &amp; Salon Offerings
            </h2>
            <p class="text-slate-600 text-base">
              Explore our core hair styling services designed to enhance your look and maintain healthy hair.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-pink-100 text-pink-700 flex items-center justify-center">
                  <UIcon name="i-lucide-scissors" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Precision Haircuts</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Personalized haircuts tailored to your facial structure, style preferences, and hair length requirements.
                </p>
              </div>
              <div class="pt-6">
                <a :href="`tel:${phoneTelUri}`" class="inline-flex items-center gap-2 text-sm font-semibold text-pink-700 hover:text-pink-800">
                  <span>Enquire by Phone</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-pink-100 text-pink-700 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Blow-Dry &amp; Styling</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Professional blow-drying and finishing touches for smooth texture, volume, and effortless elegance.
                </p>
              </div>
              <div class="pt-6">
                <a :href="`tel:${phoneTelUri}`" class="inline-flex items-center gap-2 text-sm font-semibold text-pink-700 hover:text-pink-800">
                  <span>Enquire by Phone</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-pink-100 text-pink-700 flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-serif font-bold text-slate-900">Hair Coloring &amp; Dye</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Expert color applications and dye services crafted to complement your complexion and individual style.
                </p>
              </div>
              <div class="pt-6">
                <a :href="`tel:${phoneTelUri}`" class="inline-flex items-center gap-2 text-sm font-semibold text-pink-700 hover:text-pink-800">
                  <span>Enquire by Phone</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-3xl font-serif font-bold text-slate-900">Why Visit La Fiore Salon</h2>
            <p class="text-slate-600">Key reasons clients in Islamabad choose our salon experience.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-6 rounded-xl border border-slate-200 space-y-3">
              <div class="size-10 rounded-lg bg-pink-100 text-pink-700 flex items-center justify-center">
                <UIcon name="i-lucide-check" class="size-5" />
              </div>
              <h3 class="font-serif font-bold text-slate-900 text-lg">Attentive Hair Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Reviewers note our dedicated focus, ensuring appointments are never rushed and consultations match client expectations.
              </p>
            </div>

            <div class="bg-white p-6 rounded-xl border border-slate-200 space-y-3">
              <div class="size-10 rounded-lg bg-pink-100 text-pink-700 flex items-center justify-center">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <h3 class="font-serif font-bold text-slate-900 text-lg">4.3-Star Rating</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Backed by 230 verified client reviews highlighting hair transformations and courteous service.
              </p>
            </div>

            <div class="bg-white p-6 rounded-xl border border-slate-200 space-y-3">
              <div class="size-10 rounded-lg bg-pink-100 text-pink-700 flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h3 class="font-serif font-bold text-slate-900 text-lg">Convenient G-11/2 Location</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Located conveniently in Adnan Market on Ibn-e-Sina Road, accessible daily across Islamabad.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-16 bg-pink-700 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6 relative z-10">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight">
            Ready for Your Next Hair Styling Experience?
          </h2>
          <p class="text-pink-100 text-base max-w-xl mx-auto">
            Contact La Fiore Salon today to speak with our team or schedule your next appointment.
          </p>
          <div class="pt-2 flex flex-wrap justify-center gap-4">
            <a
              :href="`tel:${phoneTelUri}`"
              class="inline-flex items-center gap-2 px-8 py-3.5 rounded-xl bg-white text-pink-800 font-bold hover:bg-pink-50 transition-colors shadow-md"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-pink-700" />
              <span>Call {{ businessPhone }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-8 py-3.5 rounded-xl bg-pink-800 text-white font-semibold hover:bg-pink-900 transition-colors border border-pink-600"
            >
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-pink-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-star" class="size-4" />
              <span>Customer Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-slate-600 text-base">
              Read authentic feedback from clients who have experienced services at {{ businessTitle }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Rating Breakdown Column -->
            <div class="lg:col-span-4 bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200 space-y-6">
              <div class="text-center border-b border-slate-200 pb-6">
                <div class="text-5xl font-serif font-bold text-slate-900">{{ ratingVal }}</div>
                <div class="flex justify-center text-amber-400 my-2">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <div class="text-sm text-slate-500">Based on {{ reviewCountVal }} reviews</div>
              </div>

              <!-- Star Distribution Bars -->
              <div class="space-y-3">
                <div v-for="row in ratingDistribution" :key="row.star" class="flex items-center gap-3 text-xs">
                  <span class="w-12 font-medium text-slate-600 flex items-center gap-1">
                    {{ row.star }} <UIcon name="i-lucide-star" class="size-3 text-amber-400 fill-amber-400" />
                  </span>
                  <div class="grow h-2.5 rounded-full bg-slate-200 overflow-hidden">
                    <div class="h-full bg-pink-600 rounded-full" :style="{ width: `${row.pct}%` }"></div>
                  </div>
                  <span class="w-10 text-right text-slate-500 font-mono">{{ row.count }}</span>
                </div>
              </div>

              <div class="pt-4 text-center">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-xs font-semibold text-pink-700 hover:text-pink-800"
                >
                  <span>View Google Maps Reviews</span>
                  <UIcon name="i-lucide-external-link" class="size-3.5" />
                </a>
              </div>
            </div>

            <!-- Review Cards Grid Column -->
            <div class="lg:col-span-8 grid grid-cols-1 md:grid-cols-2 gap-6">
              <div
                v-for="rev in allReviews"
                :key="rev.review_id || rev.Name"
                class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between"
              >
                <div class="space-y-4">
                  <!-- Reviewer Header -->
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <UAvatar
                        :src="rev.ProfilePicture || undefined"
                        :alt="rev.Name || 'Reviewer'"
                        size="md"
                        class="bg-pink-100 text-pink-800 font-bold"
                      />
                      <div>
                        <div class="font-bold text-slate-900 text-sm">{{ rev.Name || 'Verified Client' }}</div>
                        <div class="text-xs text-slate-400">{{ rev.When || 'Recent review' }}</div>
                      </div>
                    </div>
                    <div class="flex text-amber-400">
                      <UIcon
                        v-for="starIndex in 5"
                        :key="starIndex"
                        name="i-lucide-star"
                        class="size-4"
                        :class="starIndex <= (rev.Rating || 5) ? 'fill-amber-400' : 'text-slate-200'"
                      />
                    </div>
                  </div>

                  <!-- Review Body Text -->
                  <div class="text-slate-600 text-sm leading-relaxed">
                    <p v-if="!expandedReviews[rev.review_id || rev.Name || ''] && (rev.text_original || rev.Description || '').length > 180">
                      {{ (rev.text_original || rev.Description || '').slice(0, 180) }}...
                    </p>
                    <p v-else class="whitespace-pre-line">
                      {{ rev.text_original || rev.Description }}
                    </p>

                    <button
                      v-if="(rev.text_original || rev.Description || '').length > 180"
                      type="button"
                      class="text-xs font-semibold text-pink-700 hover:underline mt-2 inline-block focus:outline-hidden"
                      @click="toggleReviewExpand(rev.review_id || rev.Name || '')"
                    >
                      {{ expandedReviews[rev.review_id || rev.Name || ''] ? 'Show less' : 'Read full review' }}
                    </button>
                  </div>
                </div>

                <div class="pt-4 mt-4 border-t border-slate-100 flex justify-between items-center text-xs text-slate-400">
                  <span>Verified Google Review</span>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 text-pink-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-clock" class="size-4" />
              <span>Weekly Schedule</span>
            </div>
            <h2 class="text-3xl font-serif font-bold text-slate-900">Opening Hours</h2>
            <p class="text-slate-600 text-sm">We are open 7 days a week to accommodate your hair styling schedule.</p>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden divide-y divide-slate-100">
            <div
              v-for="item in formattedHoursList"
              :key="item.day"
              class="flex items-center justify-between p-4 sm:px-8 transition-colors"
              :class="item.isToday ? 'bg-pink-50/70 font-semibold text-pink-900' : 'hover:bg-slate-50 text-slate-700'"
            >
              <div class="flex items-center gap-3">
                <span class="text-base font-medium">{{ item.day }}</span>
                <span v-if="item.isToday" class="px-2 py-0.5 rounded-md bg-pink-200 text-pink-800 text-xs font-bold uppercase tracking-wider">
                  Today
                </span>
              </div>
              <div class="text-sm font-mono text-slate-800">
                {{ item.hours }}
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-pink-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              <span>Visit Salon</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Location &amp; Directions
            </h2>
            <p class="text-slate-600 text-base">
              Conveniently located in G-11/2 Islamabad, Pakistan.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address Card -->
            <div class="lg:col-span-5 bg-slate-50 p-8 rounded-2xl border border-slate-200 space-y-6">
              <h3 class="text-xl font-serif font-bold text-slate-900">Address Information</h3>

              <div class="space-y-4 text-sm">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-pink-600 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-slate-900">Salon Location</div>
                    <div class="text-slate-600 mt-0.5 leading-relaxed">{{ businessAddress }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-pink-600 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-slate-900">Direct Phone</div>
                    <a :href="`tel:${phoneTelUri}`" class="text-pink-700 hover:underline font-medium">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-pink-600 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-slate-900">Operating Hours</div>
                    <div class="text-slate-600">Monday – Sunday: 10:00 AM – 8:25 PM</div>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-200">
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-xl bg-pink-600 hover:bg-pink-700 text-white font-semibold text-sm transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Google Map Iframe -->
            <div class="lg:col-span-7 h-96 rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100">
              <iframe
                title="La Fiore Salon Map Location"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-pink-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-sparkles" class="size-4" />
              <span>Got Questions?</span>
            </div>
            <h2 class="text-3xl font-serif font-bold text-slate-900">Frequently Asked Questions</h2>
            <p class="text-slate-600 text-sm">Find quick answers to common questions about visiting our salon.</p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-white rounded-xl border border-slate-200 shadow-xs [&[open]]:shadow-sm"
            >
              <summary class="flex items-center justify-between p-5 text-base font-semibold text-slate-900 cursor-pointer list-none select-none focus:outline-hidden focus:ring-2 focus:ring-pink-500 rounded-xl">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-right" class="size-5 text-slate-400 group-open:rotate-90 transition-transform shrink-0 ml-4" />
              </summary>
              <div class="px-5 pb-5 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                {{ item.a }}
              </div>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-pink-700 font-semibold text-sm uppercase tracking-wider">
              <UIcon name="i-lucide-mail" class="size-4" />
              <span>Get in Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 tracking-tight">
              Contact La Fiore Salon
            </h2>
            <p class="text-slate-600 text-base">
              Have questions about hair styling or scheduling a appointment? Reach out directly or send us a message below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Info Column -->
            <div class="lg:col-span-5 bg-slate-50 p-8 rounded-2xl border border-slate-200 space-y-6">
              <h3 class="text-2xl font-serif font-bold text-slate-900">Contact Information</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                We welcome phone enquiries and walk-ins during regular opening hours.
              </p>

              <div class="space-y-5 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-slate-500 uppercase tracking-wider">Phone</div>
                    <a :href="`tel:${phoneTelUri}`" class="text-base font-bold text-slate-900 hover:text-pink-700">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-slate-500 uppercase tracking-wider">Address</div>
                    <div class="text-sm font-medium text-slate-900 mt-0.5">
                      {{ businessAddress }}
                    </div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-pink-100 text-pink-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-medium text-slate-500 uppercase tracking-wider">Hours</div>
                    <div class="text-sm font-medium text-slate-900 mt-0.5">
                      Monday – Sunday: 10:00 AM – 8:25 PM
                    </div>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="`tel:${phoneTelUri}`"
                  class="flex items-center justify-center gap-2 w-full py-3.5 px-4 rounded-xl bg-pink-600 hover:bg-pink-700 text-white font-semibold text-sm transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call Us Now</span>
                </a>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 rounded-2xl border border-slate-200 shadow-sm">
              <h3 class="text-2xl font-serif font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-600 text-sm mb-6">
                Fill out the form below to prepare an email message to our salon team.
              </p>

              <!-- Honeypot Field -->
              <div class="hidden" aria-hidden="true">
                <input
                  type="text"
                  name="website"
                  v-model="form.website"
                  tabindex="-1"
                  autocomplete="off"
                />
              </div>

              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                
                <!-- Name Field -->
                <div>
                  <label for="form-name" class="block text-sm font-medium text-slate-700 mb-1">
                    Your Name <span class="text-pink-600">*</span>
                  </label>
                  <input
                    id="form-name"
                    type="text"
                    v-model="form.name"
                    autocomplete="name"
                    maxlength="100"
                    required
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-pink-500 focus:border-pink-500 text-sm text-slate-900 placeholder-slate-400"
                    placeholder="e.g. Sara Ahmed"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1">
                    {{ formErrors.name }}
                  </p>
                </div>

                <!-- Email Field -->
                <div>
                  <label for="form-email" class="block text-sm font-medium text-slate-700 mb-1">
                    Your Email <span class="text-pink-600">*</span>
                  </label>
                  <input
                    id="form-email"
                    type="email"
                    v-model="form.email"
                    autocomplete="email"
                    maxlength="254"
                    required
                    :aria-invalid="!!formErrors.email"
                    :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-pink-500 focus:border-pink-500 text-sm text-slate-900 placeholder-slate-400"
                    placeholder="name@example.com"
                  />
                  <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1">
                    {{ formErrors.email }}
                  </p>
                </div>

                <!-- Phone Field -->
                <div>
                  <label for="form-phone" class="block text-sm font-medium text-slate-700 mb-1">
                    Phone Number <span class="text-xs text-slate-400">(Optional)</span>
                  </label>
                  <input
                    id="form-phone"
                    type="tel"
                    v-model="form.phone"
                    autocomplete="tel"
                    maxlength="30"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-pink-500 focus:border-pink-500 text-sm text-slate-900 placeholder-slate-400"
                    placeholder="+92 300 1234567"
                  />
                </div>

                <!-- Message Field -->
                <div>
                  <label for="form-message" class="block text-sm font-medium text-slate-700 mb-1">
                    Message <span class="text-pink-600">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    rows="4"
                    v-model="form.message"
                    maxlength="2000"
                    required
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'msg-error' : undefined"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-pink-500 focus:border-pink-500 text-sm text-slate-900 placeholder-slate-400"
                    placeholder="Tell us what hair styling services or appointment times you are interested in..."
                  ></textarea>
                  <p v-if="formErrors.message" id="msg-error" class="text-xs text-red-600 mt-1">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Honest submission note -->
                <p class="text-xs text-slate-500">
                  This form opens your email app with your message ready to send.
                </p>

                <!-- Feedback Message -->
                <div
                  v-if="formFeedbackMsg"
                  aria-live="polite"
                  class="p-4 rounded-lg text-sm"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-red-50 text-red-800 border border-red-200'"
                >
                  {{ formFeedbackMsg }}
                </div>

                <!-- Submit Button -->
                <div>
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-pink-600 hover:bg-pink-700 disabled:opacity-50 text-white font-semibold text-base transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-pink-500 focus:ring-offset-2 min-h-[44px]"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Open Email App to Send Message</span>
                  </button>
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 pt-16 pb-24 md:pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-12 border-b border-slate-800">
          
          <!-- Brand Info -->
          <div class="space-y-4 md:col-span-1">
            <div class="font-serif text-2xl font-bold text-white tracking-tight">
              {{ businessTitle }}
            </div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Beauty salon in G-11/2 Islamabad. Offering haircut, blow-dry, coloring, and salon styling services.
            </p>
          </div>

          <!-- Quick Links -->
          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Navigation</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-pink-400 transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-pink-400 transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-pink-400 transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-pink-400 transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-pink-400 transition-colors">Location</a></li>
            </ul>
          </div>

          <!-- Contact Details -->
          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Contact</div>
            <ul class="space-y-2 text-sm">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-pink-500" />
                <a :href="`tel:${phoneTelUri}`" class="hover:text-pink-400 transition-colors">{{ businessPhone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-pink-500 shrink-0 mt-1" />
                <span>{{ businessAddress }}</span>
              </li>
            </ul>
          </div>

          <!-- Opening Hours Summary -->
          <div class="space-y-3">
            <div class="text-sm font-semibold text-white uppercase tracking-wider">Hours</div>
            <div class="text-sm space-y-1">
              <p class="text-slate-300 font-medium">Monday – Sunday</p>
              <p class="text-slate-400">10:00 AM – 8:25 PM</p>
            </div>
          </div>

        </div>

        <!-- Copyright -->
        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-4">
            <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-slate-400 transition-colors">
              Google Maps Profile
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 px-4 py-3 shadow-xl pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="`tel:${phoneTelUri}`"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-pink-600 text-white font-semibold text-sm shadow-xs active:bg-pink-700 min-h-[44px]"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>

        <a
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-100 text-slate-800 font-semibold text-sm border border-slate-300 active:bg-slate-200 min-h-[44px]"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 text-pink-600" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
