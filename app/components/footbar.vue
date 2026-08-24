<template>
  <footer class="bg-slate-50 border-t border-slate-200/80 text-slate-600 font-sans transition-all duration-200">
    <!-- Main Footer Content -->
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-16 pb-12">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-10 lg:gap-8">
        
        <!-- Brand & Mission Column (Spans 2 columns on desktop) -->
        <div class="lg:col-span-2 space-y-4">
          <NuxtLink to="/" class="flex items-center gap-3 group">
            <div class="w-10 h-10 rounded-xl bg-blue-600 flex items-center justify-center text-white shadow-md group-hover:bg-slate-900 transition-colors duration-300">
              <!-- Globe / Cross-Border Finance Icon -->
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 21a9 9 0 100-18 9 9 0 000 18z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M3.6 9h16.8M3.6 15h16.8" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M11.5 3a17 17 0 000 18M12.5 3a17 17 0 010 18" />
              </svg>
            </div>
            <span class="text-2xl font-heading font-black text-slate-950 tracking-tight">Anywhere</span>
          </NuxtLink>

          <p class="text-sm text-slate-600 max-w-sm leading-relaxed">
            Borderless financial infrastructure for emerging markets. Store, save, and send USD, Euro, and yield-bearing stablecoins securely from anywhere.
          </p>

          <!-- Status Indicator -->
          <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-emerald-50 border border-emerald-200 text-xs font-medium text-emerald-800">
            <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
            All Global Networks Operational
          </div>
        </div>

        <!-- Column 1: Products -->
        <div class="space-y-3">
          <h3 class="text-xs font-bold text-slate-950 uppercase tracking-wider font-heading">Products</h3>
          <ul class="space-y-2.5 text-sm font-medium">
            <li>
              <NuxtLink to="/usd-account" class="hover:text-blue-600 transition-colors">USD Account</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/euro-account" class="hover:text-blue-600 transition-colors">Euro Account</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/stablecoins" class="hover:text-blue-600 transition-colors">USDC & USDT</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/yield" class="hover:text-blue-600 transition-colors flex items-center gap-1.5">
                Savings Yield
                <span class="px-1.5 py-0.5 text-[9px] bg-emerald-100 text-emerald-800 rounded font-bold">4.2%</span>
              </NuxtLink>
            </li>
            <li>
              <NuxtLink to="/virtual-cards" class="hover:text-blue-600 transition-colors">Virtual Cards</NuxtLink>
            </li>
          </ul>
        </div>

        <!-- Column 2: Solutions -->
        <div class="space-y-3">
          <h3 class="text-xs font-bold text-slate-950 uppercase tracking-wider font-heading">Solutions</h3>
          <ul class="space-y-2.5 text-sm font-medium">
            <li>
              <NuxtLink to="/freelancers" class="hover:text-blue-600 transition-colors">For Freelancers</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/remittance" class="hover:text-blue-600 transition-colors">Cross-Border Transfer</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/business" class="hover:text-blue-600 transition-colors">Global Business</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/developers" class="hover:text-blue-600 transition-colors">API & Webhooks</NuxtLink>
            </li>
          </ul>
        </div>

        <!-- Column 3: Company & Legal -->
        <div class="space-y-3">
          <h3 class="text-xs font-bold text-slate-950 uppercase tracking-wider font-heading">Company</h3>
          <ul class="space-y-2.5 text-sm font-medium">
            <li>
              <NuxtLink to="/about" class="hover:text-blue-600 transition-colors">About Us</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/security" class="hover:text-blue-600 transition-colors">Security & Reserves</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/privacy" class="hover:text-blue-600 transition-colors">Privacy Policy</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/terms" class="hover:text-blue-600 transition-colors">Terms of Service</NuxtLink>
            </li>
            <li>
              <NuxtLink to="/licenses" class="hover:text-blue-600 transition-colors">Licenses & Compliance</NuxtLink>
            </li>
          </ul>
        </div>

      </div>

      <!-- Regulatory Disclaimer Box -->
      <div class="mt-12 p-4 rounded-xl bg-slate-100/70 border border-slate-200/80 text-xs text-slate-500 leading-relaxed">
        <p>
          <strong>Regulatory Notice:</strong> Anywhere Finance provides digital asset management and stablecoin infrastructure. USD and EUR balances held in digital wallets are backed 1:1 by liquid reserves held with licensed international custodians. Yield rates are variable and calculated daily based on network demand.
        </p>
      </div>

      <!-- Bottom Bar: Copyright & Social Links -->
      <div class="mt-8 pt-8 border-t border-slate-200/80 flex flex-col md:flex-row items-center justify-between gap-4 text-xs font-medium text-slate-500">
        <p>© {{ new Date().getFullYear() }} Anywhere Finance Inc. All rights reserved.</p>

        <!-- Social Icons / Links -->
        <div class="flex items-center gap-6">
          <a href="https://twitter.com" target="_blank" rel="noopener" class="hover:text-blue-600 transition-colors">
            X (Twitter)
          </a>
          <a href="https://linkedin.com" target="_blank" rel="noopener" class="hover:text-blue-600 transition-colors">
            LinkedIn
          </a>
          <a href="https://telegram.org" target="_blank" rel="noopener" class="hover:text-blue-600 transition-colors">
            Telegram
          </a>
          <a href="https://discord.com" target="_blank" rel="noopener" class="hover:text-blue-600 transition-colors">
            Discord
          </a>
        </div>
      </div>

    </div>
  </footer>
</template>