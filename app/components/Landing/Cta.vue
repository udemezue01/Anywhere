<template>
  <section class="bg-slate-50 py-16 lg:py-24 font-sans text-slate-600 border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Banner Box -->
      <div class="relative overflow-hidden rounded-3xl bg-slate-950 text-white p-8 sm:p-12 lg:p-16 shadow-2xl">
        
        <!-- Subtle Decorative Background Glows -->
        <div class="absolute -top-24 -right-24 w-96 h-96 bg-blue-600/20 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute -bottom-24 -left-24 w-96 h-96 bg-emerald-500/15 rounded-full blur-3xl pointer-events-none"></div>

        <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
          
          <!-- Left Column: Copy & Actions (Spans 7 cols on desktop) -->
          <div class="lg:col-span-7 space-y-6 text-left">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-500/10 border border-blue-500/20 text-xs font-bold text-blue-400 uppercase tracking-wider font-heading">
              Start Saving in Hard Currency
            </div>

            <h2 class="text-3xl sm:text-4xl lg:text-5xl font-heading font-black text-white tracking-tight leading-tight">
              Protect your money from inflation today
            </h2>

            <p class="text-slate-300 text-base sm:text-lg leading-relaxed max-w-xl">
              Open your free USD and Euro stablecoin account in under two minutes. No hidden maintenance fees, no minimum deposit.
            </p>

            <!-- Direct Action Buttons -->
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
              <NuxtLink 
                to="/auth/register" 
                class="inline-flex items-center justify-center gap-2 bg-blue-600 hover:bg-blue-500 text-white font-semibold text-base px-7 py-3.5 rounded-xl shadow-lg shadow-blue-600/30 transition-all duration-200"
              >
                Create Free Account
                <svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" class="w-5 h-5" viewBox="0 0 24 24">
                  <path d="M5 12h14M12 5l7 7-7 7"></path>
                </svg>
              </NuxtLink>

              <NuxtLink 
                to="/rates" 
                class="inline-flex items-center justify-center gap-2 bg-slate-900 hover:bg-slate-800 text-slate-200 border border-slate-800 font-semibold text-base px-6 py-3.5 rounded-xl transition-colors duration-200"
              >
                Explore Live Rates
              </NuxtLink>
            </div>

            <!-- Trust Badge Line -->
            <div class="pt-4 flex items-center gap-6 text-xs text-slate-400 font-medium">
              <span class="flex items-center gap-1.5">
                <svg class="w-4 h-4 text-emerald-400" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
                </svg>
                1:1 Reserve Backed
              </span>
              <span class="flex items-center gap-1.5">
                <svg class="w-4 h-4 text-emerald-400" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
                </svg>
                Bank-Grade 2FA
              </span>
            </div>
          </div>

          <!-- Right Column: QR Code Mobile Download Card (Spans 5 cols on desktop) -->
          <div class="lg:col-span-5 flex justify-center lg:justify-end">
            <div class="bg-slate-900/90 border border-slate-800 rounded-2xl p-6 sm:p-8 max-w-xs text-center space-y-4 shadow-xl backdrop-blur-sm">
              <p class="text-xs font-bold text-slate-400 uppercase tracking-wider font-heading">
                Scan to Get the App
              </p>

              <!-- QR Code Container -->
              <div class="bg-white p-4 rounded-xl shadow-inner inline-block mx-auto">
                <!-- SVG Vector QR Code Placeholder -->
                <svg class="w-36 h-36 text-slate-950" viewBox="0 0 100 100" fill="currentColor">
                  <path d="M0,0 h35 v35 h-35 z M5,5 v25 h25 v-25 z M10,10 h15 v15 h-15 z" />
                  <path d="M65,0 h35 v35 h-35 z M70,5 v25 h25 v-25 z M75,10 h15 v15 h-15 z" />
                  <path d="M0,65 h35 v35 h-35 z M5,70 v25 h25 v-25 z M10,75 h15 v15 h-15 z" />
                  <rect x="45" y="5" width="10" height="10" />
                  <rect x="45" y="20" width="10" height="20" />
                  <rect x="20" y="45" width="15" height="10" />
                  <rect x="45" y="45" width="10" height="10" />
                  <rect x="65" y="45" width="20" height="10" />
                  <rect x="80" y="60" width="15" height="10" />
                  <rect x="45" y="70" width="10" height="25" />
                  <rect x="60" y="75" width="15" height="10" />
                  <rect x="80" y="80" width="15" height="15" />
                </svg>
              </div>

              <!-- App Store Badges Subtext -->
              <div class="space-y-1">
                <p class="text-xs font-semibold text-slate-200">
                  Available on iOS & Android
                </p>
                <p class="text-[11px] text-slate-400">
                  Instant registration with local ID
                </p>
              </div>
            </div>
          </div>

        </div>

      </div>

    </div>
  </section>
</template>