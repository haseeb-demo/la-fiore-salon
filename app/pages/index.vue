<script setup lang="ts">
const business = {
  name: "La Fiore Salon",
  category: "Beauty salon",
  phone: "+92 309 3099999",
  address: "Adnan market, Street 59 Ibn-e-Sina Rd, G-11/2 G 11/2 G-11, Islamabad, Pakistan",
  rating: 4.3,
  reviewCount: 230,
  reviews: [
    { name: "Mahvash Khalid", rating: 5, text: "I had an amazing experience with Raymond and his exceptional team! Raymond gave me a fantastic haircut and blow-dry, exactly as I wanted. The whole team was friendly, professional, and made me feel so welcome.", date: "5 months ago" },
    { name: "schanze qureshi", rating: 5, text: "I got my cut and dye by Raymond about two weeks ago and am thrilled by the results! He makes sure to take his time with each client and will never rush through his work and will make sure you leave happy.", date: "7 months ago" },
    { name: "kunza sarwar", rating: 5, text: "I got my hair cut from Raymond yesterday. What an amazing experience. Such a skilled person. He gave attention to every detail, suggested what would look good on my face cut and did my cut exactly how i wanted it.", date: "10 months ago" }
  ],
  hours: {
    "Monday": "10 AM – 8:25 PM",
    "Tuesday": "10 AM – 8:25 PM",
    "Wednesday": "10 AM – 8:25 PM",
    "Thursday": "10 AM – 8:25 PM",
    "Friday": "10 AM – 8:25 PM",
    "Saturday": "10 AM – 8:25 PM",
    "Sunday": "10 AM – 8:25 PM"
  }
}

useSeoMeta({
  title: `${business.name} | ${business.category} in Islamabad`,
  description: `Visit ${business.name} in Islamabad for expert hair and beauty services. Rated ${business.rating} stars by our clients.`,
  ogTitle: business.name,
  ogDescription: `Professional beauty services at ${business.name}. Book your appointment today.`,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

defineOgImage('BusinessInfoSquare.takumi', {}, {
  key: 'whatsapp',
  width: 800,
  height: 800,
})

const isMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900 font-sans">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <div class="font-bold text-xl tracking-tight">{{ business.name }}</div>
        <div class="hidden md:flex gap-6 text-sm font-medium text-gray-600">
          <a href="#about" class="hover:text-pink-600 transition">About</a>
          <a href="#reviews" class="hover:text-pink-600 transition">Reviews</a>
          <a href="#contact" class="hover:text-pink-600 transition">Contact</a>
        </div>
        <a href="tel:+923093099999" class="bg-pink-600 text-white px-4 py-2 rounded-full text-sm font-semibold hover:bg-pink-700 transition">Call Now</a>
      </nav>
    </header>

    <!-- Hero -->
    <section class="max-w-7xl mx-auto px-4 py-16 md:py-24 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <span class="text-pink-600 font-bold tracking-wider text-sm uppercase">Welcome to La Fiore</span>
        <h1 class="text-5xl md:text-6xl font-extrabold mt-4 mb-6 leading-tight">Elevate Your Style with Professional Care</h1>
        <p class="text-lg text-gray-600 mb-8 max-w-lg">Discover premium beauty services in the heart of Islamabad. Our signature stylists are dedicated to bringing out your unique beauty with precision and passion.</p>
        <div class="flex gap-4">
          <a href="tel:+923093099999" class="bg-gray-900 text-white px-8 py-3 rounded-full font-semibold hover:bg-gray-800 transition">Book Appointment</a>
        </div>
      </div>
      <div class="relative">
        <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLexcDcWcQJigpx478lv8mpjMU0Tpw4JJRmxTwvmGLBgvXTMQfwBIHFQ4ZvDPP09HkowbbqWES0Ihs9HcOVe0NIJnjztx7_THYHm42oUZAsgx3sKDIWzl-TK9DPoYQlpm1ytv7pNMqd3cHge=w408-h544-k-no" alt="La Fiore Salon Interior" class="rounded-2xl shadow-xl w-full object-cover h-[500px]">
      </div>
    </section>

    <!-- Highlights -->
    <section class="bg-gray-50 py-16">
      <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
        <div class="text-center">
          <div class="text-3xl font-bold text-gray-900">{{ business.rating }}</div>
          <div class="text-sm text-gray-500">Google Rating</div>
        </div>
        <div class="text-center">
          <div class="text-3xl font-bold text-gray-900">{{ business.reviewCount }}</div>
          <div class="text-sm text-gray-500">Verified Reviews</div>
        </div>
        <div class="text-center">
          <div class="text-3xl font-bold text-gray-900">7 Days</div>
          <div class="text-sm text-gray-500">Open Weekly</div>
        </div>
        <div class="text-center">
          <div class="text-3xl font-bold text-gray-900">Expert</div>
          <div class="text-sm text-gray-500">Signature Styling</div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="max-w-7xl mx-auto px-4 py-24">
      <div class="grid md:grid-cols-2 gap-16 items-center">
        <div>
          <h2 class="text-4xl font-bold mb-6">Experience Excellence in Beauty</h2>
          <p class="text-gray-600 leading-relaxed mb-6">At La Fiore Salon, we believe that every client deserves personalized attention and top-tier service. Our experienced team uses signature techniques to ensure you leave feeling refreshed and confident. We prioritize quality, detail, and a welcoming atmosphere in everything we do.</p>
        </div>
        <div class="bg-gray-100 rounded-2xl p-8 border border-gray-200">
          <h3 class="font-bold text-xl mb-4">Opening Hours</h3>
          <ul class="space-y-2 text-sm text-gray-700">
            <li v-for="(time, day) in business.hours" :key="day" class="flex justify-between">
              <span class="font-medium">{{ day }}</span>
              <span>{{ time }}</span>
            </li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="bg-gray-900 text-white py-24">
      <div class="max-w-7xl mx-auto px-4">
        <h2 class="text-4xl font-bold mb-12 text-center">What Our Clients Say</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.name" class="bg-gray-800 p-8 rounded-2xl">
            <div class="flex text-yellow-400 mb-4">★★★★★</div>
            <p class="text-gray-300 italic mb-6">"{{ review.text }}"</p>
            <div class="font-bold">{{ review.name }}</div>
            <div class="text-xs text-gray-500">{{ review.date }}</div>
          </div>
        </div>
      </div>
    </section>

    <!-- Location / Contact -->
    <section id="contact" class="max-w-7xl mx-auto px-4 py-24">
      <div class="grid md:grid-cols-2 gap-16">
        <div>
          <h2 class="text-4xl font-bold mb-8">Visit Us</h2>
          <div class="space-y-6">
            <div>
              <h4 class="font-bold text-gray-900">Address</h4>
              <p class="text-gray-600">{{ business.address }}</p>
            </div>
            <div>
              <h4 class="font-bold text-gray-900">Phone</h4>
              <a href="tel:+923093099999" class="text-pink-600 hover:underline">{{ business.phone }}</a>
            </div>
            <a href="https://www.google.com/maps/place/La+Fiore+Salon/data=!4m7!3m6!1s0x38dfbd4b285a85e7:0xaaa60a3db61cfdd2!8m2!3d33.6720455!4d72.9915146!16s%2Fg%2F11qndpjgdf!19sChIJ54VaKEu93zgR0v0ctj0Kpqo" class="inline-block bg-gray-900 text-white px-6 py-3 rounded-full font-semibold hover:bg-gray-800 transition">Get Directions</a>
          </div>
        </div>
        <div class="bg-gray-100 rounded-2xl h-80 flex items-center justify-center text-gray-400 border border-gray-200">
          [Map view available via link]
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="border-t border-gray-100 py-12 text-center text-sm text-gray-500">
      <p class="font-bold text-gray-900 mb-2">{{ business.name }}</p>
      <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>
  </div>
</template>
