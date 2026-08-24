<template>
  <section class="relative bg-slate-50 text-slate-600 font-sans overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32">
    <!-- Background Gradient Accent (Light Glow) -->
    <div class="absolute top-0 right-1/4 w-96 h-96 bg-blue-100/50 rounded-full blur-3xl -z-10 pointer-events-none"></div>
    <div class="absolute bottom-10 left-10 w-80 h-80 bg-emerald-100/40 rounded-full blur-3xl -z-10 pointer-events-none"></div>

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
        
        <!-- Left Content Column (Spans 7 cols on desktop) -->
        <div class="lg:col-span-7 space-y-6 lg:space-y-8 text-center lg:text-left">
          
          <!-- Trust Badge / APY Highlight -->
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-blue-50 border border-blue-200/80 text-xs sm:text-sm font-semibold text-blue-700 shadow-sm">
            <span class="flex h-2 w-2 rounded-full bg-blue-600"></span>
            <span>Borderless Banking for Emerging Markets</span>
            <span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800 text-[11px] font-bold">4.2% APY</span>
          </div>

          <!-- Main Heading -->
          <h1 class="text-4xl sm:text-5xl lg:text-6xl font-heading font-black text-slate-950 tracking-tight leading-[1.15]">
            Hold USD, Euro & Stablecoins. <span class="text-blue-600">From Anywhere.</span>
          </h1>

          <!-- Subtitle / Value Proposition -->
          <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
            Protect your wealth against local currency inflation. Open a global account in minutes to hold, send, and earn high-yield interest on digital dollars and euros.
          </p>

          <!-- Primary Actions -->
          <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3 sm:gap-4 font-sans">
            <NuxtLink
              to="/auth/register"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-slate-950 hover:bg-blue-600 text-white font-semibold text-base px-7 py-3.5 rounded-xl shadow-lg hover:shadow-blue-600/25 transition-all duration-200"
            >
              Open Free Account
              <svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" class="w-5 h-5" viewBox="0 0 24 24">
                <path d="M5 12h14M12 5l7 7-7 7"></path>
              </svg>
            </NuxtLink>

            <NuxtLink
              to="/rates"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-slate-100 hover:bg-slate-200/80 text-slate-800 font-semibold text-base px-7 py-3.5 rounded-xl border border-slate-200/80 transition-colors"
            >
              View Live Rates
            </NuxtLink>
          </div>

          <!-- Trust Signals & Social Proof -->
          <div class="pt-4 border-t border-slate-200/80 grid grid-cols-3 gap-4 max-w-md mx-auto lg:mx-0 text-center lg:text-left">
            <div>
              <p class="text-2xl font-bold font-heading text-slate-950">$1:1</p>
              <p class="text-xs font-medium text-slate-500">Asset Reserve Backing</p>
            </div>
            <div>
              <p class="text-2xl font-bold font-heading text-slate-950">150+</p>
              <p class="text-xs font-medium text-slate-500">Countries Supported</p>
            </div>
            <div>
              <p class="text-2xl font-bold font-heading text-emerald-600">0%</p>
              <p class="text-xs font-medium text-slate-500">Monthly Account Fees</p>
            </div>
          </div>

        </div>

        <!-- Right Visual Column (Interactive Asset Cards) -->
        <div class="lg:col-span-5 relative">
          
          <!-- Decorative Frame / Card Container -->
          <div class="relative mx-auto max-w-md lg:max-w-none space-y-4">
            
            <!-- Card 1: Balance Overview -->
            <div class="bg-white rounded-2xl p-6 shadow-xl border border-slate-200/80 space-y-4 transition-transform hover:-translate-y-1 duration-300">
              <div class="flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600 font-bold text-lg">
                    $
                  </div>
                  <div>
                    <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Total Balance</p>
                    <p class="text-2xl font-extrabold font-heading text-slate-950">$12,450.80</p>
                  </div>
                </div>
                <span class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-bold border border-emerald-200">
                  ↑ +4.2% APY
                </span>
              </div>

              <!-- Quick Asset Breakdown Bars -->
              <div class="space-y-2 pt-2 border-t border-slate-100">
                <div class="flex justify-between text-xs font-medium">
                  <span class="text-slate-600">USD Digital Dollars (USDC)</span>
                  <span class="text-slate-950 font-bold">$8,200.00</span>
                </div>
                <div class="w-full bg-slate-100 h-2 rounded-full overflow-hidden">
                  <div class="bg-blue-600 h-2 rounded-full" style="width: 65%"></div>
                </div>
              </div>
            </div>

            <!-- Card 2: Multi-Currency Asset Holdings -->
            <div class="grid grid-cols-2 gap-4">
              <!-- USD Holdings -->
              <div class="bg-white p-4 rounded-xl shadow-md border border-slate-200/80 space-y-1">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-bold text-blue-700 bg-blue-50 px-2 py-0.5 rounded">USD</span>
                  <span class="text-[10px] text-slate-400">1:1 Backed</span>
                </div>
                <p class="text-lg font-bold font-heading text-slate-950 pt-1">$8,200.00</p>
                <p class="text-[11px] text-slate-500">Digital Dollar Wallet</p>
              </div>

              <!-- EUR Holdings -->
              <div class="bg-white p-4 rounded-xl shadow-md border border-slate-200/80 space-y-1">
                <div class="flex items-center justify-between">
                  <span class="text-xs font-bold text-indigo-700 bg-indigo-50 px-2 py-0.5 rounded">EUR</span>
                  <span class="text-[10px] text-slate-400">EUROe</span>
                </div>
                <p class="text-lg font-bold font-heading text-slate-950 pt-1">€3,920.50</p>
                <p class="text-[11px] text-slate-500">Euro Vault</p>
              </div>
            </div>

            <!-- Floating Badge: Instant Transfer Notification -->
            <div class="bg-slate-950 text-white p-4 rounded-xl shadow-2xl flex items-center gap-3 border border-slate-800">
              <div class="w-8 h-8 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center shrink-0">
                ✓
              </div>
              <div class="text-xs">
                <p class="font-semibold text-white">Instant Cross-Border Deposit</p>
                <p class="text-slate-400">Received +$500.00 USDC via Anywhere Pay</p>
              </div>
            </div>

          </div>

        </div>

      </div>
    </div>
  </section>
</template>