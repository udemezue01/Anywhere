<template>
  <section class="bg-slate-50 py-20 lg:py-28 font-sans text-slate-600 border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 border border-blue-200 text-xs font-bold text-blue-700 uppercase tracking-wider font-heading">
          Institutional-Grade Protection
        </div>
        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-heading font-black text-slate-950 tracking-tight leading-tight">
          Is my money safe with Anywhere Finance?
        </h2>
        <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
          We combine 1:1 liquid fiat reserves with bank-grade multi-signature security to ensure your global assets are protected at all times.
        </p>
      </div>

      <!-- 1:1 Reserve Transparency Highlight Card -->
      <div class="bg-white rounded-3xl p-8 lg:p-12 border border-slate-200 shadow-sm mb-12 relative overflow-hidden">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
          
          <!-- Content Left -->
          <div class="lg:col-span-7 space-y-5">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-50 border border-emerald-200 text-xs font-bold text-emerald-800">
              <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
              Verified 1:1 Asset Backing
            </div>

            <h3 class="text-2xl sm:text-3xl font-heading font-bold text-slate-950">
              Every USD & Euro stablecoin is backed 1:1 by real reserves
            </h3>

            <p class="text-slate-600 leading-relaxed">
              Your assets are never re-hypothecated or lent out without your authorization. All stablecoin tokens issued and held on Anywhere Finance are backed 100% by cash deposits held at regulated financial institutions and short-term US Treasury bills.
            </p>

            <!-- Reserve Breakdown Pill Highlights -->
            <div class="pt-2 flex flex-wrap gap-4 text-xs font-semibold">
              <div class="flex items-center gap-2 px-4 py-2 rounded-xl bg-slate-50 border border-slate-200 text-slate-800">
                <svg class="w-4 h-4 text-blue-600" fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v12m-3-6h6"></path>
                </svg>
                Short-Term US Treasuries
              </div>
              <div class="flex items-center gap-2 px-4 py-2 rounded-xl bg-slate-50 border border-slate-200 text-slate-800">
                <svg class="w-4 h-4 text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"></path>
                </svg>
                Regulated Cash Custody
              </div>
            </div>
          </div>

          <!-- Graphic/Stat Box Right -->
          <div class="lg:col-span-5 bg-slate-50 rounded-2xl p-6 border border-slate-200/80 space-y-6">
            <div class="text-center space-y-1">
              <span class="text-xs font-bold text-slate-500 uppercase tracking-wider font-heading">Reserve Ratio</span>
              <p class="text-5xl font-heading font-black text-slate-950">100%</p>
              <p class="text-xs text-slate-500 font-medium">Fully Liquid & Redeemable 24/7</p>
            </div>

            <div class="space-y-3 pt-4 border-t border-slate-200">
              <div class="flex justify-between text-xs font-medium">
                <span class="text-slate-600">US Treasuries & Cash Equivalents</span>
                <span class="font-bold text-slate-950">85%</span>
              </div>
              <div class="w-full bg-slate-200 h-2 rounded-full overflow-hidden">
                <div class="bg-blue-600 h-full rounded-full" style="width: 85%"></div>
              </div>

              <div class="flex justify-between text-xs font-medium pt-2">
                <span class="text-slate-600">Direct Bank Cash Reserves</span>
                <span class="font-bold text-slate-950">15%</span>
              </div>
              <div class="w-full bg-slate-200 h-2 rounded-full overflow-hidden">
                <div class="bg-emerald-500 h-full rounded-full" style="width: 15%"></div>
              </div>
            </div>
          </div>

        </div>
      </div>

      <!-- Security Infrastructure Grid -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
        
        <!-- Security Feature 1: Multi-Signature Wallets -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 space-y-4">
          <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 5.25a3 3 0 013 3m3 0a6 6 0 01-7.029 5.912c-.563-.097-1.159.026-1.563.43L10.5 17.25H8.25v2.25H6v2.25H2.25v-2.818c0-.597.237-1.17.659-1.591l6.499-6.499c.404-.404.527-1 .43-1.563A6 6 0 1121.75 8.25z" />
            </svg>
          </div>
          <h3 class="text-xl font-heading font-bold text-slate-950">Multi-Signature Wallets</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            Transactions require multiple cryptographically signed approvals before processing. No single party or server can access or move funds independently.
          </p>
        </div>

        <!-- Security Feature 2: Biometric 2FA -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 space-y-4">
          <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10.5 1.5H8.25A2.25 2.25 0 006 3.75v16.5a2.25 2.25 0 002.25 2.25h7.5A2.25 2.25 0 0018 20.25V3.75a2.25 2.25 0 00-2.25-2.25H13.5m-3 0V3h3V1.5m-3 0h3m-3 18.75h3" />
            </svg>
          </div>
          <h3 class="text-xl font-heading font-bold text-slate-950">Biometric & 2FA Protection</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            Protect account access and withdrawals using Face ID, Touch ID, or hardware security keys (FIDO2) along with mandatory two-factor authentication.
          </p>
        </div>

        <!-- Security Feature 3: Cold Storage Encryption -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm hover:shadow-md transition-shadow duration-300 space-y-4">
          <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M16.5 10.5V6.75a4.5 4.5 0 10-9 0v3.75m-.75 11.25h10.5a2.25 2.25 0 002.25-2.25v-6.75a2.25 2.25 0 00-2.25-2.25H6.75a2.25 2.25 0 00-2.25 2.25v6.75a2.25 2.25 0 002.25 2.25z" />
            </svg>
          </div>
          <h3 class="text-xl font-heading font-bold text-slate-950">Cold Storage Encryption</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            The vast majority of digital assets are stored in air-gapped, offline HSM (Hardware Security Module) vaults with round-the-clock physical security.
          </p>
        </div>

      </div>

    </div>
  </section>
</template>