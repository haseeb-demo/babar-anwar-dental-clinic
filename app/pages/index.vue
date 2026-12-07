<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

// Data Fetching
const { data: rawData } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => rawData.value || {})

// SEO & Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const siteTitle = computed(() => `${b.value?.title || 'Dental Clinic'} | Medical Clinic in Karachi`)
useSeoMeta({
  title: siteTitle.value,
  description: `Providing dental care services in Sector 36 E, Landhi Town, Karachi. Open Monday to Saturday. Contact us at ${b.value?.phone || ''} to book an appointment.`,
  ogTitle: siteTitle.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// UI State
const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim() : ''
}

// Contact Logic
function submitForm() {
  if (!contactForm.value.name || !contactForm.value.email || !contactForm.value.message) return
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + contactForm.value.name)}&body=${encodeURIComponent(`Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone}\nMessage: ${contactForm.value.message}`)}`
  
  window.location.href = mailto
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #0891b2; --brand-dark: #075985; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#top" class="text-xl font-bold text-slate-900">{{ b?.title }}</a>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#hours" class="hover:text-(--brand)">Hours</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${b?.phone}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-5 py-2">Call Now</UButton>
      </nav>
    </header>

    <main id="top">
      <section id="hero" class="relative py-20 px-4 text-center bg-(--brand-soft)">
        <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 mb-6 text-balance">{{ b?.title }}</h1>
        <p class="text-lg text-slate-600 mb-8 max-w-2xl mx-auto">Providing professional dental care services in the heart of Landhi Town, Karachi.</p>
        <div class="flex flex-wrap gap-4 justify-center">
          <UButton href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-md shadow-md">Book Appointment</UButton>
          <UButton :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`" target="_blank" variant="outline" class="border-(--brand) text-(--brand) px-8 py-3 rounded-md">Get Directions</UButton>
        </div>
      </section>

      <section id="about" class="max-w-7xl mx-auto py-16 px-4">
        <h2 class="text-3xl font-bold mb-6 text-center">About Our Clinic</h2>
        <p class="text-center text-slate-600 max-w-3xl mx-auto">Babar Anwar Dental Clinic offers specialized dental treatments. We are committed to providing quality medical care to our community in Karachi.</p>
      </section>

      <section id="hours" class="max-w-7xl mx-auto py-16 px-4">
        <h2 class="text-3xl font-bold mb-10 text-center">Opening Hours</h2>
        <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4 max-w-4xl mx-auto">
          <div v-for="(hours, day) in b?.open_hours" :key="day" class="p-4 bg-slate-50 rounded-lg border border-slate-100 flex justify-between">
            <span class="font-semibold">{{ day }}</span>
            <span class="text-(--brand-ink)">{{ hours.join(', ') }}</span>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto py-16 px-4">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3 text-slate-600"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
              <p class="flex items-center gap-3 text-slate-600"><UIcon name="i-lucide-map-pin" /> {{ b?.complete_address?.borough }}, {{ b?.complete_address?.city }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-slate-50 p-6 rounded-xl border border-slate-100">
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="contactForm.name" required class="w-full p-2 border border-slate-300 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="contactForm.email" type="email" required class="w-full p-2 border border-slate-300 rounded-md" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="contactForm.message" required rows="4" class="w-full p-2 border border-slate-300 rounded-md"></textarea>
              </div>
              <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
              <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-md font-semibold">Prepare Email</button>
            </div>
            <p v-if="formStatus === 'success'" class="mt-4 text-sm text-(--brand-ink)">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-white py-12 mt-10">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="font-bold text-lg mb-2">{{ b?.title }}</p>
        <p class="text-slate-400 text-sm">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 w-full bg-white border-t border-slate-200 flex p-2 gap-2 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center bg-(--brand) text-white">Call</UButton>
      <UButton :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || '')}`" class="flex-1 justify-center bg-slate-800 text-white">Map</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
