<template>
  <section class="bg-slate-50 py-20 lg:py-28 font-sans text-slate-600 border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 border border-blue-200 text-xs font-bold text-blue-700 uppercase tracking-wider font-heading">
          Powerful Global Banking
        </div>
        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-heading font-black text-slate-950 tracking-tight leading-tight">
          Built for inflation protection and borderless transfers
        </h2>
        <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
          Everything you need to store, exchange, and grow hard currency assets directly from developing markets without traditional banking friction.
        </p>
      </div>

      <!-- Feature Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">

        <!-- Feature 1: Multi-Currency Accounts (Hero Feature Card) -->
        <div class="md:col-span-2 lg:col-span-2 bg-white rounded-3xl p-8 lg:p-10 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 flex flex-col justify-between">
          <div class="space-y-4">
            <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 21a9 9 0 100-18 9 9 0 000 18z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M3.6 9h16.8M3.6 15h16.8" />
              </svg>
            </div>
            <h3 class="text-2xl font-heading font-bold text-slate-950">Multi-Currency USD & EUR Wallets</h3>
            <p class="text-slate-600 leading-relaxed max-w-xl">
              Hold real foreign exchange reserves in USD and Euro stablecoins. Protect your hard-earned wealth against local currency devaluation with instant settlement.
            </p>
          </div>

          <!-- Feature Graphic / Asset Badges -->
          <div class="mt-8 pt-6 border-t border-slate-100 flex flex-wrap items-center gap-3">
            <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-xl bg-blue-50 border border-blue-200 text-xs font-semibold text-blue-800">
              <span class="w-2 h-2 rounded-full bg-blue-600"></span>
              USD Balance (USDC / USDT)
            </span>
            <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-xl bg-indigo-50 border border-indigo-200 text-xs font-semibold text-indigo-800">
              <span class="w-2 h-2 rounded-full bg-indigo-600"></span>
              Euro Account (EURC)
            </span>
            <span class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-xl bg-emerald-50 border border-emerald-200 text-xs font-semibold text-emerald-800">
              <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
              Instant Conversion
            </span>
          </div>
        </div>

        <!-- Feature 2: High Yield Savings -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 flex flex-col justify-between">
          <div class="space-y-4">
            <div class="w-12 h-12 rounded-2xl bg-emerald-50 border border-emerald-100 flex items-center justify-center text-emerald-600">
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18L9 11.25l4.306 4.307a11.95 11.95 0 005.814-5.519l2.74-1.22" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M18.75 4.5h4.5v4.5" />
              </svg>
            </div>
            <div class="flex items-center justify-between">
              <h3 class="text-xl font-heading font-bold text-slate-950">Yield Savings</h3>
              <span class="px-2.5 py-1 text-xs font-bold bg-emerald-100 text-emerald-800 rounded-full font-heading">Up to 4.2%</span>
            </div>
            <p class="text-sm text-slate-600 leading-relaxed">
              Earn daily compounding interest on your stablecoin deposits without lockup periods or hidden penalty fees.
            </p>
          </div>

          <div class="mt-8 pt-4 border-t border-slate-100 text-xs font-semibold text-emerald-700">
            Paid out daily in USD • Withdraw anytime
          </div>
        </div>

        <!-- Feature 3: Low Fee Global Payouts -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 space-y-4">
          <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 12L32 12M18 6l6 6-6 6" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M7.5 21L3 16.5m0 0L7.5 12M3 16.5h13.5m0-9L21 12m0 0l-4.5 4.5M21 12H7.5" />
            </svg>
          </div>
          <h3 class="text-xl font-heading font-bold text-slate-950">Sub-Cent Transfers</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            Send money across borders in seconds. Pay negligible network fees compared to traditional wire transfers and legacy remittance providers.
          </p>
        </div>

        <!-- Feature 4: Virtual Dollar Cards -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 space-y-4">
          <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 8.25h19.5M2.25 9h19.5pt10.5m-19.5 0h19.5" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M3.75 4.5h16.5A2.25 2.25 0 0122.5 6.75v10.5a2.25 2.25 0 01-2.25 2.25H3.75a2.25 2.25 0 01-2.25-2.25V6.75A2.25 2.25 0 013.75 4.5z" />
            </svg>
          </div>
          <h3 class="text-xl font-heading font-bold text-slate-950">Global Virtual Cards</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            Create instant virtual USD Visa and Mastercard cards to pay for online subscriptions, SaaS tools, and international store purchases.
          </p>
        </div>

        <!-- Feature 5: Bank-Grade Security -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 space-y-4">
          <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751A11.959 11.959 0 0112 2.714z" />
            </svg>
          </div>
          <h3 class="text-xl font-heading font-bold text-slate-950">1:1 Backed Reserves</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            Your assets are fully backed 1:1 by liquid cash reserves and US Treasury bills with multi-signature security and biometric authentication.
          </p>
        </div>

      </div>

    </div>
  </section>
</template>