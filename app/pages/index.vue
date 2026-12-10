<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive helper functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Embedded Fallback Business Data
const fallbackData = {
  longitude: -111.97935659999999,
  latitude: 33.5946879,
  title: "Susan L. Sandys",
  categories: ["Estate planning attorney", "Attorney"],
  category: "Estate planning attorney",
  address: "11811 N Tatum Blvd UNIT 3031, Phoenix, AZ 85028",
  open_hours: {
    Friday: ["7:30 AM–5 PM"],
    Monday: ["7:30 AM–5 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"],
    Thursday: ["7:30 AM–5 PM"],
    Tuesday: ["7:30 AM–5 PM"],
    Wednesday: ["7:30 AM–5 PM"]
  },
  phone: "(602) 996-4076",
  plus_code: "H2VC+V7 Phoenix, Arizona",
  review_count: 28,
  review_rating: 4.9,
  reviews_per_rating: { "1": 1, "2": 0, "3": 0, "4": 0, "5": 27 },
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=Q-cFZUlmIX9cx9L2JhpUgA&cb_client=search.gws-prod.grass&w=408&h=240&yaw=124.75054&pitch=0&thumbfov=100",
  timezone: "America/Phoenix",
  complete_address: {
    borough: "Paradise Valley Village",
    street: "11811 N Tatum Blvd UNIT 3031",
    city: "Phoenix",
    postal_code: "85028",
    state: "Arizona",
    country: "US"
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Michele Wathier",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUjCxFHukjX3O_Ety7XECXAPSmFUBjTU7Q8ntnhRLv7mUeAzxI=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I contacted Susan for my estate planning and I'm so happy I did. I was very anxious and stressed when I first started the process, but in the end Susan made it simple. She was not only efficient in drafting and finalizing the legal documents, but also made sure I was at ease during the entire process. She was always readily available and quick to respond to emails. She listened thoroughly, gave me great advice throughout, and answered all my questions with patience. Susan made this daunting process of estate planning very effortless and easy to understand. She gave me comprehensive instructions on what to do next after my trust was complete. Her assistant, Kate, was also outstanding. I had a very positive experience and would highly recommend Susan, not to mention she's a hoot!",
      When: "3 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURobDZPM0RREAE",
      published_at: "2023-03-19T23:43:02.962012Z"
    },
    {
      Name: "Betty Heim",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWOXLKU9QH2CV6x_zP3NOce7ENRIGmz41WgZTu4rSQXDbDjcJts=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "We were referred to Susan by a family member and are so glad we went. We liked Susan from the first few minutes of meeting her. While she is very knowledgeable,and does a fantastic job of imparting that knowledge to clients in a way that they can understand it. Susan is friendly and non-judgmental. Her personality puts you at ease with often times difficult topics. She is also very good about giving her clients food for thought when it comes to making difficult decisions without trying to sway your decision either way. Estate planning and management is one of those things that nobody wants to do, but everyone should. Susan helps to make this process as easy as possible. Thank you!",
      When: "11 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNRaThyX0xBEAE",
      published_at: "2015-06-24T15:37:20.919Z"
    },
    {
      Name: "Jennifer Domenico",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUyWcZ39L4ZCJnOxzps66wCQKqLhlynTqTnmq1Y2LnPv0itzuWF=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "We were referred to Susan by a friend that also used her estate planning services. My experience with her was excellent. She was prompt with responding to questions and very thorough going through each document. We did most of the work via email, which was very convenient, then met in person for signing. Susan is upbeat and pleasant, and again, very thorough making sure we understood everything contained in our documents. I will definitely recommend her to my friends and will utilize her for any future legal needs.",
      When: "11 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUN3clBqM2h3RRAB",
      published_at: "2015-10-19T15:05:54.983Z"
    },
    {
      Name: "Theresa Hoeft",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK5XwuUefegYXv-Viv5cHh318UuDLF2cGHrVKkr07ZXiqRUpg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "We did not know Susan prior to hiring her but the experience was absolutely wonderful. She is an excellent communicator and works very hard to keep everybody in the loop and on the same page. She is organized, professional, and an overall delightful person. She made everything easy to understand and answered all of our questions. She was easy to get a hold of and responded quickly to all emails and phone calls. I would highly recommend her for any of your legal needs.",
      When: "8 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNRN3JIZF9RRRAB",
      published_at: "2018-04-10T20:50:17.003Z"
    },
    {
      Name: "Susan Renner",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKIREtttwfiaST94VuKRkmbmYXZEeKpWqI2X4W_nlSVUiXbqg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I was referred to Sue by a couple of co-workers and she did not disappoint. She's easy to talk with, was very clear in what I needed to gather for our first meeting (which was minimal) and the turnaround of final docs was much quicker than I had anticipated. Sue also sends periodic emails to check on whether any changes have occurred that would warrant an additional meeting. One of her emails was spot on, in that there had been several changes in my life that warranted a meeting, but it hadn't occurred to me to reach out. Thanks Sue!",
      When: "7 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNvMEtmbXJBRRAB",
      published_at: "2019-02-01T11:44:39.939314Z"
    }
  ]
}

// Data Fetching with Fallback
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  return live.value || fallbackData
})

// Business computed attributes
const businessTitle = computed(() => cleanString(b.value?.title) || 'Susan L. Sandys')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Estate planning attorney')
const businessPhone = computed(() => cleanString(b.value?.phone) || '(602) 996-4076')
const cleanPhone = computed(() => businessPhone.value.replace(/[^0-9+]/g, ''))
const formattedAddress = computed(() => cleanString(b.value?.address) || '11811 N Tatum Blvd UNIT 3031, Phoenix, AZ 85028')
const cityState = computed(() => {
  const city = cleanString(b.value?.complete_address?.city) || 'Phoenix'
  const state = cleanString(b.value?.complete_address?.state) || 'Arizona'
  return `${city}, ${state}`
})

const rating = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 28)

// Enabled Attributes
const enabledAttributes = computed(() => {
  const groups = safeArray<{ id?: string; name?: string; options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  const list: string[] = []
  for (const group of groups) {
    const options = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    for (const opt of options) {
      if (opt?.enabled && opt?.name) {
        list.push(cleanString(opt.name))
      }
    }
  }
  return list
})

// Normalized Map coordinates
const mapCoords = computed(() => {
  const lat = safeNumber(b.value?.latitude)
  const lng = safeNumber(b.value?.longitude) ?? safeNumber((b.value as Record<string, unknown>)?.longtitude)
  if (lat !== null && lng !== null) {
    return { lat, lng }
  }
  return { lat: 33.5946879, lng: -111.9793566 }
})

const mapsDirectionsUrl = computed(() => {
  const rawLink = cleanString(b.value?.link)
  if (rawLink && (rawLink.startsWith('http://') || rawLink.startsWith('https://'))) {
    return rawLink
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${mapCoords.value.lat},${mapCoords.value.lng}`
})

// Opening hours calculation
const hoursList = computed(() => {
  const rawHours = (b.value?.open_hours || {}) as Record<string, string[]>
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  
  return daysOrder.map((day) => {
    const ranges = safeArray<string>(rawHours[day])
    const timeStr = ranges.length > 0 ? ranges.map(r => cleanString(r)).join(', ') : 'Closed'
    return {
      day,
      time: timeStr || 'Closed',
      isClosed: !timeStr || timeStr.toLowerCase().includes('closed')
    }
  })
})

const currentDayIndex = ref<number | null>(null)

onMounted(() => {
  // 0 is Sunday, 1 is Monday, etc.
  const jsDay = new Date().getDay()
  // Shift so Monday is index 0
  const shiftedIndex = jsDay === 0 ? 6 : jsDay - 1
  currentDayIndex.value = shiftedIndex
  
  window.addEventListener('keydown', handleKeydown)
})

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleKeydown)
})

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    isMobileMenuOpen.value = false
  }
}

// Reviews processing
const reviewsList = computed(() => {
  const primary = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  const extended = safeArray<Record<string, unknown>>(b.value?.user_reviews_extended)
  const combined = [...primary, ...extended]
  const seen = new Set<string>()
  const result = []

  for (const rev of combined) {
    const id = cleanString(rev?.review_id) || cleanString(rev?.Name) + cleanString(rev?.published_at)
    if (!id || seen.has(id)) continue
    seen.add(id)

    const desc = cleanString(rev?.text_original) || cleanString(rev?.text_translated) || cleanString(rev?.Description)
    if (!desc) continue

    const name = cleanString(rev?.Name) || 'Valued Client'
    const profilePic = cleanString(rev?.ProfilePicture)
    const ratingVal = safeNumber(rev?.Rating) || safeNumber(rev?.rating_float) || 5
    const whenStr = cleanString(rev?.When) || 'Client review'

    result.push({
      id,
      name,
      profilePic,
      rating: ratingVal,
      text: desc,
      when: whenStr,
      initial: name.charAt(0).toUpperCase()
    })

    if (result.length >= 6) break
  }

  return result
})

// Expanded review text toggle
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReview(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Mobile Menu State
const isMobileMenuOpen = ref(false)

// Image error handling helper
const brokenImages = ref<Record<string, boolean>>({})
function handleImageError(key: string) {
  brokenImages.value[key] = true
}

// Stock Imagery for legal context (fallback compliant)
const heroImage = "https://images.unsplash.com/photo-1450133064473-71024230f91b?auto=format&fit=crop&w=1200&q=80"
const officeImage = "https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=1000&q=80"
const consultationImage = "https://images.unsplash.com/photo-1521791136064-7986c2920216?auto=format&fit=crop&w=1000&q=80"

// Contact Form State & Mailto Handler
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedbackMessage = ref('')

function validateForm() {
  const errors: Record<string, string> = {}
  
  const nameClean = cleanString(form.value.name)
  if (!nameClean) {
    errors.name = 'Please enter your full name.'
  } else if (nameClean.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  const emailClean = cleanString(form.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailClean) {
    errors.email = 'Please enter your email address.'
  } else if (!emailRegex.test(emailClean)) {
    errors.email = 'Please enter a valid email address.'
  } else if (emailClean.length > 254) {
    errors.email = 'Email address is too long.'
  }

  const phoneClean = cleanString(form.value.phone)
  if (phoneClean.length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  const msgClean = cleanString(form.value.message)
  if (!msgClean) {
    errors.message = 'Please enter a message describing your inquiry.'
  } else if (msgClean.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  formStatus.value = 'sending'
  formFeedbackMessage.value = ''

  // Honeypot spam check
  if (cleanString(form.value.website) !== '') {
    // Silently handle spam bot
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Thank you for your message. Your email application should have opened.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the errors in the form above before submitting.'
    return
  }

  const name = cleanString(form.value.name)
  const email = cleanString(form.value.email)
  const phone = cleanString(form.value.phone)
  const message = cleanString(form.value.message)

  const subject = `Estate Planning Inquiry from ${name} via Website`
  let body = `Name: ${name}\nEmail: ${email}\n`
  if (phone) {
    body += `Phone: ${phone}\n`
  }
  body += `\nMessage:\n${message}\n`

  const mailtoUrl = `mailto:?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application has been prompted to send this message. If it did not open automatically, please contact us directly by phone at ${businessPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to open your email client automatically. Please send your email directly to us or call ${businessPhone.value}.`
  }
}

// FAQ Items (Data-backed)
const faqList = [
  {
    q: "What estate planning services does Susan L. Sandys provide?",
    a: "Susan L. Sandys provides comprehensive estate planning solutions including wills, revocable and irrevocable trusts, powers of attorney, healthcare directives, trust administration, and document updates tailored to your specific family needs."
  },
  {
    q: "What should I expect during my initial estate planning consultation?",
    a: "Susan guides you through an approachable, step-by-step process. Before your first meeting, you will receive clear instructions on what simple information to gather. During the meeting, Susan explains legal concepts clearly without complex jargon so you feel relaxed and fully informed."
  },
  {
    q: "Where is the office located and are facilities wheelchair accessible?",
    a: "The office is conveniently located at 11811 N Tatum Blvd UNIT 3031, Phoenix, AZ 85028 in Paradise Valley Village. Our facilities feature a wheelchair accessible entrance, parking lot, and restroom."
  },
  {
    q: "What are your office operating hours?",
    a: "Our office is open Monday through Friday from 7:30 AM to 5:00 PM. We are closed on Saturdays and Sundays."
  },
  {
    q: "Can estate planning documents be reviewed or updated remotely?",
    a: "Yes! Much of the preliminary coordination and document drafting can be handled conveniently via email and phone consultations, followed by an in-person meeting for final document signing."
  },
  {
    q: "How do I schedule a consultation or get started?",
    a: "You can get started by calling our Phoenix office directly at (602) 996-4076 or by sending an inquiry through the contact form on this page."
  }
]

// SEO Setup
useSeoMeta({
  title: 'Susan L. Sandys | Estate Planning Attorney in Phoenix, AZ',
  description: 'Experienced estate planning attorney in Phoenix, AZ specializing in wills, trusts, and estate administration. Rated 4.9/5 stars based on 28 client reviews.',
  ogTitle: 'Susan L. Sandys | Estate Planning Attorney in Phoenix, AZ',
  ogDescription: 'Trusted, compassionate estate planning attorney in Phoenix, AZ. Helping individuals and families protect assets with wills, trusts, and healthcare directives.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Susan L. Sandys | Estate Planning Attorney in Phoenix, AZ',
  twitterDescription: 'Trusted, compassionate estate planning attorney in Phoenix, AZ. Helping individuals and families protect assets with wills, trusts, and healthcare directives.'
})

// Mandatory Open Graph Image Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: 'Susan L. Sandys',
    address: {
      streetAddress: '11811 N Tatum Blvd UNIT 3031',
      addressLocality: 'Phoenix',
      addressRegion: 'AZ',
      postalCode: '85028',
      addressCountry: 'US'
    },
    geo: {
      latitude: 33.5946879,
      longitude: -111.9793566
    },
    telephone: '(602) 996-4076',
    aggregateRating: {
      ratingValue: 4.9,
      reviewCount: 28
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-200"
    style="--brand: #1e3a5f; --brand-dark: #12243e; --brand-soft: #f0f4f8; --brand-ink: #1e3a5f;"
  >
    <!-- Skip to content link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-slate-900 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Business Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 rounded-md p-1">
          <div class="size-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif text-xl font-bold shadow-xs">
            S
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-xl font-bold tracking-tight text-slate-900 group-hover:text-(--brand) transition-colors">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wide uppercase">
              {{ businessCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Practice Areas</a>
          <a href="#why-us" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors focus:outline-hidden focus:text-(--brand)">FAQ</a>
        </nav>

        <!-- Desktop Action Button -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            :href="`tel:${cleanPhone}`" 
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ businessPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle Navigation Menu"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div 
        id="mobile-navigation" 
        v-show="isMobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="isMobileMenuOpen = false"
        >About</a>
        <a 
          href="#services" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="isMobileMenuOpen = false"
        >Practice Areas</a>
        <a 
          href="#why-us" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="isMobileMenuOpen = false"
        >Why Choose Us</a>
        <a 
          href="#reviews" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="isMobileMenuOpen = false"
        >Reviews</a>
        <a 
          href="#hours" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="isMobileMenuOpen = false"
        >Hours</a>
        <a 
          href="#location" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="isMobileMenuOpen = false"
        >Location</a>
        <a 
          href="#faq" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="isMobileMenuOpen = false"
        >FAQ</a>
        <a 
          href="#contact" 
          class="block px-3 py-2 rounded-md text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="isMobileMenuOpen = false"
        >Contact</a>

        <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
          <a 
            :href="`tel:${cleanPhone}`" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-lg bg-(--brand) text-white font-medium text-sm"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative py-16 lg:py-24 bg-gradient-to-b from-slate-100 via-slate-50 to-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-amber-50 border border-amber-200/80 text-amber-900 text-xs font-semibold">
                <div class="flex text-amber-500">
                  <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                  <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                </div>
                <span>{{ rating }} / 5.0 Rating</span>
                <span class="text-amber-400">•</span>
                <span>{{ reviewCount }} Client Reviews</span>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold text-slate-900 tracking-tight text-balance leading-tight">
                Compassionate & Clear Estate Planning in {{ cityState }}
              </h1>

              <!-- Subheading -->
              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Protecting your legacy and securing your family's future through thoughtful wills, trusts, and personalized legal guidance that makes complex decisions effortless.
              </p>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Request a Consultation</span>
                </a>

                <a 
                  :href="`tel:${cleanPhone}`" 
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-xl bg-white hover:bg-slate-50 border border-slate-300 text-slate-800 font-semibold text-base transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>

              <!-- Key Badges / Highlights -->
              <div class="pt-6 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-sm text-slate-600">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                  <span>Wills & Trusts Expert</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                  <span>Clear, No-Jargon Process</span>
                </div>
                <div class="flex items-center gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                  <span>Wheelchair Accessible</span>
                </div>
              </div>
            </div>

            <!-- Right Hero Image Graphic -->
            <div class="lg:col-span-5 relative">
              <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-slate-200/80 bg-slate-900 group">
                <img 
                  :src="heroImage" 
                  alt="Professional legal consultation documents and fountain pen" 
                  width="1200"
                  height="800"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  class="w-full h-[400px] sm:h-[480px] object-cover opacity-90 transition-transform duration-700 group-hover:scale-105"
                  @error="handleImageError('hero')"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-slate-950/20 to-transparent"></div>
                
                <div class="absolute bottom-6 left-6 right-6 p-6 rounded-xl bg-white/95 backdrop-blur-md shadow-lg border border-white/20">
                  <div class="flex items-start gap-4">
                    <div class="p-2.5 rounded-lg bg-amber-50 text-amber-700 shrink-0">
                      <UIcon name="i-lucide-shield-check" class="size-6" />
                    </div>
                    <div>
                      <h3 class="font-serif font-bold text-slate-900 text-base">Trusted Local Practice</h3>
                      <p class="text-xs text-slate-600 mt-0.5">
                        Located at {{ formattedAddress }} in Paradise Valley Village.
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-(--brand) text-white py-8 shadow-inner">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-white/5 backdrop-blur-xs border border-white/10">
              <div class="text-3xl font-serif font-bold text-amber-300">4.9 ★</div>
              <div class="text-xs text-slate-200 mt-1 uppercase tracking-wider font-medium">Google Rating</div>
            </div>
            
            <div class="p-4 rounded-xl bg-white/5 backdrop-blur-xs border border-white/10">
              <div class="text-3xl font-serif font-bold text-white">28+</div>
              <div class="text-xs text-slate-200 mt-1 uppercase tracking-wider font-medium">5-Star Client Reviews</div>
            </div>

            <div class="p-4 rounded-xl bg-white/5 backdrop-blur-xs border border-white/10">
              <div class="text-3xl font-serif font-bold text-white">Mon–Fri</div>
              <div class="text-xs text-slate-200 mt-1 uppercase tracking-wider font-medium">7:30 AM – 5:00 PM</div>
            </div>

            <div class="p-4 rounded-xl bg-white/5 backdrop-blur-xs border border-white/10">
              <div class="text-3xl font-serif font-bold text-white">100%</div>
              <div class="text-xs text-slate-200 mt-1 uppercase tracking-wider font-medium">Wheelchair Accessible</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 relative">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-slate-200">
                <img 
                  :src="consultationImage" 
                  alt="Estate planning attorney holding meeting with clients"
                  width="1000"
                  height="750"
                  decoding="async"
                  loading="lazy"
                  class="w-full h-[420px] object-cover"
                  @error="handleImageError('about')"
                />
              </div>
            </div>

            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-(--brand) text-xs font-semibold uppercase tracking-wider">
                About The Practice
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Estate Planning Made Understandable, Accessible, and Stress-Free
              </h2>

              <p class="text-slate-600 leading-relaxed text-base">
                Preparing for the future is one of the most important decisions you will ever make for your family, yet many people find the process intimidating or confusing. Susan L. Sandys provides thoughtful, practical estate planning tailored to your exact wishes.
              </p>

              <p class="text-slate-600 leading-relaxed text-base">
                Reviewers consistently praise Susan's friendly, non-judgmental approach and her ability to break down legal concepts into simple, actionable language. Whether drafting a new trust, updating existing legal documents, or organizing powers of attorney, Susan ensures you feel comfortable and completely supported at every step.
              </p>

              <!-- Accessibility Attributes -->
              <div v-if="enabledAttributes.length > 0" class="pt-4 border-t border-slate-100">
                <h3 class="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Office Accessibility Features</h3>
                <div class="flex flex-wrap gap-2">
                  <span 
                    v-for="(attr, idx) in enabledAttributes" 
                    :key="idx"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-emerald-50 text-emerald-800 text-xs font-medium border border-emerald-200"
                  >
                    <UIcon name="i-lucide-check" class="size-3.5 text-emerald-600" />
                    {{ attr }}
                  </span>
                </div>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- PRACTICE AREAS / SERVICES SECTION -->
      <section id="services" class="py-20 bg-slate-50 border-y border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-white text-(--brand) text-xs font-semibold uppercase tracking-wider border border-slate-200">
              Legal Services
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Comprehensive Estate Planning Solutions
            </h2>
            <p class="text-slate-600 text-base">
              Customized legal services focused exclusively on protecting your assets, ensuring your healthcare wishes are honored, and preserving your family legacy.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <!-- Card 1 -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-slate-100 text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-file-text" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Revocable Living Trusts</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Avoid costly and lengthy probate court proceedings while maintaining complete control over your assets during your lifetime and ensuring seamless transfer to loved ones.
              </p>
            </div>

            <!-- Card 2 -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-slate-100 text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-scroll" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Wills & Testaments</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Clearly declare your final wishes, appoint trusted guardians for minor children, and designate beneficiaries for personal property with legally sound documentation.
              </p>
            </div>

            <!-- Card 3 -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-slate-100 text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-shield-alert" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Powers of Attorney</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Designate trusted representatives to manage financial affairs and medical decisions should you ever become temporarily or permanently incapacitated.
              </p>
            </div>

            <!-- Card 4 -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-slate-100 text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Healthcare Directives</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Ensure your medical treatment preferences and end-of-life decisions are clearly documented so your family isn't burdened with guessing during stressful moments.
              </p>
            </div>

            <!-- Card 5 -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-slate-100 text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-refresh-cw" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Document Reviews & Updates</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Life changes such as marriage, divorce, births, or moving require your trust and estate documents to be reviewed and modified to stay effective under Arizona law.
              </p>
            </div>

            <!-- Card 6 -->
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-slate-100 text-(--brand) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-help-circle" class="size-6" />
              </div>
              <h3 class="font-serif text-xl font-bold text-slate-900">Trust Funding Guidance</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Receive comprehensive instructions on how to properly transfer real estate, accounts, and assets into your completed trust to ensure full legal protection.
              </p>
            </div>

          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-us" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-50 text-amber-800 text-xs font-semibold uppercase tracking-wider">
                Why Clients Recommend Susan
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                An Approach Built on Patience, Knowledge, and Empathy
              </h2>

              <p class="text-slate-600 leading-relaxed">
                Clients regularly highlight that working with Susan eliminates the anxiety usually associated with legal planning. Here is what sets her practice apart:
              </p>

              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-emerald-100 text-emerald-700 shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Clear & Plain Communication</h4>
                    <p class="text-xs text-slate-600 mt-0.5">Translates complex legal terminology into language that is simple to understand.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-emerald-100 text-emerald-700 shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Non-Judgmental Guidance</h4>
                    <p class="text-xs text-slate-600 mt-0.5">Puts you at ease during discussions of sensitive topics without pushing decisions.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-emerald-100 text-emerald-700 shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Prompt & Responsive Service</h4>
                    <p class="text-xs text-slate-600 mt-0.5">Quick to reply to emails and calls, keeping clients fully informed throughout.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-1 rounded-full bg-emerald-100 text-emerald-700 shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900 text-sm">Convenient Workflow</h4>
                    <p class="text-xs text-slate-600 mt-0.5">Efficient remote document preparation with smooth in-person signing meetings.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Image representation -->
            <div class="lg:col-span-7">
              <div class="relative rounded-2xl overflow-hidden shadow-lg border border-slate-200">
                <img 
                  :src="officeImage" 
                  alt="Phoenix legal office exterior and surroundings"
                  width="1000"
                  height="600"
                  decoding="async"
                  loading="lazy"
                  class="w-full h-[400px] object-cover"
                  @error="handleImageError('why_us')"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-slate-900/60 to-transparent flex items-end p-8">
                  <div class="text-white space-y-1">
                    <div class="text-2xl font-serif font-bold">Paradise Valley Village Office</div>
                    <p class="text-sm text-slate-200">Serving Phoenix and surrounding Arizona communities with distinction.</p>
                  </div>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-16 bg-gradient-to-r from-slate-900 via-(--brand) to-slate-900 text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-balance">
            Ready to Protect What Matters Most to You and Your Family?
          </h2>
          <p class="text-slate-200 text-base max-w-2xl mx-auto text-pretty">
            Take the stress out of estate planning. Reach out today for straightforward advice and comprehensive legal documentation.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              href="#contact" 
              class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-white text-slate-900 hover:bg-slate-100 font-bold text-base shadow-md transition-all"
            >
              Get Started Now
            </a>
            <a 
              :href="`tel:${cleanPhone}`" 
              class="w-full sm:w-auto px-8 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 text-white font-medium text-base border border-white/20 transition-all"
            >
              Call {{ businessPhone }}
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-white text-(--brand) text-xs font-semibold uppercase tracking-wider border border-slate-200">
              Client Feedback
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Selected Client Reviews
            </h2>
            <div class="flex items-center justify-center gap-3 text-amber-500">
              <div class="flex">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-slate-700 font-bold text-sm">{{ rating }} out of 5.0</span>
              <span class="text-slate-400">({{ reviewCount }} total reviews)</span>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div v-if="reviewsList.length > 0" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="rev in reviewsList" 
              :key="rev.id"
              class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <!-- Stars & Rating -->
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ rev.when }}</span>
                </div>

                <!-- Review Text -->
                <div class="text-sm text-slate-700 leading-relaxed">
                  <p :class="{'line-clamp-4': !expandedReviews[rev.id]}">
                    "{{ rev.text }}"
                  </p>
                  <button 
                    v-if="rev.text.length > 200" 
                    type="button"
                    class="mt-2 text-xs font-semibold text-(--brand) hover:underline focus:outline-hidden"
                    @click="toggleReview(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <!-- Author Info -->
              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <img 
                  v-if="rev.profilePic && !brokenImages[rev.id]"
                  :src="rev.profilePic" 
                  :alt="`Profile photo of ${rev.name}`"
                  width="40"
                  height="40"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="size-10 rounded-full object-cover border border-slate-200"
                  @error="handleImageError(rev.id)"
                />
                <div v-else class="size-10 rounded-full bg-slate-200 text-slate-700 font-bold text-sm flex items-center justify-center">
                  {{ rev.initial }}
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">{{ rev.name }}</div>
                  <div class="text-xs text-slate-500">Verified Client Review</div>
                </div>
              </div>

            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-4 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-(--brand) text-xs font-semibold uppercase tracking-wider">
              Schedule & Availability
            </div>
            <h2 class="font-serif text-3xl font-bold text-slate-900">Office Opening Hours</h2>
            <p class="text-sm text-slate-600">Hours indicated in Mountain Standard Time (Phoenix, AZ)</p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-slate-200">
              <div 
                v-for="(item, idx) in hoursList" 
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between text-sm transition-colors"
                :class="{
                  'bg-amber-50/70 font-semibold text-slate-900': currentDayIndex === idx,
                  'text-slate-700': currentDayIndex !== idx
                }"
              >
                <div class="flex items-center gap-3">
                  <span class="font-medium w-28">{{ item.day }}</span>
                  <span v-if="currentDayIndex === idx" class="px-2 py-0.5 rounded text-[10px] font-bold uppercase tracking-wider bg-amber-200 text-amber-900">
                    Today
                  </span>
                </div>
                <div :class="item.isClosed ? 'text-slate-400 font-normal' : 'text-slate-900 font-semibold'">
                  {{ item.time }}
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-20 bg-slate-50 border-t border-slate-200 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-white text-(--brand) text-xs font-semibold uppercase tracking-wider border border-slate-200">
                Office Location
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Visit Our Phoenix Office
              </h2>

              <div class="space-y-4 text-sm text-slate-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-slate-900">Address</div>
                    <div class="mt-0.5">{{ formattedAddress }}</div>
                    <div class="text-xs text-slate-500 mt-0.5">Paradise Valley Village</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-slate-900">Telephone</div>
                    <a :href="`tel:${cleanPhone}`" class="text-(--brand) hover:underline mt-0.5 inline-block font-medium">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-accessibility" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-slate-900">Accessibility</div>
                    <div class="text-xs text-slate-600 mt-0.5">Wheelchair accessible entrance, parking lot, and restroom.</div>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a 
                  :href="mapsDirectionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-xs transition-all"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Driving Directions</span>
                </a>
              </div>
            </div>

            <!-- Map iFrame -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-300 h-[400px] relative bg-slate-200">
                <iframe 
                  title="Google Maps Location of Susan L. Sandys Office"
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  loading="lazy" 
                  allowfullscreen 
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${mapCoords.lat},${mapCoords.lng}&z=15&output=embed`"
                ></iframe>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-(--brand) text-xs font-semibold uppercase tracking-wider">
              Common Questions
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-sm">
              Clear answers to help you prepare for your estate planning consultation.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx"
              class="group bg-slate-50 p-6 rounded-2xl border border-slate-200 transition-all cursor-pointer"
            >
              <summary class="font-serif font-bold text-slate-900 text-lg flex items-center justify-between list-none">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform group-open:rotate-180 shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 bg-slate-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Left Info Panel -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-white/10 text-amber-300 text-xs font-semibold uppercase tracking-wider border border-white/10">
                  Get In Touch
                </div>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white tracking-tight">
                  Start Your Estate Plan Today
                </h2>
                <p class="text-slate-300 text-sm leading-relaxed">
                  Have questions or ready to schedule your consultation? Fill out the inquiry form or contact our office directly by telephone.
                </p>
              </div>

              <div class="space-y-6 text-sm text-slate-200">
                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 uppercase font-semibold">Call Directly</div>
                    <a :href="`tel:${cleanPhone}`" class="text-lg font-bold text-white hover:text-amber-300">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 uppercase font-semibold">Office Address</div>
                    <div class="text-sm font-medium text-white">{{ formattedAddress }}</div>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-400 uppercase font-semibold">Working Hours</div>
                    <div class="text-sm font-medium text-white">Monday – Friday: 7:30 AM – 5:00 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-white text-slate-900 p-8 rounded-2xl shadow-xl">
                <h3 class="font-serif text-2xl font-bold text-slate-900 mb-2">Send an Inquiry</h3>
                <p class="text-sm text-slate-600 mb-6">
                  Fill out the details below. This form prepares your email client with your inquiry ready to send.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  <!-- Honeypot Field (Spam protection) -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website-field">Leave this empty</label>
                    <input 
                      id="website-field" 
                      type="text" 
                      v-model="form.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="form-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="form-name" 
                      type="text" 
                      v-model="form.name"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Jane Doe"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid sm:grid-cols-2 gap-4">
                    <div>
                      <label for="form-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input 
                        id="form-email" 
                        type="email" 
                        v-model="form.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="jane@example.com"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      />
                      <p v-if="formErrors.email" id="email-error" class="text-xs text-red-600 mt-1 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="form-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input 
                        id="form-phone" 
                        type="tel" 
                        v-model="form.phone"
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="(602) 000-0000"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                        :aria-invalid="!!formErrors.phone"
                        :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                      />
                      <p v-if="formErrors.phone" id="phone-error" class="text-xs text-red-600 mt-1 font-medium">
                        {{ formErrors.phone }}
                      </p>
                    </div>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="form-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1">
                      Your Message <span class="text-red-500">*</span>
                    </label>
                    <textarea 
                      id="form-message" 
                      rows="4" 
                      v-model="form.message"
                      required
                      maxlength="2000"
                      placeholder="Briefly describe how we can assist you with your estate planning..."
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent text-sm"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Honest Notice & Submit -->
                  <div class="pt-2 space-y-3">
                    <p class="text-xs text-slate-500">
                      This form opens your email app with your message ready to send.
                    </p>

                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full min-h-[44px] px-6 py-3.5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 disabled:opacity-50"
                    >
                      <span v-if="formStatus === 'sending'">Preparing Email...</span>
                      <span v-else>Prepare & Send Email</span>
                    </button>
                  </div>

                  <!-- Accessible Status Feedback -->
                  <div 
                    v-if="formFeedbackMessage" 
                    aria-live="polite" 
                    class="p-4 rounded-lg text-xs leading-relaxed"
                    :class="{
                      'bg-emerald-50 text-emerald-900 border border-emerald-200': formStatus === 'success',
                      'bg-red-50 text-red-900 border border-red-200': formStatus === 'error'
                    }"
                  >
                    {{ formFeedbackMessage }}
                  </div>
                </form>

              </div>
            </div>

          </div>

        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-6 pb-8 border-b border-slate-800">
          <div>
            <div class="font-serif text-xl font-bold text-white">{{ businessTitle }}</div>
            <div class="text-xs text-slate-500 mt-1">{{ businessCategory }} in {{ formattedAddress }}</div>
          </div>

          <div class="flex flex-wrap gap-6 text-sm">
            <a href="#about" class="hover:text-white transition-colors">About</a>
            <a href="#services" class="hover:text-white transition-colors">Practice Areas</a>
            <a href="#reviews" class="hover:text-white transition-colors">Reviews</a>
            <a href="#hours" class="hover:text-white transition-colors">Hours</a>
            <a href="#location" class="hover:text-white transition-colors">Location</a>
            <a href="#contact" class="hover:text-white transition-colors">Contact</a>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
          </div>
          <div>
            Telephone: <a :href="`tel:${cleanPhone}`" class="hover:underline text-slate-400">{{ businessPhone }}</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a 
        :href="`tel:${cleanPhone}`" 
        class="flex-1 inline-flex items-center justify-center gap-2 min-h-[44px] px-4 py-2.5 rounded-lg bg-(--brand) text-white font-bold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>

      <a 
        :href="mapsDirectionsUrl" 
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 min-h-[44px] px-4 py-2.5 rounded-lg bg-slate-100 text-slate-800 font-bold text-sm border border-slate-300"
      >
        <UIcon name="i-lucide-navigation" class="size-4 text-(--brand)" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>
