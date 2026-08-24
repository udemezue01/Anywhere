<script setup>
import { ref, computed } from 'vue'

// Currency options with realistic historical average annual inflation rates
const currencies = [
  { code: 'NGN', name: 'Nigerian Naira (NGN)', symbol: '₦', inflationRate: 0.28 },
  { code: 'TRY', name: 'Turkish Lira (TRY)', symbol: '₺', inflationRate: 0.45 },
  { code: 'ARS', name: 'Argentine Peso (ARS)', symbol: '$', inflationRate: 0.90 },
  { code: 'GHS', name: 'Ghanaian Cedi (GHS)', symbol: '₵', inflationRate: 0.22 },
  { code: 'EGP', name: 'Egyptian Pound (EGP)', symbol: 'E£', inflationRate: 0.32 },
  { code: 'PKR', name: 'Pakistani Rupee (PKR)', symbol: 'Rs', inflationRate: 0.25 }
]

const selectedCurrency = ref(currencies[0])
const initialAmount = ref(100000) // Default local currency deposit amount
const usdApy = 0.042 // Anywhere Finance USD Yield APY (4.2%)

// Initial USD conversion rate (Simulated baseline peg rate for visualization)
const usdExchangeRate = 1500 

// Calculations
const initialUsdEquivalent = computed(() => initialAmount.value / usdExchangeRate)

// Local bank outcome (Purchasing power loss due to inflation)
const localBankPurchasingPower = computed(() => {
  const lossFactor = 1 - selectedCurrency.value.inflationRate
  return Math.round(initialAmount.value * lossFactor)
})

const localPurchasingPowerLossPercent = computed(() => {
  return Math.round(selectedCurrency.value.inflationRate * 100)
})

// Anywhere Finance USD outcome (Holds value against inflation + earns 4.2% APY)
const anywhereUsdBalance = computed(() => {
  const usdGained = initialUsdEquivalent.value * (1 + usdApy)
  return usdGained
})

const anywhereLocalPurchasingPower = computed(() => {
  // Converted back to local purchasing power with yield earned
  return Math.round(anywhereUsdBalance.value * usdExchangeRate)
})

const anywhereNetGainLocal = computed(() => {
  return anywhereLocalPurchasingPower.value - initialAmount.value
})

const formattingCurrency = (val, symbol) => {
  return `${symbol}${Number(val).toLocaleString('en-US', { maximumFractionDigits: 0 })}`
}
</script>

<template>
  <section class="bg-slate-50 py-20 lg:py-28 font-sans text-slate-600 border-b border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Section Header -->
      <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-50 border border-emerald-200 text-xs font-bold text-emerald-800 uppercase tracking-wider font-heading">
          Inflation Defense Calculator
        </div>
        <h2 class="text-3xl sm:text-4xl lg:text-5xl font-heading font-black text-slate-950 tracking-tight leading-tight">
          Stop losing purchasing power to local currency decay
        </h2>
        <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
          See how holding local fiat in a traditional bank erodes your wealth over 12 months—and how switching to Anywhere Finance USD stablecoins protects and grows it.
        </p>
      </div>

      <!-- Interactive Calculator Card -->
      <div class="bg-white rounded-3xl border border-slate-200 shadow-sm p-6 sm:p-10 mb-16 max-w-4xl mx-auto">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8 items-center pb-8 border-b border-slate-100">
          
          <!-- Currency Selection -->
          <div class="space-y-2">
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 font-heading">Select Local Currency</label>
            <select 
              v-model="selectedCurrency"
              class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 text-slate-950 font-semibold focus:outline-none focus:ring-2 focus:ring-blue-600 transition-all"
            >
              <option v-for="curr in currencies" :key="curr.code" :value="curr">
                {{ curr.name }} (~{{ Math.round(curr.inflationRate * 100) }}% inflation)
              </option>
            </select>
          </div>

          <!-- Deposit Slider -->
          <div class="space-y-2">
            <div class="flex justify-between items-center">
              <label class="text-xs font-bold uppercase tracking-wider text-slate-500 font-heading">12-Month Savings Amount</label>
              <span class="text-lg font-bold text-slate-950 font-heading">
                {{ formattingCurrency(initialAmount, selectedCurrency.symbol) }}
              </span>
            </div>
            <input 
              type="range" 
              v-model.number="initialAmount" 
              min="10000" 
              max="1000000" 
              step="5000"
              class="w-full h-2 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-blue-600"
            />
            <div class="flex justify-between text-[11px] font-semibold text-slate-400">
              <span>{{ formattingCurrency(10000, selectedCurrency.symbol) }}</span>
              <span>{{ formattingCurrency(1000000, selectedCurrency.symbol) }}</span>
            </div>
          </div>

        </div>

        <!-- Dynamic Results Highlight Box -->
        <div class="pt-8 text-center sm:text-left flex flex-col sm:flex-row items-center justify-between gap-4">
          <div>
            <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Initial USD Equivalent Value</span>
            <p class="text-2xl font-heading font-black text-slate-950">
              ${{ Number(initialUsdEquivalent).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }} <span class="text-xs text-slate-500 font-normal">USD</span>
            </p>
          </div>
          <div class="px-4 py-2 rounded-xl bg-blue-50 border border-blue-200 text-blue-800 text-xs font-semibold text-center sm:text-right">
            Protected against {{ localPurchasingPowerLossPercent }}% local inflation + 4.2% APY Yield
          </div>
        </div>
      </div>

      <!-- Side-by-Side Comparison Cards -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto">
        
        <!-- Local Bank Card (Devaluation) -->
        <div class="bg-white rounded-3xl p-8 border border-slate-200 shadow-sm flex flex-col justify-between space-y-6 relative overflow-hidden">
          <div class="absolute top-0 right-0 bg-red-100 text-red-800 text-[10px] font-bold font-heading uppercase px-3 py-1 rounded-bl-xl">
            Purchasing Power Loss
          </div>

          <div class="space-y-4">
            <div class="w-12 h-12 rounded-2xl bg-slate-100 flex items-center justify-center text-slate-700">
              <!-- Bank Icon -->
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 21v-8.25M15.75 21v-8.25M8.25 21v-8.25M3 9l9-6 9 6m-1.5 12V10.5M4.5 21V10.5" />
              </svg>
            </div>
            <h3 class="text-2xl font-heading font-bold text-slate-950">Local Bank Account</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Keeping money in local fiat leaves your savings exposed to currency devaluation, high bank fees, and negative real interest rates.
            </p>
          </div>

          <div class="pt-6 border-t border-slate-100 space-y-3">
            <div class="flex justify-between items-center text-sm">
              <span class="text-slate-500">Value in 12 Months:</span>
              <span class="font-bold text-red-600 line-through">
                {{ formattingCurrency(localBankPurchasingPower, selectedCurrency.symbol) }}
              </span>
            </div>
            <div class="flex justify-between items-center text-sm">
              <span class="text-slate-500">Purchasing Power Lost:</span>
              <span class="font-bold text-red-600">
                -{{ localPurchasingPowerLossPercent }}%
              </span>
            </div>
          </div>
        </div>

        <!-- Anywhere Finance Card (Protected Growth) -->
        <div class="bg-white rounded-3xl p-8 border-2 border-blue-600 shadow-md flex flex-col justify-between space-y-6 relative overflow-hidden">
          <div class="absolute top-0 right-0 bg-blue-600 text-white text-[10px] font-bold font-heading uppercase px-3 py-1 rounded-bl-xl">
            Inflation Protected
          </div>

          <div class="space-y-4">
            <div class="w-12 h-12 rounded-2xl bg-blue-50 border border-blue-100 flex items-center justify-center text-blue-600">
              <!-- Shield Check Icon -->
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-6 h-6">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751A11.959 11.959 0 0112 2.714z" />
              </svg>
            </div>
            <h3 class="text-2xl font-heading font-bold text-slate-950">Anywhere Finance USD</h3>
            <p class="text-sm text-slate-600 leading-relaxed">
              Pegged 1:1 to hard USD assets. Your savings retain their real-world value while compounding interest daily.
            </p>
          </div>

          <div class="pt-6 border-t border-slate-100 space-y-3">
            <div class="flex justify-between items-center text-sm">
              <span class="text-slate-500">Value in 12 Months:</span>
              <span class="font-bold text-slate-950">
                ${{ Number(anywhereUsdBalance).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }} USD
              </span>
            </div>
            <div class="flex justify-between items-center text-sm">
              <span class="text-slate-500">Real Wealth Gain:</span>
              <span class="font-bold text-emerald-600 flex items-center gap-1">
                +4.2% Yield + Inflation Hedge
              </span>
            </div>
          </div>
        </div>

      </div>

    </div>
  </section>
</template>