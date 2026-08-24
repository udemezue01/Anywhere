<script setup>
import { ref } from 'vue'

const isMobileMenuOpen = ref(false)
</script>

<template>
  <header class="sticky top-0 z-50 bg-slate-50/90 backdrop-blur-md border-b border-slate-200/80 text-slate-600 font-sans transition-all duration-200">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-20">
        
        <!-- Brand / Logo -->
        <NuxtLink to="/" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-blue-600 flex items-center justify-center text-white shadow-md group-hover:bg-slate-900 transition-colors duration-300">
            <!-- Globe / Cross-Border Finance Icon -->
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 21a9 9 0 100-18 9 9 0 000 18z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M3.6 9h16.8M3.6 15h16.8" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M11.5 3a17 17 0 000 18M12.5 3a17 17 0 010 18" />
            </svg>
          </div>
          <!-- Brand Title -->
          <span class="text-2xl font-heading font-black text-slate-950 tracking-tight">Anywhere</span>
        </NuxtLink>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center space-x-8 text-sm font-sans font-semibold">
          <NuxtLink 
            to="/usd-euro" 
            class="text-slate-700 hover:text-blue-600 transition-colors flex items-center gap-1.5"
          >
            USD & Euro
          </NuxtLink>
          <NuxtLink 
            to="/stablecoins" 
            class="text-slate-700 hover:text-blue-600 transition-colors"
          >
            Stablecoins
          </NuxtLink>
          <NuxtLink 
            to="/yield" 
            class="text-slate-700 hover:text-blue-600 transition-colors flex items-center gap-1.5"
          >
            Savings
            <span class="px-2 py-0.5 text-[10px] bg-emerald-100 text-emerald-800 rounded-full font-heading font-bold uppercase tracking-wider">Earn 4.2%</span>
          </NuxtLink>
          <NuxtLink 
            to="/rates" 
            class="text-slate-700 hover:text-blue-600 transition-colors"
          >
            Exchange Rates
          </NuxtLink>
        </nav>

        <!-- Action Buttons -->
        <div class="hidden md:flex items-center gap-3 font-sans">
          <NuxtLink 
            to="/auth/login" 
            class="text-sm font-semibold text-slate-700 hover:text-blue-600 px-4 py-2.5 transition-colors"
          >
            Sign In
          </NuxtLink>
          <NuxtLink 
            to="/auth/register" 
            class="inline-flex items-center gap-2 bg-slate-950 hover:bg-blue-600 text-white font-semibold text-sm px-5 py-2.5 rounded-xl shadow-md hover:shadow-blue-600/20 transition-all duration-200"
          >
            Get Started
            <svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" class="w-4 h-4" viewBox="0 0 24 24">
              <path d="M5 12h14M12 5l7 7-7 7"></path>
            </svg>
          </NuxtLink>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <div class="flex md:hidden items-center">
          <button 
            @click="isMobileMenuOpen = !isMobileMenuOpen"
            type="button" 
            class="p-2 rounded-xl text-slate-700 hover:bg-slate-200/60 focus:outline-none"
            aria-label="Toggle menu"
          >
            <svg v-if="!isMobileMenuOpen" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5" />
            </svg>
            <svg v-else xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

      </div>
    </div>

    <!-- Mobile Dropdown Navigation -->
    <div 
      v-show="isMobileMenuOpen" 
      class="md:hidden border-t border-slate-200/80 bg-slate-50 px-4 pt-3 pb-6 space-y-3 shadow-lg font-sans"
    >
      <NuxtLink 
        to="/usd-euro" 
        class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-200/50"
      >
        USD & Euro Account 💵
      </NuxtLink>
      <NuxtLink 
        to="/stablecoins" 
        class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-200/50"
      >
        Stablecoins 🪙
      </NuxtLink>
      <NuxtLink 
        to="/yield" 
        class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-200/50"
      >
        Earn Yield 📈
      </NuxtLink>
      <NuxtLink 
        to="/rates" 
        class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-slate-200/50"
      >
        Live Exchange Rates
      </NuxtLink>

      <div class="pt-4 border-t border-slate-200/80 flex flex-col gap-2 font-sans">
        <NuxtLink 
          to="/auth/login" 
          class="w-full text-center px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-800 bg-slate-200/60 hover:bg-slate-200"
        >
          Sign In
        </NuxtLink>
        <NuxtLink 
          to="/auth/register" 
          class="w-full text-center px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-slate-950 hover:bg-blue-600 shadow-md transition-colors"
        >
          Get Started
        </NuxtLink>
      </div>
    </div>
  </header>
</template>