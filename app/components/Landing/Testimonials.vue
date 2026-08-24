<template>
  <section class="bg-slate-50 py-20 lg:py-28 font-sans text-slate-600 border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 border border-blue-200 text-xs font-bold text-blue-700 uppercase tracking-wider font-heading">
          Global Trust
        </div>
        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-heading font-black text-slate-950 tracking-tight leading-tight">
          Trusted by thousands across emerging markets
        </h2>
        <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
          See how freelancers, remote workers, and everyday savers use Anywhere Finance to protect their earnings from devaluation and receive global payments.
        </p>
      </div>

      <!-- Trust Metrics Bar -->
      <div class="grid grid-cols-2 md:grid-cols-4 gap-6 bg-white p-6 sm:p-8 rounded-3xl border border-slate-200 shadow-sm mb-16">
        <div class="text-center space-y-1">
          <p class="text-2xl sm:text-3xl font-heading font-black text-slate-950">$45M+</p>
          <p class="text-xs sm:text-sm font-medium text-slate-500">Cross-Border Volume</p>
        </div>
        <div class="text-center space-y-1 border-l border-slate-100">
          <p class="text-2xl sm:text-3xl font-heading font-black text-slate-950">120K+</p>
          <p class="text-xs sm:text-sm font-medium text-slate-500">Active Users</p>
        </div>
        <div class="text-center space-y-1 border-l-0 md:border-l border-slate-100">
          <p class="text-2xl sm:text-3xl font-heading font-black text-emerald-600">4.9/5</p>
          <p class="text-xs sm:text-sm font-medium text-slate-500">Average Rating</p>
        </div>
        <div class="text-center space-y-1 border-l border-slate-100">
          <p class="text-2xl sm:text-3xl font-heading font-black text-blue-600">30+</p>
          <p class="text-xs sm:text-sm font-medium text-slate-500">Supported Countries</p>
        </div>
      </div>

      <!-- Testimonials Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">

        <!-- Card 1: Freelancer (Africa) -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 flex flex-col justify-between space-y-6">
          <div class="space-y-4">
            <!-- Rating & Tag -->
            <div class="flex items-center justify-between">
              <div class="flex text-amber-400 gap-1">
                <span v-for="i in 5" :key="i">★</span>
              </div>
              <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-blue-50 border border-blue-200 text-xs font-semibold text-blue-800">
                🇳🇬 Nigeria • Remote Dev
              </span>
            </div>
            
            <p class="text-slate-700 leading-relaxed text-sm sm:text-base">
              "Getting paid by US clients used to mean losing 15% to conversion fees and waiting days for wire clearance. Now I receive USDC directly and hold it in USD without worrying about local currency drops."
            </p>
          </div>

          <!-- User Info -->
          <div class="pt-6 border-t border-slate-100 flex items-center justify-between">
            <div>
              <h3 class="font-heading font-bold text-slate-950 text-sm">Adebayo O.</h3>
              <p class="text-xs text-slate-500">Full-Stack Engineer</p>
            </div>
            <span class="text-xs font-semibold text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-lg border border-emerald-200">
              Receives USD Payments
            </span>
          </div>
        </div>

        <!-- Card 2: Inflation Protection (Latin America) -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 flex flex-col justify-between space-y-6">
          <div class="space-y-4">
            <!-- Rating & Tag -->
            <div class="flex items-center justify-between">
              <div class="flex text-amber-400 gap-1">
                <span v-for="i in 5" :key="i">★</span>
              </div>
              <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-indigo-50 border border-indigo-200 text-xs font-semibold text-indigo-800">
                🇦🇷 Argentina • Everyday Saver
              </span>
            </div>

            <p class="text-slate-700 leading-relaxed text-sm sm:text-base">
              "With local inflation eating away my monthly savings, keeping funds in local currency wasn't an option. Anywhere Finance lets me save in Euro and USD stablecoins with daily interest. Complete peace of mind."
            </p>
          </div>

          <!-- User Info -->
          <div class="pt-6 border-t border-slate-100 flex items-center justify-between">
            <div>
              <h3 class="font-heading font-bold text-slate-950 text-sm">Sofía M.</h3>
              <p class="text-xs text-slate-500">Graphic Designer</p>
            </div>
            <span class="text-xs font-semibold text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-lg border border-emerald-200">
              Earns 4.2% Yield
            </span>
          </div>
        </div>

        <!-- Card 3: Cross-Border Business (SE Asia) -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 flex flex-col justify-between space-y-6 md:col-span-2 lg:col-span-1">
          <div class="space-y-4">
            <!-- Rating & Tag -->
            <div class="flex items-center justify-between">
              <div class="flex text-amber-400 gap-1">
                <span v-for="i in 5" :key="i">★</span>
              </div>
              <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-blue-50 border border-blue-200 text-xs font-semibold text-blue-800">
                🇵🇭 Philippines • E-Commerce
              </span>
            </div>

            <p class="text-slate-700 leading-relaxed text-sm sm:text-base">
              "We supply international clients and need to pay global SaaS subscriptions in USD. Creating instant virtual dollar cards directly from our balance saved us thousands in bank FX markups."
            </p>
          </div>

          <!-- User Info -->
          <div class="pt-6 border-t border-slate-100 flex items-center justify-between">
            <div>
              <h3 class="font-heading font-bold text-slate-950 text-sm">Mark V.</h3>
              <p class="text-xs text-slate-500">Agency Founder</p>
            </div>
            <span class="text-xs font-semibold text-blue-700 bg-blue-50 px-2.5 py-1 rounded-lg border border-blue-200">
              Uses Virtual Dollar Cards
            </span>
          </div>
        </div>

      </div>

      <!-- Community Callout Banner -->
      <div class="mt-16 bg-white rounded-3xl p-8 sm:p-10 border border-slate-200 shadow-sm flex flex-col md:flex-row items-center justify-between gap-6">
        <div class="space-y-2 text-center md:text-left">
          <h3 class="text-xl sm:text-2xl font-heading font-bold text-slate-950">
            Join 120,000+ global citizens taking control of their money
          </h3>
          <p class="text-sm text-slate-600">
            Connect with our global community on Telegram and Discord for live market insights and rate updates.
          </p>
        </div>

        <div class="flex items-center gap-3 shrink-0">
          <a href="https://telegram.org" target="_blank" rel="noopener" class="inline-flex items-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-sm px-5 py-2.5 rounded-xl transition-colors">
            Telegram
          </a>
          <a href="https://discord.com" target="_blank" rel="noopener" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white font-semibold text-sm px-5 py-2.5 rounded-xl shadow-md transition-colors">
            Discord Community
          </a>
        </div>
      </div>

    </div>
  </section>
</template>