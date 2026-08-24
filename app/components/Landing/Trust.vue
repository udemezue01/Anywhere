<template>
  <section class="bg-slate-50 py-16 border-b border-slate-200/80 font-sans text-slate-600">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-16">
      
      <!-- Trust & Partner Logos Cloud -->
      <div class="space-y-6 text-center">
        <p class="text-xs font-bold text-slate-500 uppercase tracking-widest font-heading">
          Powered by industry leaders & institutional infrastructure
        </p>
        
        <!-- Logos Grid -->
        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-6 items-center justify-center opacity-80">
          
          <!-- Circle (USDC) -->
          <div class="flex items-center justify-center p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm hover:border-slate-300 transition-colors">
            <span class="font-heading font-extrabold text-slate-900 tracking-tight text-lg flex items-center gap-1.5">
              <span class="w-5 h-5 rounded-full bg-blue-600 text-white flex items-center justify-center text-[10px] font-black">C</span>
              Circle
            </span>
          </div>

          <!-- Tether (USDT) -->
          <div class="flex items-center justify-center p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm hover:border-slate-300 transition-colors">
            <span class="font-heading font-extrabold text-slate-900 tracking-tight text-lg flex items-center gap-1.5">
              <span class="w-5 h-5 rounded-full bg-emerald-500 text-white flex items-center justify-center text-[10px] font-black">₮</span>
              Tether
            </span>
          </div>

          <!-- Fireblocks -->
          <div class="flex items-center justify-center p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm hover:border-slate-300 transition-colors">
            <span class="font-heading font-bold text-slate-900 tracking-tight text-base flex items-center gap-1">
              🔥 Fireblocks
            </span>
          </div>

          <!-- CertiK -->
          <div class="flex items-center justify-center p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm hover:border-slate-300 transition-colors">
            <span class="font-heading font-extrabold text-slate-900 tracking-tight text-lg flex items-center gap-1.5">
              <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
              CertiK
            </span>
          </div>

          <!-- Visa -->
          <div class="flex items-center justify-center p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm hover:border-slate-300 transition-colors">
            <span class="font-heading font-black italic text-blue-700 text-xl tracking-tighter">
              VISA
            </span>
          </div>

          <!-- Stellar / Network -->
          <div class="flex items-center justify-center p-4 rounded-2xl bg-white border border-slate-200/80 shadow-sm hover:border-slate-300 transition-colors">
            <span class="font-heading font-extrabold text-slate-900 tracking-tight text-base">
              Stellar
            </span>
          </div>

        </div>
      </div>

      <!-- Security Certification Banner -->
      <div class="max-w-4xl mx-auto bg-white rounded-2xl p-6 border border-slate-200 shadow-sm flex flex-col sm:flex-row items-center justify-between gap-6">
        <div class="flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-emerald-50 border border-emerald-200 flex items-center justify-center text-emerald-600 shrink-0">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751A11.959 11.959 0 0112 2.714z" />
            </svg>
          </div>
          <div>
            <h4 class="text-sm font-heading font-bold text-slate-950">Audited Security & 1:1 Reserves</h4>
            <p class="text-xs text-slate-600 mt-0.5">All customer funds are backed 1:1 in bankruptcy-remote liquid bank accounts and short-term US Treasury bills.</p>
          </div>
        </div>
        <NuxtLink to="/security" class="shrink-0 text-xs font-semibold text-blue-600 hover:text-blue-700 bg-blue-50 px-4 py-2.5 rounded-xl border border-blue-100 transition-colors">
          View Audit Reports →
        </NuxtLink>
      </div>

      <!-- Press Quotes -->
      <div class="space-y-6">
        <p class="text-center text-xs font-bold text-slate-500 uppercase tracking-widest font-heading">
          As seen in global financial media
        </p>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          
          <!-- Quote 1 -->
          <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col justify-between space-y-4">
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed italic">
              "Anywhere Finance gives individuals in high-inflation regions an immediate lifeline into stable hard currencies."
            </p>
            <div class="pt-3 border-t border-slate-100 flex items-center justify-between">
              <span class="font-heading font-black text-slate-900 text-xs tracking-wider uppercase">TechCrunch</span>
              <span class="text-[10px] font-semibold text-slate-400">Featured</span>
            </div>
          </div>

          <!-- Quote 2 -->
          <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col justify-between space-y-4">
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed italic">
              "Bypassing legacy wire delays, this platform allows remote workers to retain 100% of their USD earnings."
            </p>
            <div class="pt-3 border-t border-slate-100 flex items-center justify-between">
              <span class="font-heading font-extrabold text-slate-900 text-xs tracking-wider uppercase">Bloomberg</span>
              <span class="text-[10px] font-semibold text-slate-400">Fintech Review</span>
            </div>
          </div>

          <!-- Quote 3 -->
          <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm flex flex-col justify-between space-y-4">
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed italic">
              "A seamless bridge between local fiat currencies and yield-bearing digital asset accounts."
            </p>
            <div class="pt-3 border-t border-slate-100 flex items-center justify-between">
              <span class="font-heading font-black text-slate-900 text-xs tracking-wider uppercase">CoinDesk</span>
              <span class="text-[10px] font-semibold text-slate-400">Analysis</span>
            </div>
          </div>

        </div>
      </div>

    </div>
  </section>
</template>