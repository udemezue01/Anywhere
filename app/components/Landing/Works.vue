<template>
  <section class="bg-slate-50 py-20 lg:py-28 font-sans text-slate-600 border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 border border-blue-200 text-xs font-bold text-blue-700 uppercase tracking-wider font-heading">
          Simple Onboarding
        </div>
        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-heading font-black text-slate-950 tracking-tight leading-tight">
          Start holding USD & Euro in 3 simple steps
        </h2>
        <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
          No complex Web3 jargon, wallet keys, or crypto experience required. Get up and running in minutes.
        </p>
      </div>

      <!-- 3-Step Grid / Sequence Layout -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 relative">
        
        <!-- Step 1 -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-all duration-300 flex flex-col justify-between relative z-10">
          <div class="space-y-5">
            <!-- Step Badge & Icon Header -->
            <div class="flex items-center justify-between">
              <span class="w-10 h-10 rounded-2xl bg-slate-950 text-white font-heading font-bold text-sm flex items-center justify-center shadow-sm">
                01
              </span>
              <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z" />
                </svg>
              </div>
            </div>

            <!-- Content -->
            <h3 class="text-xl font-heading font-bold text-slate-950">
              Create Account
            </h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Register with your local government ID in under 2 minutes. Our automated identity verification (KYC) keeps your account bank-grade secure.
            </p>
          </div>

          <!-- Extra Context Label -->
          <div class="mt-8 pt-4 border-t border-slate-100 flex items-center justify-between text-xs font-medium text-slate-500">
            <span>Time required:</span>
            <span class="font-bold text-slate-900">&lt; 2 Minutes</span>
          </div>
        </div>

        <!-- Step 2 -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-all duration-300 flex flex-col justify-between relative z-10">
          <div class="space-y-5">
            <!-- Step Badge & Icon Header -->
            <div class="flex items-center justify-between">
              <span class="w-10 h-10 rounded-2xl bg-slate-950 text-white font-heading font-bold text-sm flex items-center justify-center shadow-sm">
                02
              </span>
              <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18.75a60.07 60.07 0 0115.797 2.101c.727.198 1.453-.342 1.453-1.096V18.75M3.75 4.5h16.5A2.25 2.25 0 0122.5 6.75v10.5a2.25 2.25 0 01-2.25 2.25H3.75a2.25 2.25 0 01-2.25-2.25V6.75A2.25 2.25 0 013.75 4.5z" />
                </svg>
              </div>
            </div>

            <!-- Content -->
            <h3 class="text-xl font-heading font-bold text-slate-950">
              Fund via Local Payment
            </h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Deposit funds effortlessly using local bank transfers, mobile money services, or local debit cards directly within your country.
            </p>
          </div>

          <!-- Method Badges -->
          <div class="mt-8 pt-4 border-t border-slate-100 flex flex-wrap gap-1.5">
            <span class="px-2.5 py-1 bg-slate-100 text-slate-700 text-[11px] font-semibold rounded-lg">Bank Transfer</span>
            <span class="px-2.5 py-1 bg-slate-100 text-slate-700 text-[11px] font-semibold rounded-lg">Mobile Money</span>
            <span class="px-2.5 py-1 bg-slate-100 text-slate-700 text-[11px] font-semibold rounded-lg">Card</span>
          </div>
        </div>

        <!-- Step 3 -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-all duration-300 flex flex-col justify-between relative z-10">
          <div class="space-y-5">
            <!-- Step Badge & Icon Header -->
            <div class="flex items-center justify-between">
              <span class="w-10 h-10 rounded-2xl bg-blue-600 text-white font-heading font-bold text-sm flex items-center justify-center shadow-sm">
                03
              </span>
              <div class="w-12 h-12 rounded-2xl bg-emerald-50 border border-emerald-100 flex items-center justify-center text-emerald-600">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18L9 11.25l4.306 4.307a11.95 11.95 0 005.814-5.519l2.74-1.22" />
                  <path stroke-linecap="round" stroke-linejoin="round" d="M18.75 4.5h4.5v4.5" />
                </svg>
              </div>
            </div>

            <!-- Content -->
            <h3 class="text-xl font-heading font-bold text-slate-950">
              Hold & Convert
            </h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Auto-convert your deposits to USD or Euro stablecoins. Protect your capital from local currency drops and earn daily yield instantly.
            </p>
          </div>

          <!-- Highlight Asset Tag -->
          <div class="mt-8 pt-4 border-t border-slate-100 flex items-center justify-between">
            <span class="text-xs font-medium text-slate-500">Savings Status:</span>
            <span class="px-2.5 py-1 bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs font-bold rounded-full font-heading">
              Earning 4.2% APY
            </span>
          </div>
        </div>

      </div>

      <!-- Action CTA Box below steps -->
      <div class="mt-16 text-center">
        <NuxtLink 
          to="/auth/register" 
          class="inline-flex items-center gap-2 bg-slate-950 hover:bg-blue-600 text-white font-semibold text-base px-8 py-4 rounded-xl shadow-md hover:shadow-blue-600/20 transition-all duration-200"
        >
          Create Your Account Now
          <svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" class="w-5 h-5" viewBox="0 0 24 24">
            <path d="M5 12h14M12 5l7 7-7 7"></path>
          </svg>
        </NuxtLink>
      </div>

    </div>
  </section>
</template>