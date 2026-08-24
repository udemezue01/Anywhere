<script setup>
import { ref } from 'vue'

const openIndex = ref(0) // Default first item open

const toggleFaq = (index) => {
  openIndex.value = openIndex.value === index ? null : index
}

const faqs = [
  {
    question: "Do I need crypto experience to use Anywhere Finance?",
    answer: "Not at all. Anywhere Finance is designed to feel just like a modern digital banking app. You don't need to learn about wallet keys, gas fees, or blockchain technicals—you simply deposit local funds, hold USD or Euro balances, and manage your money seamlessly."
  },
  {
    question: "How do I withdraw money back into my local bank or mobile money?",
    answer: "Withdrawals are instant and direct. You can convert your USD or Euro stablecoins back into your local currency anytime and send the payout straight to your linked local bank account, debit card, or mobile money wallet."
  },
  {
    question: "How are the high savings rates generated?",
    answer: "Yields are generated through institutional-grade DeFi protocols and short-term US Treasury bill reserves, not speculative trading. Demand for digital dollar liquidity globally allows us to pass real, daily compounding interest directly to your savings account."
  },
  {
    question: "Is holding USD/Euro legal in my country?",
    answer: "Yes. Anywhere Finance operates in full compliance with international digital asset frameworks and local regulations. Holding stablecoins tied 1:1 to foreign fiat currencies provides a legal, safe way to protect your savings against local currency inflation."
  }
]
</script>

<template>
  <section class="bg-slate-50 py-20 lg:py-28 font-sans text-slate-600 border-b border-slate-200/80">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="text-center space-y-4 mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 border border-blue-200 text-xs font-bold text-blue-700 uppercase tracking-wider font-heading">
          Got Questions?
        </div>
        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-heading font-black text-slate-950 tracking-tight leading-tight">
          Frequently Asked Questions
        </h2>
        <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl mx-auto">
          Everything you need to know about legally storing hard currencies, security, and getting started.
        </p>
      </div>

      <!-- FAQ Accordion Container -->
      <div class="space-y-4">
        <div 
          v-for="(faq, index) in faqs" 
          :key="index"
          class="bg-white rounded-2xl border transition-all duration-200 overflow-hidden"
          :class="openIndex === index ? 'border-blue-600 shadow-md ring-1 ring-blue-600/20' : 'border-slate-200 shadow-sm hover:border-slate-300'"
        >
          <!-- Question Button -->
          <button
            @click="toggleFaq(index)"
            type="button"
            class="w-full px-6 py-5 text-left flex items-center justify-between gap-4 focus:outline-none"
            :aria-expanded="openIndex === index"
          >
            <span class="text-base sm:text-lg font-heading font-bold text-slate-950">
              {{ faq.question }}
            </span>
            
            <!-- Toggle Icon -->
            <div 
              class="w-8 h-8 rounded-full flex items-center justify-center shrink-0 transition-all duration-200"
              :class="openIndex === index ? 'bg-blue-600 text-white rotate-180' : 'bg-slate-100 text-slate-600'"
            >
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2.5" stroke="currentColor" class="w-4 h-4">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5" />
              </svg>
            </div>
          </button>

          <!-- Answer Body -->
          <div 
            v-show="openIndex === index"
            class="px-6 pb-6 pt-1 text-sm sm:text-base text-slate-600 leading-relaxed border-t border-slate-100"
          >
            {{ faq.answer }}
          </div>
        </div>
      </div>

      <!-- Support CTA Banner -->
      <div class="mt-12 p-6 rounded-2xl bg-blue-50/60 border border-blue-100 flex flex-col sm:flex-row items-center justify-between gap-4 text-center sm:text-left">
        <div class="space-y-1">
          <h4 class="text-sm font-heading font-bold text-slate-950">Have a question not listed here?</h4>
          <p class="text-xs text-slate-600">Our 24/7 global support team is ready to help you set up.</p>
        </div>
        <NuxtLink 
          to="/support" 
          class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-semibold text-xs transition-colors shrink-0 shadow-sm"
        >
          Contact Support
        </NuxtLink>
      </div>

    </div>
  </section>
</template>