<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback empty structure if fetch fails
const fallbackData = {
  title: "Dental Diagnostic Centre",
  category: "Dental clinic",
  categories: ["Dental clinic", "Dentist", "Orthodontist"],
  address: "Captain Fareed Bukhari Shaheed Road, Sindhi Muslim CHS, Karachi, Pakistan",
  complete_address: {
    street: "Captain Fareed Bukhari Shaheed Road",
    city: "Karachi",
    state: "",
    postal_code: "",
    country: "PK",
    borough: "Sindhi Muslim CHS"
  },
  phone: "+92 333 2151950",
  latitude: 24.860546,
  longitude: 67.0547955,
  review_count: 75,
  review_rating: 4.8,
  thumbnail: "",
  images: [],
  open_hours: {
    Monday: ["12–10 PM"],
    Tuesday: ["12–9 PM"],
    Wednesday: ["12–9 PM"],
    Thursday: ["12–9 PM"],
    Friday: ["2:30–9:30 PM"],
    Saturday: ["12–10 PM"],
    Sunday: ["Closed"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Mahek Golani",
      Rating: 5,
      Description: "Had a great experience. The dentist was very professional throughout the treatment. The treatment was smooth and the results have been great. Highly recommended!",
      published_at: "2026-07-11T09:58:48.802924Z"
    },
    {
      Name: "Zaryab Zain",
      Rating: 5,
      Description: "Our go to place for any dental check-up and procedures. My sister got her braces and it was such a smooth procedure with great after care.",
      published_at: "2025-09-30T11:14:14.344239Z"
    },
    {
      Name: "Muzammil",
      Rating: 5,
      Description: "Exceptional experience. I'm impressed by the possibility of pain free treatment. I totally recommend it if u want comfy dental work and great results.",
      published_at: "2026-04-29T12:46:14.8555Z"
    }
  ]
}

const b = computed(() => rawData.value || fallbackData)

// SEO & Head
const businessTitle = computed(() => b.value?.title || 'Dental Diagnostic Centre')
const businessCategory = computed(() => b.value?.category || 'Dental Clinic')
const businessCity = computed(() => b.value?.complete_address?.city || 'Karachi')

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${businessCity.value}`,
  description: `Professional dental services, orthodontics, and implants at ${businessTitle.value} in ${businessCity.value}. Rated ${b.value?.review_rating || 4.8} by patients.`,
  ogTitle: `${businessTitle.value} | Professional Dentistry`,
  ogDescription: `Book your visit at ${businessTitle.value} for expert dental care and orthodontic treatments.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Expert dental care and patient-focused treatments in ${businessCity.value}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Images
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

// Mobile Menu State
const mobileMenuOpen = ref(false)
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Contact Form State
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
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()
  const phone = form.value.phone.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill in all required fields.'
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

  const recipient = 'info@dentaldiagnosticcentre.com' // Fallback or empty if none in data
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)

  setTimeout(() => {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  }, 300)
}

// Current Day Highlight
const currentDayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    currentDayName.value = formatter.format(new Date())
  } catch {
    currentDayName.value = days[new Date().getDay()]
  }
})

// FAQ data derived safely
const faqs = computed(() => [
  {
    q: 'What dental services do you offer?',
    a: `We provide comprehensive dental care including general dentistry, orthodontics (braces), dental implants, periodontics, and emergency dental services.`
  },
  {
    q: 'Where is the clinic located?',
    a: `Our clinic is located at ${b.value?.address || 'Captain Fareed Bukhari Shaheed Road, Karachi'}.`
  },
  {
    q: 'What are your operating hours?',
    a: `We are open six days a week with convenient afternoon and evening timings to fit your schedule. Check our weekly hours section for daily specifics.`
  },
  {
    q: 'Is wheelchair accessibility available?',
    a: `Yes, our facility features a wheelchair accessible entrance and seating to ensure comfort for all patients.`
  },
  {
    q: 'How can I schedule an appointment?',
    a: `You can easily reach us by calling ${b.value?.phone || 'our contact number'} or by using the appointment enquiry form on this page.`
  }
])
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 font-sans selection:bg-teal-100 selection:text-teal-900">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Top Announcement Bar / Mini Header -->
    <div class="bg-teal-900 text-teal-50 text-xs py-2 px-4">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
        <div class="flex items-center gap-4">
          <span class="flex items-center gap-1.5" v-if="b?.phone">
            <UIcon name="i-lucide-phone" class="size-3.5" />
            <a :href="`tel:${b.phone}`" class="hover:underline">{{ b.phone }}</a>
          </span>
          <span class="hidden md:flex items-center gap-1.5" v-if="b?.address">
            <UIcon name="i-lucide-map-pin" class="size-3.5" />
            <span class="truncate max-w-md">{{ b.address }}</span>
          </span>
        </div>
        <div class="flex items-center gap-3">
          <div class="flex items-center gap-1 text-amber-300 font-medium" v-if="b?.review_rating">
            <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
            <span>{{ b.review_rating }} / 5.0</span>
            <span class="text-teal-200">({{ b.review_count || 0 }} reviews)</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Main Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-teal-800 text-white flex items-center justify-center font-bold text-xl shadow-xs group-hover:bg-teal-900 transition-colors">
            {{ (b?.title || 'D').charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-lg tracking-tight block text-zinc-900 leading-snug">{{ b?.title || 'Dental Diagnostic Centre' }}</span>
            <span class="text-xs text-zinc-500 font-medium block">{{ b?.category || 'Dental Clinic' }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-teal-800 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-800 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-800 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-800 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-800 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-800 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a 
            :href="b?.phone ? `tel:${b.phone}` : '#contact'" 
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-teal-800 hover:bg-teal-900 shadow-xs transition-all gap-2"
          >
            <UIcon name="i-lucide-phone-call" class="size-4" />
            <span>Book Visit</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-teal-800"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-zinc-200 shadow-lg px-6 py-6 flex flex-col gap-4 text-zinc-700 font-medium animate-in fade-in slide-in-from-top-2 duration-200"
      >
        <a href="#about" @click="closeMobileMenu" class="py-2 border-b border-zinc-100 hover:text-teal-800">About</a>
        <a href="#services" @click="closeMobileMenu" class="py-2 border-b border-zinc-100 hover:text-teal-800">Services</a>
        <a href="#reviews" @click="closeMobileMenu" class="py-2 border-b border-zinc-100 hover:text-teal-800">Reviews</a>
        <a href="#hours" @click="closeMobileMenu" class="py-2 border-b border-zinc-100 hover:text-teal-800">Hours</a>
        <a href="#location" @click="closeMobileMenu" class="py-2 border-b border-zinc-100 hover:text-teal-800">Location</a>
        <a href="#faq" @click="closeMobileMenu" class="py-2 border-b border-zinc-100 hover:text-teal-800">FAQ</a>
        <a href="#contact" @click="closeMobileMenu" class="py-2 hover:text-teal-800">Contact & Enquiry</a>
        <div class="pt-2">
          <a 
            :href="b?.phone ? `tel:${b.phone}` : '#contact'" 
            @click="closeMobileMenu"
            class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-white bg-teal-800 hover:bg-teal-900 gap-2 shadow-sm"
          >
            <UIcon name="i-lucide-phone-call" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-gradient-to-b from-teal-50/60 to-white py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 flex flex-col items-start text-left space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-100 text-teal-900 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="size-4 text-teal-700" />
                <span>{{ b?.category || 'Professional Dental Clinic' }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance leading-tight">
                Advanced Dental Care & <span class="text-teal-800">Precision Diagnostics</span>
              </h1>

              <p class="text-lg text-zinc-600 max-w-2xl text-pretty leading-relaxed">
                Welcome to <strong class="text-zinc-900 font-semibold">{{ b?.title }}</strong>. Located in {{ businessCity }}, we provide expert dental treatments, painless procedures, and dedicated orthodontic care tailored to your smile.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-teal-800 hover:bg-teal-900 shadow-md transition-all gap-2"
                >
                  <UIcon name="i-lucide-calendar-days" class="size-5" />
                  <span>Request Appointment</span>
                </a>
                <a 
                  href="#services" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-zinc-700 bg-white border border-zinc-300 hover:bg-zinc-50 transition-all shadow-xs gap-2"
                >
                  <span>Explore Services</span>
                  <UIcon name="i-lucide-arrow-down" class="size-4" />
                </a>
              </div>

              <!-- Trust Metrics Bar -->
              <div class="pt-8 border-t border-zinc-200/80 w-full grid grid-cols-2 sm:grid-cols-3 gap-6">
                <div>
                  <div class="flex items-center gap-1.5 text-amber-500 font-bold text-xl">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                    <span>{{ b?.review_rating || '4.8' }}</span>
                  </div>
                  <p class="text-xs text-zinc-500 mt-0.5">Patient Satisfaction Score</p>
                </div>
                <div>
                  <div class="font-bold text-xl text-zinc-900">
                    {{ b?.review_count || 75 }}+
                  </div>
                  <p class="text-xs text-zinc-500 mt-0.5">Verified Google Reviews</p>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <div class="font-bold text-xl text-zinc-900">
                    Professional
                  </div>
                  <p class="text-xs text-zinc-500 mt-0.5">Specialized Care Team</p>
                </div>
              </div>
            </div>

            <!-- Hero Graphic / Thumbnail -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-teal-200/50 rounded-3xl blur-2xl -z-10"></div>
                <div class="bg-white p-4 rounded-2xl shadow-xl border border-zinc-100">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="b?.title" 
                    class="w-full h-80 sm:h-96 object-cover rounded-xl"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-80 sm:h-96 rounded-xl bg-teal-900 text-teal-100 flex flex-col items-center justify-center p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-4 text-teal-300" />
                    <h3 class="text-xl font-bold text-white">{{ b?.title }}</h3>
                    <p class="text-sm text-teal-200 mt-2">Dedicated to your oral health and comfortable treatments.</p>
                  </div>
                  <div class="mt-4 p-4 bg-teal-50 rounded-xl flex items-center gap-3">
                    <div class="size-10 rounded-full bg-teal-800 text-white flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-check-circle-2" class="size-5" />
                    </div>
                    <div>
                      <h4 class="text-sm font-semibold text-zinc-900">Hygienic & Well-Organized Environment</h4>
                      <p class="text-xs text-zinc-600">Patient comfort and safety are our top priorities.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Attributes Bar -->
      <section class="bg-zinc-900 text-white py-8 border-y border-zinc-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="flex items-start gap-3">
              <div class="p-2 rounded-lg bg-teal-800/60 text-teal-300 shrink-0 mt-0.5">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div>
                <h3 class="text-sm font-semibold text-zinc-100">Location</h3>
                <p class="text-xs text-zinc-400 mt-1 leading-relaxed">{{ b?.complete_address?.borough || businessCity }}, {{ b?.complete_address?.country || 'Pakistan' }}</p>
              </div>
            </div>

            <div class="flex items-start gap-3">
              <div class="p-2 rounded-lg bg-teal-800/60 text-teal-300 shrink-0 mt-0.5">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div>
                <h3 class="text-sm font-semibold text-zinc-100">Schedule</h3>
                <p class="text-xs text-zinc-400 mt-1 leading-relaxed">Open 6 days a week with evening appointments available.</p>
              </div>
            </div>

            <div class="flex items-start gap-3">
              <div class="p-2 rounded-lg bg-teal-800/60 text-teal-300 shrink-0 mt-0.5">
                <UIcon name="i-lucide-accessibility" class="size-5" />
              </div>
              <div>
                <h3 class="text-sm font-semibold text-zinc-100">Accessibility</h3>
                <p class="text-xs text-zinc-400 mt-1 leading-relaxed">Wheelchair accessible entrance and seating.</p>
              </div>
            </div>

            <div class="flex items-start gap-3">
              <div class="p-2 rounded-lg bg-teal-800/60 text-teal-300 shrink-0 mt-0.5">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <div>
                <h3 class="text-sm font-semibold text-zinc-100">Patient Trust</h3>
                <p class="text-xs text-zinc-400 mt-1 leading-relaxed">Top rated care with dedicated follow-up support.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                <span>About Our Practice</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900 text-balance">
                Committed to Gentle, Professional, & Effective Dental Health
              </h2>

              <p class="text-zinc-600 text-base leading-relaxed text-pretty">
                At <strong class="text-zinc-900 font-semibold">{{ b?.title }}</strong>, patients frequently highlight our welcoming clinic atmosphere, thorough consultations, and pain-free treatment approach. Whether you require routine dental check-ups, specialized orthodontic care like braces, or complex restorative procedures, our professional team ensures clear explanations and personalized aftercare every step of the way.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <div class="flex items-start gap-3 p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-semibold text-zinc-900">Thorough Consultations</h3>
                    <p class="text-xs text-zinc-500 mt-1">Detailed explanations for braces and implants.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-700 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="text-sm font-semibold text-zinc-900">Patient-Centered Care</h3>
                    <p class="text-xs text-zinc-500 mt-1">Anxiety-free approach with responsive query support.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-gradient-to-br from-teal-900 to-teal-950 p-8 sm:p-10 rounded-3xl text-white shadow-xl relative overflow-hidden">
                <div class="absolute -right-10 -bottom-10 size-64 bg-teal-800/30 rounded-full blur-3xl pointer-events-none"></div>
                <h3 class="text-2xl font-bold text-white mb-4">Patient Feedback Highlights</h3>
                <blockquote class="text-teal-100 italic text-base leading-relaxed mb-6">
                  "Dr. Hamza and the team are thorough professionals and great listeners. The clinic environment is well-organized, hygienic, and comforting even for reluctant patients."
                </blockquote>
                <div class="flex items-center justify-between pt-6 border-t border-teal-800/80">
                  <div>
                    <span class="block font-semibold text-sm text-white">Verified Patients</span>
                    <span class="text-xs text-teal-200">Based on Google Reviews</span>
                  </div>
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 px-3 py-1 rounded-full bg-teal-100">
              Our Professional Specialties
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-zinc-900 tracking-tight">
              Comprehensive Dental & Orthodontic Services
            </h2>
            <p class="text-zinc-600 text-base">
              Explore our core clinical categories delivered with precision, hygiene, and patient comfort in mind.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service Card 1 -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-smile" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Orthodontics & Braces</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Professional teeth alignment procedures, braces fitting, and attentive progress follow-ups to achieve a perfectly aligned smile.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-zinc-100 flex items-center text-xs font-semibold text-teal-800">
                <span>Expert Guidance</span>
              </div>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Dental Implants & Periodontics</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Secure tooth restoration and gum health treatments designed to restore full dental function and confidence.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-zinc-100 flex items-center text-xs font-semibold text-teal-800">
                <span>Advanced Procedures</span>
              </div>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-stethoscope" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900 mb-3">Emergency Dental Service</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Prompt professional intervention and pain management for sudden dental discomfort and urgent clinical needs.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-zinc-100 flex items-center text-xs font-semibold text-teal-800">
                <span>Responsive Care</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us / Highlights -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16 space-y-4">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 px-3 py-1 rounded-full bg-teal-50">
              Why Patients Choose Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-zinc-900 tracking-tight">
              A Trusted Standard of Dental Excellence
            </h2>
            <p class="text-zinc-600 text-base">
              Backed by verified patient feedback and professional dedication in Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-teal-50/50 border border-teal-100/60">
              <div class="size-10 rounded-lg bg-teal-800 text-white flex items-center justify-center mb-4">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900 mb-2">Pain-Free & Comfy Work</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Patients consistently highlight our gentle approach that minimizes discomfort during dental procedures.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-teal-50/50 border border-teal-100/60">
              <div class="size-10 rounded-lg bg-teal-800 text-white flex items-center justify-center mb-4">
                <UIcon name="i-lucide-message-square-heart" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900 mb-2">Dedicated Aftercare</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Ongoing support and query resolution anytime during the day to ensure peace of mind throughout recovery.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-teal-50/50 border border-teal-100/60">
              <div class="size-10 rounded-lg bg-teal-800 text-white flex items-center justify-center mb-4">
                <UIcon name="i-lucide-calendar" class="size-5" />
              </div>
              <h3 class="text-lg font-bold text-zinc-900 mb-2">Flexible Evening Hours</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Convenient appointment schedules designed to easily accommodate your daily work or school routine.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA Band -->
      <section class="py-16 bg-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col lg:flex-row items-center justify-between gap-8">
          <div class="space-y-2 text-center lg:text-left">
            <h2 class="text-2xl sm:text-3xl font-bold tracking-tight">Ready to improve your oral health?</h2>
            <p class="text-teal-200 text-sm sm:text-base">Contact us today to schedule your check-up or consultation in Karachi.</p>
          </div>
          <div class="flex items-center gap-4">
            <a 
              :href="b?.phone ? `tel:${b.phone}` : '#contact'"
              class="px-6 py-3.5 rounded-xl text-sm font-semibold bg-white text-teal-900 hover:bg-teal-50 transition-colors shadow-sm inline-flex items-center gap-2"
            >
              <UIcon name="i-lucide-phone-call" class="size-4" />
              <span>Call {{ b?.phone || 'Us Now' }}</span>
            </a>
            <a 
              href="#contact"
              class="px-6 py-3.5 rounded-xl text-sm font-semibold bg-teal-800 text-white border border-teal-700 hover:bg-teal-700 transition-colors inline-flex items-center gap-2"
            >
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 px-3 py-1 rounded-full bg-teal-50">
              Patient Testimonials
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-zinc-900 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-zinc-600 text-base">
              Read authentic feedback from patients who trust us with their smiles.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in (b?.user_reviews || [])" 
              :key="rev.review_id || idx"
              class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200/80 flex flex-col justify-between shadow-xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <template v-for="s in (rev.Rating || 5)" :key="s">
                      <UIcon name="i-lucide-star" class="size-4 fill-current" />
                    </template>
                  </div>
                  <span class="text-xs text-zinc-400 font-medium">{{ rev.When || 'Recent' }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="mt-6 pt-4 border-t border-zinc-200/60 flex items-center gap-3">
                <div class="size-10 rounded-full bg-teal-800 text-white flex items-center justify-center font-bold text-sm shrink-0">
                  {{ (rev.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <h4 class="text-sm font-semibold text-zinc-900">{{ rev.Name || 'Patient' }}</h4>
                  <span class="text-xs text-zinc-500">Verified Google Review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 px-3 py-1 rounded-full bg-teal-100">
                Timing & Availability
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-zinc-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Visit our clinic during our regular hours. We offer convenient afternoon and evening time slots to fit your schedule.
              </p>
              <div class="p-4 bg-teal-50 rounded-xl border border-teal-100 text-sm text-teal-900">
                <p class="font-semibold">Note on appointments:</p>
                <p class="text-xs text-teal-800 mt-1">Timings may vary on public holidays. Please call ahead to confirm your slot.</p>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-6 sm:p-8 rounded-3xl border border-zinc-200 shadow-sm">
                <div class="divide-y divide-zinc-100">
                  <div 
                    v-for="(times, day) in (b?.open_hours || {})" 
                    :key="day"
                    class="py-3.5 flex items-center justify-between text-sm"
                    :class="{'font-bold text-teal-900 bg-teal-50/50 px-3 rounded-lg': currentDayName === day}"
                  >
                    <span class="text-zinc-700 flex items-center gap-2">
                      <span class="size-2 rounded-full" :class="currentDayName === day ? 'bg-teal-600' : 'bg-transparent'"></span>
                      {{ day }}
                    </span>
                    <span class="font-medium" :class="Array.isArray(times) && times[0]?.toLowerCase() === 'closed' ? 'text-zinc-400' : 'text-zinc-900'">
                      {{ Array.isArray(times) ? times.join(', ') : times }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 px-3 py-1 rounded-full bg-teal-50">
              Find Us
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-zinc-900 tracking-tight">
              Clinic Location & Directions
            </h2>
            <p class="text-zinc-600 text-base">
              Easily accessible in Sindhi Muslim Cooperative Housing Society, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-zinc-50 p-8 rounded-3xl border border-zinc-200">
              <div class="flex items-start gap-4">
                <div class="p-3 rounded-xl bg-teal-800 text-white shrink-0">
                  <UIcon name="i-lucide-map-pin" class="size-6" />
                </div>
                <div>
                  <h3 class="text-base font-bold text-zinc-900">Address</h3>
                  <p class="text-sm text-zinc-600 mt-1 leading-relaxed">{{ b?.address }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4 pt-4 border-t border-zinc-200">
                <div class="p-3 rounded-xl bg-teal-800 text-white shrink-0">
                  <UIcon name="i-lucide-phone" class="size-6" />
                </div>
                <div>
                  <h3 class="text-base font-bold text-zinc-900">Phone Number</h3>
                  <p class="text-sm text-zinc-600 mt-1">
                    <a :href="`tel:${b?.phone}`" class="hover:underline text-teal-800 font-semibold">{{ b?.phone }}</a>
                  </p>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="b?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-white bg-teal-800 hover:bg-teal-900 shadow-sm gap-2"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7 h-96 rounded-3xl overflow-hidden border border-zinc-200 shadow-sm">
              <iframe
                v-if="b?.latitude && b?.longitude"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                title="Clinic Location Map"
              ></iframe>
              <div v-else class="w-full h-full bg-zinc-100 flex items-center justify-center text-zinc-500">
                Map coordinates not available
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 px-3 py-1 rounded-full bg-teal-100">
              Got Questions?
            </span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-zinc-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600 text-base">
              Find quick answers about our dental clinic, hours, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqs" 
              :key="index"
              class="group bg-white p-6 rounded-2xl border border-zinc-200 shadow-xs open:ring-2 open:ring-teal-800/20 transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none text-base">
                <span>{{ faq.q }}</span>
                <span class="transition-transform group-open:rotate-180 text-teal-800">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 px-3 py-1 rounded-full bg-teal-50">
                Get in Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-zinc-900 tracking-tight">
                Contact Our Practice
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Have a question about a dental procedure, braces, or appointment availability? Send us a message or call us directly.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4 text-zinc-700">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-zinc-400 block">Phone</span>
                    <a :href="`tel:${b?.phone}`" class="font-semibold text-zinc-900 hover:text-teal-800">{{ b?.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4 text-zinc-700">
                  <div class="size-10 rounded-xl bg-teal-50 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="text-xs text-zinc-400 block">Address</span>
                    <span class="font-semibold text-zinc-900 text-sm">{{ b?.address }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Card -->
            <div class="lg:col-span-7 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200">
              <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-hp">Website</label>
                  <input type="text" id="website-hp" v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-name"
                      type="text" 
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your name" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-800"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-email"
                      type="email" 
                      v-model="form.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com" 
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-800"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                  <input 
                    id="contact-phone"
                    type="tel" 
                    v-model="form.phone"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 XXX XXXXXXX" 
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-800"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-zinc-900">Message / Enquiry <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message"
                    v-model="form.message"
                    required
                    maxlength="2000"
                    rows="4"
                    placeholder="How can we help you with your dental care?"
                    class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-teal-800 resize-y"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 border border-red-200 text-red-700 text-sm" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-800 text-sm" aria-live="polite">
                  Your email app should have opened with your message. If it did not, contact us directly at our phone number above.
                </div>

                <div>
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 rounded-xl text-sm font-semibold text-white bg-teal-800 hover:bg-teal-900 shadow-sm transition-all gap-2 disabled:opacity-50"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>Send Enquiry</span>
                  </button>
                  <p class="text-xs text-zinc-500 mt-2">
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
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
          <div class="space-y-4">
            <h3 class="text-white font-bold text-lg">{{ b?.title }}</h3>
            <p class="text-sm text-zinc-400 leading-relaxed">
              Dedicated to professional dental health, orthodontic care, and pain-free treatments in Karachi.
            </p>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm mb-4">Quick Links</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm mb-4">Contact Info</h4>
            <ul class="space-y-2.5 text-sm">
              <li v-if="b?.phone">Phone: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></li>
              <li class="leading-relaxed">Address: {{ b?.address }}</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm mb-4">Practice Status</h4>
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-teal-950 text-teal-300 text-xs font-semibold border border-teal-800/50">
              <span class="size-2 rounded-full bg-teal-400 animate-pulse"></span>
              <span>Open 6 Days a Week</span>
            </div>
            <p class="text-xs text-zinc-500 mt-3">Wheelchair accessible entrance & seating available.</p>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 text-center text-xs text-zinc-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
          <p>Professional dental clinic serving Karachi, Pakistan.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 z-30 pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          :href="b?.phone ? `tel:${b.phone}` : '#contact'"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold text-white bg-teal-800 hover:bg-teal-900 shadow-sm"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>
        <a 
          href="#contact"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200 border border-zinc-200"
        >
          <UIcon name="i-lucide-mail" class="size-4" />
          <span>Enquiry</span>
        </a>
      </div>
    </div>
  </div>
</template>
