<script lang="ts">
  // Products page
</script>

<div class="relative flex flex-col items-center px-4 sm:px-6 md:px-12 pt-12 sm:pt-16 pb-16 md:pb-24 max-w-7xl mx-auto">
  <!-- Title -->
  <div class="text-center max-w-3xl mx-auto space-y-3 md:space-y-4 mb-12 md:mb-16 animate-fade-in">
    <span class="text-brand-green font-semibold uppercase tracking-widest text-xs">Our Apothecary</span>
    <h1 class="font-serif text-3xl sm:text-4xl md:text-6xl font-bold text-brand-dark">Proven Herbal Formulations</h1>
    <p class="text-gray-600 text-xs sm:text-base md:text-lg px-4">
      Explore our specialized herbal remedies prepared with handpicked native herbs, organic roots, and pure natural extracts.
    </p>
  </div>

  <!-- Products Grid -->
  <div class="grid grid-cols-1 md:grid-cols-2 gap-8 md:gap-12 w-full max-w-5xl">
    
    <!-- Lady Kila Product Card -->
    <div class="bg-white rounded-2xl md:rounded-3xl border border-gray-100 shadow-xl overflow-hidden hover:shadow-2xl hover:translate-y-[-8px] transition duration-300 flex flex-col justify-between">
      <!-- Media Header -->
      <div class="bg-brand-gold/10 p-4 sm:p-6 md:p-8 flex justify-center items-center relative min-h-[220px] sm:min-h-[280px] md:min-h-[320px] group">
        <img 
          src="/lk500.png" 
          class="h-40 sm:h-56 md:h-64 lg:h-72 object-contain select-none transition duration-500 group-hover:scale-105" 
          draggable="false" 
          alt="Lady Kila Herbal Honey"
        />
        <span class="absolute top-3 left-3 sm:top-4 sm:left-4 bg-brand-gold text-white text-[10px] sm:text-xs font-semibold px-2.5 sm:px-3 py-1 rounded-full uppercase tracking-wider">Female Health & Balance</span>
      </div>
      
      <!-- Content Body -->
      <div class="p-4 sm:p-6 md:p-8 space-y-4 md:space-y-6 flex-grow flex flex-col justify-between">
        <div class="space-y-3 md:space-y-4 text-left">
          <div class="flex items-center gap-2">
            <div class="flex text-brand-gold text-xs md:text-sm">★★★★★</div>
            <span class="text-gray-400 text-xs">(48 Reviews)</span>
          </div>
          <h2 class="font-serif text-lg sm:text-2xl md:text-3xl font-bold text-brand-dark">The Lady Kila Herbal Honey</h2>
          <p class="text-gray-500 text-xs sm:text-sm leading-relaxed">
            Formulated from pure natural honey infused with organic roots and leaves specifically chosen to support women's cycle regulation, soothe cramp discomfort, balance hormones, and restore radiant energy.
          </p>
          <ul class="text-[10px] sm:text-xs text-gray-500 space-y-1 md:space-y-1.5 list-disc pl-5">
            <li>Relieves menstrual cramps & pain</li>
            <li>Supports cycle regularity & balance</li>
            <li>Restores natural systemic energy</li>
            <li>100% natural organic honey base</li>
          </ul>
        </div>

        <div class="pt-4 md:pt-6 border-t border-gray-100 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 md:gap-4">
          <span class="text-brand-dark font-semibold text-xs md:text-sm">Sizes: 100ml - 1000ml</span>
          <a 
            href="/product/lady_kila" 
            class="bg-brand-gold hover:bg-brand-green text-white px-4 md:px-5 py-2 md:py-2.5 rounded-lg md:rounded-xl text-xs font-bold transition duration-300 uppercase tracking-wider whitespace-nowrap"
          >
            View Sizes & Info
          </a>
        </div>
      </div>
    </div>

    <!-- Opa Eyin Product Card -->
    <div class="bg-white rounded-2xl md:rounded-3xl border border-gray-100 shadow-xl overflow-hidden hover:shadow-2xl hover:translate-y-[-8px] transition duration-300 flex flex-col justify-between">
      <!-- Media Header -->
      <div class="bg-brand-green/10 p-4 sm:p-6 md:p-8 flex justify-center items-center relative min-h-[220px] sm:min-h-[280px] md:min-h-[320px] group">
        <img 
          src="/AO500.png" 
          class="h-40 sm:h-56 md:h-64 lg:h-72 object-contain select-none transition duration-500 group-hover:scale-105" 
          draggable="false" 
          alt="Ale & Opa-Eyin Bitters"
        />
        <span class="absolute top-3 left-3 sm:top-4 sm:left-4 bg-brand-green text-white text-[10px] sm:text-xs font-semibold px-2.5 sm:px-3 py-1 rounded-full uppercase tracking-wider">Pain Relief & Stamina</span>
      </div>
      
      <!-- Content Body -->
      <div class="p-4 sm:p-6 md:p-8 space-y-4 md:space-y-6 flex-grow flex flex-col justify-between">
        <div class="space-y-3 md:space-y-4 text-left">
          <div class="flex items-center gap-2">
            <div class="flex text-brand-gold text-xs md:text-sm">★★★★★</div>
            <span class="text-gray-400 text-xs">(64 Reviews)</span>
          </div>
          <h2 class="font-serif text-lg sm:text-2xl md:text-3xl font-bold text-brand-dark">The Ale & Opa-Eyin Bitters</h2>
          <p class="text-gray-500 text-xs sm:text-sm leading-relaxed">
            A traditional Nigerian botanical mixture engineered to relieve chronic waist pain, backbone aches, intestinal congestion, and overall bodily fatigue. Restores masculine and feminine stamina safely.
          </p>
          <ul class="text-[10px] sm:text-xs text-gray-500 space-y-1 md:space-y-1.5 list-disc pl-5">
            <li>Relieves chronic back & waist pain</li>
            <li>Promotes digestive colon cleansing</li>
            <li>Boosts natural physical stamina</li>
            <li>Brewed from active root extracts</li>
          </ul>
        </div>

        <div class="pt-4 md:pt-6 border-t border-gray-100 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-3 md:gap-4">
          <span class="text-brand-dark font-semibold text-xs md:text-sm">Sizes: 100ml - 1000ml</span>
          <a 
            href="/product/opa_eyin" 
            class="bg-brand-green hover:bg-brand-dark text-white px-4 md:px-5 py-2 md:py-2.5 rounded-lg md:rounded-xl text-xs font-bold transition duration-300 uppercase tracking-wider whitespace-nowrap"
          >
            View Sizes & Info
          </a>
        </div>
      </div>
    </div>

  </div>
</div>
