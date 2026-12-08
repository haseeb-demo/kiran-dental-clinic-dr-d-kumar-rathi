<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: 67.0428975,
  title: "Kiran Dental Clinic ( Dr D Kumar Rathi )",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "Plot# 15/C , Mezzanine Floor, 1st Commercial Lane, Main Zamzama Street, opposite Standard Bank, DHA Phase 5 Zamzama Commercial Area Defence V Karachi, 75500, Pakistan",
  open_hours: {
    Friday: ["Closed"],
    Monday: ["12–3 PM"],
    Saturday: ["12–3 PM"],
    Sunday: ["12–3 PM"],
    Thursday: ["12–3 PM"],
    Tuesday: ["12–3 PM"],
    Wednesday: ["12–3 PM"]
  },
  web_site: "",
  phone: "+92 333 3014412",
  review_count: 2,
  review_rating: 5,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 0, "5": 2 },
  latitude: 24.8162316,
  timezone: "Asia/Karachi",
  place_id: "ChIJ__ggB6g9sz4RyIkEK8AIAFM",
  complete_address: {
    borough: "DHA Phase 5 Zamzama Commercial Area Defence V",
    street: "Plot# 15/C , Mezzanine Floor, 1st Commercial Lane, Main Zamzama Street, opposite Standard Bank",
    city: "Karachi",
    postal_code: "75500",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Koshila Rathi",
      Rating: 5,
      Description: "",
      When: "6 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNpbWJlMWVREAE",
      published_at: "2020-11-07T20:58:59.35424Z"
    },
    {
      Name: "good vedeos",
      Rating: 5,
      Description: "",
      When: "6 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNpN3VDb0dnEAE",
      published_at: "2020-11-03T07:53:51.553013Z"
    }
  ]
}

const b = computed(() => rawData.value || fallbackData)

const title = computed(() => b.value?.title || 'Kiran Dental Clinic')
const category = computed(() => b.value?.category || 'Dental clinic')
const phone = computed(() => b.value?.phone || '+92 333 3014412')
const addressStr = computed(() => b.value?.address || 'Plot# 15/C, Main Zamzama Street, DHA Phase 5, Karachi')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const rating = computed(() => b.value?.review_rating || 5)
const reviewCount = computed(() => b.value?.review_count || 2)

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Professional dental care services at ${title.value} located in ${city.value}. Expert treatments, patient comfort, and reliable dental health solutions.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional dental care services at ${title.value} located in ${city.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional dental care services at ${title.value} located in ${city.value}.`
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

import { defineLocalBusiness, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineLocalBusiness({
    name: title.value,
    image: '',
    telephone: phone.value,
    address: {
      streetAddress: b.value?.complete_address?.street || addressStr.value,
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code || '75500',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      latitude: b.value?.latitude || 24.8162316,
      longitude: b.value?.longitude || 67.0428975
    },
    priceRange: '$$',
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '12:00',
        closes: '15:00'
      }
    ]
  })
])

const mobileMenuOpen = ref(false)

const todayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayName.value = days[new Date().getDay()] || ''
})

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }
  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill out all required fields.'
    return
  }

  if (name.length > 100 || email.length > 254 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Input exceeds maximum allowed length.'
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

  const recipient = 'info@kirandentalclinic.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via the website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone}\n\nMessage:\n${message}`)

  setTimeout(() => {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  }, 400)
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs">
            KD
          </div>
          <div>
            <span class="block font-semibold text-stone-900 leading-tight text-base sm:text-lg">{{ title }}</span>
            <span class="block text-xs text-stone-500">{{ category }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors">Hours</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-teal-700 transition-colors">Location</a>
          <a href="#contact" class="hover:text-teal-700 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-800 hover:text-teal-700">
            <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
            <span>{{ phone }}</span>
          </a>
          <UButton as="a" href="#contact" size="md" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-xl shadow-xs transition-all">
            Book Appointment
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-700" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-700" @click="mobileMenuOpen = false">Services</a>
        <a href="#hours" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-700" @click="mobileMenuOpen = false">Hours</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-700" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#location" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-700" @click="mobileMenuOpen = false">Location</a>
        <a href="#contact" class="block py-2 text-base font-medium text-stone-700 hover:text-teal-700" @click="mobileMenuOpen = false">Contact</a>
        <div class="pt-4 flex flex-col gap-3">
          <a :href="`tel:${phone}`" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-stone-100 font-semibold text-stone-800">
            <UIcon name="i-lucide-phone" class="size-5 text-teal-600" />
            <span>Call {{ phone }}</span>
          </a>
          <UButton as="a" href="#contact" block size="lg" class="bg-(--brand) text-white font-medium justify-center py-3 rounded-xl" @click="mobileMenuOpen = false">
            Book Appointment
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-16 lg:py-24 bg-gradient-to-b from-teal-50/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 text-teal-800 text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Trusted Dental Care in {{ city }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ title }}
              </h1>
              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Providing professional dental care, preventive hygiene, and expert treatments in a comfortable environment located in {{ city }}.
              </p>
              
              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton as="a" href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition-all">
                  Book an Appointment
                </UButton>
                <UButton as="a" href="#services" variant="outline" size="xl" class="border-stone-300 text-stone-700 hover:bg-stone-50 font-semibold px-8 py-4 rounded-xl">
                  Our Services
                </UButton>
              </div>

              <div class="pt-6 border-t border-stone-200/80 flex items-center justify-center lg:justify-start gap-6 text-sm text-stone-600">
                <div class="flex items-center gap-1.5">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="font-bold text-stone-900">{{ rating }}.0</span>
                  <span class="text-stone-500">({{ reviewCount }} reviews)</span>
                </div>
                <div class="hidden sm:flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-teal-600" />
                  <span>{{ city }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-teal-900 p-8 sm:p-12 text-white">
                <div class="absolute inset-0 bg-[radial-gradient(circle_at_top_right,rgba(20,184,166,0.2),transparent_50%)]" />
                <div class="relative space-y-6">
                  <div class="size-14 rounded-2xl bg-white/10 backdrop-blur-md flex items-center justify-center text-teal-300">
                    <UIcon name="i-lucide-stethoscope" class="size-7" />
                  </div>
                  <h3 class="text-2xl font-bold">Expert Dental Services</h3>
                  <p class="text-teal-100 text-sm leading-relaxed">
                    Dedicated to maintaining your dental health with professional care and individualized attention. Visit our clinic at {{ addressStr }}.
                  </p>
                  <div class="pt-4 border-t border-teal-800/80 flex flex-col gap-3">
                    <div class="flex items-center gap-3 text-sm">
                      <UIcon name="i-lucide-clock" class="size-4 text-teal-300 shrink-0" />
                      <span>Daily Hours: 12:00 PM – 3:00 PM</span>
                    </div>
                    <div class="flex items-center gap-3 text-sm">
                      <UIcon name="i-lucide-phone-call" class="size-4 text-teal-300 shrink-0" />
                      <span>{{ phone }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-stone-200 bg-stone-50/50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900">{{ rating }} / 5</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium">Patient Rating</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900">{{ reviewCount }}</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium">Verified Reviews</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900">12 - 3 PM</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium">Daily Schedule</div>
            </div>
            <div class="space-y-1">
              <div class="text-2xl sm:text-3xl font-bold text-stone-900">Karachi</div>
              <div class="text-xs sm:text-sm text-stone-500 font-medium">Location</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider">About Our Practice</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Professional Dental Care Focused on Your Smile
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed">
                {{ title }} provides professional dental healthcare services in {{ city }}. Located conveniently at {{ addressStr }}, our practice is dedicated to delivering reliable dental treatments and patient guidance.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Professional Consultations</h3>
                    <p class="text-sm text-stone-600">Thorough checkups and personalized dental care recommendations.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Patient-Centric Approach</h3>
                    <p class="text-sm text-stone-600">Comfortable environment with attentive care for every patient.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="lg:col-span-6">
              <div class="bg-stone-100 rounded-3xl p-8 sm:p-10 border border-stone-200/80 space-y-6">
                <h3 class="text-xl font-bold text-stone-900">Quick Information</h3>
                <div class="space-y-4 text-sm">
                  <div class="flex items-center justify-between py-3 border-b border-stone-200">
                    <span class="text-stone-500 font-medium">Category</span>
                    <span class="font-semibold text-stone-900">{{ category }}</span>
                  </div>
                  <div class="flex items-center justify-between py-3 border-b border-stone-200">
                    <span class="text-stone-500 font-medium">City</span>
                    <span class="font-semibold text-stone-900">{{ city }}</span>
                  </div>
                  <div class="flex items-center justify-between py-3 border-b border-stone-200">
                    <span class="text-stone-500 font-medium">Phone</span>
                    <a :href="`tel:${phone}`" class="font-semibold text-teal-700 hover:underline">{{ phone }}</a>
                  </div>
                  <div class="flex items-center justify-between py-3">
                    <span class="text-stone-500 font-medium">Status</span>
                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-emerald-100 text-emerald-800">
                      Open Daily
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-stone-50/70 border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider">Our Offerings</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Comprehensive Dental Treatments
            </h2>
            <p class="text-stone-600">
              We provide essential dental care services tailored to maintain your oral hygiene and dental well-being.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white rounded-2xl p-8 border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Routine Checkups</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Comprehensive dental examinations to detect issues early and maintain healthy teeth and gums.
              </p>
            </div>
            <div class="bg-white rounded-2xl p-8 border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Preventive Care</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Professional cleaning and preventative treatments to protect your smile against common dental conditions.
              </p>
            </div>
            <div class="bg-white rounded-2xl p-8 border border-stone-200/80 shadow-xs space-y-4">
              <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Dental Consultations</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Expert advice and treatment planning for restorative and cosmetic dental procedures.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-(--brand) text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">
            Ready to Take Care of Your Dental Health?
          </h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto">
            Book an appointment with {{ title }} today or call us directly to discuss your dental care needs.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
            <UButton as="a" href="#contact" size="xl" class="bg-white text-teal-900 hover:bg-teal-50 font-semibold px-8 py-4 rounded-xl shadow-md transition-all">
              Book Appointment Now
            </UButton>
            <UButton as="a" :href="`tel:${phone}`" variant="outline" size="xl" class="border-white text-white hover:bg-white/10 font-semibold px-8 py-4 rounded-xl">
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider">Patient Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected Reviews
            </h2>
            <p class="text-stone-600">
              Read feedback from patients who have visited our clinic.
            </p>
          </div>

          <div class="grid md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div v-for="(review, index) in (b?.user_reviews || [])" :key="index" class="bg-stone-50 rounded-2xl p-8 border border-stone-200/80 space-y-4 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-stone-500">{{ review.When || 'Recent' }}</span>
                </div>
                <p class="text-stone-700 italic">
                  "{{ review.text_original || review.Description || 'Exceptional dental care and professional service.' }}"
                </p>
              </div>
              <div class="pt-4 border-t border-stone-200 flex items-center gap-3">
                <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                  {{ (review.Name || 'Patient').charAt(0) }}
                </div>
                <div>
                  <div class="font-semibold text-stone-900 text-sm">{{ review.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-stone-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 bg-stone-50/70 border-y border-stone-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider">Schedule</span>
            <h2 class="text-3xl font-bold tracking-tight text-stone-900">Opening Hours</h2>
            <p class="text-stone-600">Visit us during our weekly operational hours.</p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200/80 overflow-hidden shadow-xs">
            <div
              v-for="(times, day) in (b?.open_hours || {})"
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-stone-100 last:border-b-0"
              :class="{ 'bg-teal-50/60 font-semibold': todayName === day }"
            >
              <span class="text-stone-800 flex items-center gap-2">
                <span>{{ day }}</span>
                <UBadge v-if="todayName === day" color="neutral" variant="subtle" size="sm">Today</UBadge>
              </span>
              <span class="text-stone-600 font-medium">
                {{ Array.isArray(times) ? times.join(', ') : 'Closed' }}
              </span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider">Find Us</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Our Location</h2>
              <p class="text-stone-600 leading-relaxed">
                {{ addressStr }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-center gap-3 text-stone-700">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <span>{{ city }}, Pakistan</span>
                </div>
                <div class="flex items-center gap-3 text-stone-700">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <a :href="`tel:${phone}`" class="hover:text-teal-700 font-medium">{{ phone }}</a>
                </div>
              </div>
              <div class="pt-4">
                <UButton
                  as="a"
                  :href="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr)}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  size="lg"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-6 py-3 rounded-xl shadow-xs"
                >
                  Get Directions
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-stone-200 shadow-lg h-[400px] bg-stone-100">
                <iframe
                  title="Clinic Location Map"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${encodeURIComponent(addressStr)}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 bg-stone-50/70 border-t border-stone-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider">FAQ</span>
            <h2 class="text-3xl font-bold tracking-tight text-stone-900">Frequently Asked Questions</h2>
            <p class="text-stone-600">Find answers to common inquiries about our clinic.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-stone-200/80 p-6 shadow-xs open:ring-2 open:ring-teal-600/20 transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are open daily from 12:00 PM to 3:00 PM, except on Fridays when we are closed.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200/80 p-6 shadow-xs open:ring-2 open:ring-teal-600/20 transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                We are located at {{ addressStr }} in {{ city }}.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200/80 p-6 shadow-xs open:ring-2 open:ring-teal-600/20 transition-all">
              <summary class="flex justify-between items-center font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">
                You can easily reach us by calling {{ phone }} or by filling out the contact form below.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-teal-700 font-semibold text-sm uppercase tracking-wider">Get in Touch</span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">Contact Us</h2>
              <p class="text-stone-600 leading-relaxed">
                Have questions or want to schedule an appointment? Reach out to us through any of the contact methods below or send us a direct message.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4 text-stone-700">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500 font-medium">Phone</div>
                    <a :href="`tel:${phone}`" class="font-semibold text-stone-900 hover:text-teal-700">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 text-stone-700">
                  <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500 font-medium">Address</div>
                    <div class="font-semibold text-stone-900 text-sm">{{ addressStr }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-stone-50 rounded-3xl p-8 sm:p-10 border border-stone-200/80 shadow-xs">
                <h3 class="text-xl font-bold text-stone-900 mb-2">Send Us a Message</h3>
                <p class="text-stone-600 text-sm mb-6">Fill out the form below to prepare your enquiry.</p>

                <form @submit.prevent="handleContactSubmit" class="space-y-4">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-4">
                    <div class="space-y-1.5">
                      <label for="name" class="block text-sm font-semibold text-stone-700">Name <span class="text-red-500">*</span></label>
                      <input
                        type="text"
                        id="name"
                        v-model="form.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-sm"
                        placeholder="Your full name"
                      />
                    </div>
                    <div class="space-y-1.5">
                      <label for="email" class="block text-sm font-semibold text-stone-700">Email <span class="text-red-500">*</span></label>
                      <input
                        type="email"
                        id="email"
                        v-model="form.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-sm"
                        placeholder="your.email@example.com"
                      />
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="phone-input" class="block text-sm font-semibold text-stone-700">Phone (Optional)</label>
                    <input
                      type="tel"
                      id="phone-input"
                      v-model="form.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-sm"
                      placeholder="Your phone number"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="message" class="block text-sm font-semibold text-stone-700">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-sm"
                      placeholder="How can we help you?"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" aria-live="polite" class="p-3 rounded-xl bg-red-50 text-red-700 text-sm font-medium">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium space-y-1">
                    <p class="font-bold">Your email app should have opened.</p>
                    <p class="text-xs">If it did not, contact us directly at info@kirandentalclinic.example or call {{ phone }}.</p>
                  </div>

                  <div class="pt-2">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-xs transition-all disabled:opacity-50 cursor-pointer"
                    >
                      {{ formStatus === 'sending' ? 'Preparing...' : 'Send Message' }}
                    </button>
                    <p class="mt-2 text-xs text-stone-500">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 pb-12 border-b border-stone-800">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-teal-700 text-white flex items-center justify-center font-bold text-lg">
                KD
              </div>
              <span class="text-white font-semibold text-lg">{{ title }}</span>
            </div>
            <p class="text-sm text-stone-400 max-w-sm">
              Providing professional dental healthcare and patient care services in {{ city }}.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="text-white font-semibold text-sm uppercase tracking-wider">Contact Info</h3>
            <div class="space-y-2 text-sm">
              <p>{{ addressStr }}</p>
              <p><a :href="`tel:${phone}`" class="hover:text-white">{{ phone }}</a></p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>&copy; {{ currentYear }} {{ title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#" class="hover:text-stone-400">Privacy Policy</a>
            <a href="#" class="hover:text-stone-400">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a
        :href="`tel:${phone}`"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-stone-100 font-semibold text-stone-800 text-sm border border-stone-200"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-teal-600" />
        <span>Call Now</span>
      </a>
      <UButton
        as="a"
        href="#contact"
        size="lg"
        class="flex-1 bg-(--brand) text-white font-semibold justify-center py-3 rounded-xl text-sm"
      >
        Book Visit
      </UButton>
    </div>
  </div>
</template>
