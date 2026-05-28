<script lang="ts">
  // Home page script
</script>

<div class="relative min-h-screen bg-cream overflow-hidden">
  <!-- Decorative Hero Background Ornaments -->
  <div class="absolute top-0 right-0 w-[50vw] h-[50vw] bg-brand-mint rounded-full filter blur-[120px] opacity-60 -z-10 translate-x-1/3 -translate-y-1/3"></div>
  <div class="absolute bottom-20 left-0 w-[40vw] h-[40vw] bg-brand-sage/10 rounded-full filter blur-[100px] opacity-50 -z-10 -translate-x-1/4"></div>

  <!-- Hero Section -->
  <section class="min-h-screen px-4 sm:px-6 md:px-12 flex items-center justify-center text-center pt-16 md:pt-0">
    <div class="w-full max-w-3xl z-10 flex flex-col items-center gap-3 md:gap-4">

      <!-- Floating Leaf Image -->
      <div class="w-[50vw] md:w-[280px] lg:w-[320px] pointer-events-none select-none animate-float">
        <img src="/lf.png" alt="Habby Herbal leaf" class="w-full h-auto object-contain" />
      </div>

      <!-- Title sits directly below the leaf -->
      <h1 class="text-[11vw] sm:text-[10vw] md:text-[6.5rem] lg:text-[7rem] leading-none text-center select-none animate-fade-in font-serif">
        <span class="text-brand-dark font-semibold tracking-tight">Habby</span>
        <span class="text-brand-green font-semibold tracking-tight"> Herbal</span>
      </h1>

      <!-- Tagline -->
      <p class="text-gray-500 text-xs sm:text-sm md:text-base font-light max-w-md leading-relaxed px-2">
        Ancient botanical wisdom, naturally formulated for modern healing.
      </p>

      <!-- CTA Button -->
      <a
        href="/product"
        class="mt-1 md:mt-2 inline-block bg-brand-green text-white hover:bg-brand-dark px-6 sm:px-8 md:px-10 py-3 md:py-4 rounded-lg md:rounded-2xl shadow-xl shadow-brand-green/20 text-center font-bold transition duration-300 tracking-wider text-sm md:text-base hover:scale-105"
      >
        We Care, God Heals
      </a>

    </div>
  </section>

  <!-- Value Proposition Section -->
  <section class="bg-brand-mint/40 py-12 md:py-20 border-y border-brand-green/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 md:px-12 text-center">
      <div class="max-w-3xl mx-auto space-y-3 md:space-y-4 mb-12 md:mb-16">
        <h2 class="font-serif text-3xl sm:text-4xl md:text-5xl font-bold text-brand-dark">Our Pillars of Natural Health</h2>
        <div class="w-24 h-1 bg-brand-green mx-auto rounded-full"></div>
        <p class="text-gray-600 text-sm sm:text-base md:text-lg px-4">
          We combine ancient botanical secrets with strict quality controls to give you powerful remedies that work with your body's self-healing mechanisms.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 md:gap-8">
        <!-- Card 1 -->
        <div class="bg-white p-6 sm:p-8 rounded-2xl md:rounded-3xl border border-gray-100 shadow-lg shadow-gray-200/50 hover:translate-y-[-8px] transition duration-300 text-left space-y-4">
          <div class="w-12 h-12 bg-brand-green/10 text-brand-green rounded-xl flex items-center justify-center flex-shrink-0">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 9.172V5L8 4z" />
            </svg>
          </div>
          <h3 class="font-serif text-lg md:text-xl font-bold text-brand-dark">100% Pure Botanical Extracts</h3>
          <p class="text-gray-500 text-sm leading-relaxed">
            No preservatives, no chemicals, no synthetic additions. Only pure forest roots, bark, and honey selected by expert herbalists.
          </p>
        </div>

        <!-- Card 2 -->
        <div class="bg-white p-6 sm:p-8 rounded-2xl md:rounded-3xl border border-gray-100 shadow-lg shadow-gray-200/50 hover:translate-y-[-8px] transition duration-300 text-left space-y-4">
          <div class="w-12 h-12 bg-brand-green/10 text-brand-green rounded-xl flex items-center justify-center flex-shrink-0">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
            </svg>
          </div>
          <h3 class="font-serif text-lg md:text-xl font-bold text-brand-dark">Safe & Standardized Recipes</h3>
          <p class="text-gray-500 text-sm leading-relaxed">
            Prepared under clean conditions to guarantee exact ratios and dosage protocols that prevent adverse reactions while maximizing efficacy.
          </p>
        </div>

        <!-- Card 3 -->
        <div class="bg-white p-6 sm:p-8 rounded-2xl md:rounded-3xl border border-gray-100 shadow-lg shadow-gray-200/50 hover:translate-y-[-8px] transition duration-300 text-left space-y-4">
          <div class="w-12 h-12 bg-brand-green/10 text-brand-green rounded-xl flex items-center justify-center flex-shrink-0">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
            </svg>
          </div>
          <h3 class="font-serif text-lg md:text-xl font-bold text-brand-dark">Holistic Well-being First</h3>
          <p class="text-gray-500 text-sm leading-relaxed">
            Our mixtures do not just treat symptoms; they cleanse the digestive system, balance hormones, and improve target organ vitality.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- Curated Product Showcase -->
  <section class="max-w-7xl mx-auto px-4 sm:px-6 md:px-12 py-16 md:py-24">
    <div class="text-center max-w-2xl mx-auto space-y-3 md:space-y-4 mb-12 md:mb-16">
      <span class="text-brand-green font-semibold uppercase tracking-wider text-xs">Premium Range</span>
      <h2 class="font-serif text-3xl sm:text-4xl md:text-5xl font-bold text-brand-dark">Our Signature Remedies</h2>
      <p class="text-gray-500 text-xs sm:text-sm px-4">Traditionally brewed mixtures targeting major health complications.</p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-8 md:gap-12 max-w-5xl mx-auto">
      <!-- Product Card 1: Lady Kila -->
      <div class="bg-white rounded-2xl md:rounded-3xl overflow-hidden border border-gray-100 shadow-xl hover:shadow-2xl transition duration-300 flex flex-col">
        <div class="bg-brand-gold/10 p-4 sm:p-6 md:p-8 flex justify-center relative group min-h-[200px] sm:min-h-[250px] md:min-h-[300px] items-center">
          <img src="/lk500.png" alt="Habby Lady Kila Honey" class="h-40 sm:h-52 md:h-64 object-contain transition duration-500 group-hover:scale-105" />
          <span class="absolute top-3 left-3 sm:top-4 sm:left-4 bg-brand-gold text-white text-[10px] sm:text-xs font-semibold px-2.5 sm:px-3 py-1 rounded-full uppercase tracking-wider">Men's Libido & Performance</span>
        </div>
        <div class="p-4 sm:p-6 md:p-8 flex-grow flex flex-col justify-between space-y-4 md:space-y-6">
          <div class="space-y-2 md:space-y-3">
            <h3 class="font-serif text-lg sm:text-xl md:text-2xl font-bold text-brand-dark">Habby Lady Kila</h3>
            <p class="text-gray-500 text-xs sm:text-sm leading-relaxed">
              Our signature herbal honey formulation designed to naturally boost men's libido, increase physical stamina, and optimize sexual performance.
            </p>
          </div>
          <div class="flex items-center justify-between pt-3 md:pt-4 border-t border-gray-100">
            <span class="text-gray-400 text-xs font-medium uppercase tracking-wider">100ml - 1000ml</span>
            <a 
              href="/product/lady_kila" 
              class="text-brand-green hover:text-brand-dark text-xs sm:text-sm font-semibold tracking-wide flex items-center gap-1 group"
            >
              Learn More
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 transform transition-transform group-hover:translate-x-1" viewBox="0 0 20 20" fill="currentColor">
                <path fill-rule="evenodd" d="M7.293 14.707a1 1 0 010-1.414L10.586 10 7.293 6.707a1 1 0 011.414-1.414l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414 0z" clip-rule="evenodd" />
              </svg>
            </a>
          </div>
        </div>
      </div>

      <!-- Product Card 2: Ale & Opa-Eyin -->
      <div class="bg-white rounded-2xl md:rounded-3xl overflow-hidden border border-gray-100 shadow-xl hover:shadow-2xl transition duration-300 flex flex-col">
        <div class="bg-brand-green/10 p-4 sm:p-6 md:p-8 flex justify-center relative group min-h-[200px] sm:min-h-[250px] md:min-h-[300px] items-center">
          <img src="/AO500.png" alt="Ale & Opa-Eyin Bitters" class="h-40 sm:h-52 md:h-64 object-contain transition duration-500 group-hover:scale-105" />
          <span class="absolute top-3 left-3 sm:top-4 sm:left-4 bg-brand-green text-white text-[10px] sm:text-xs font-semibold px-2.5 sm:px-3 py-1 rounded-full uppercase tracking-wider">Vitality & Pain Relief</span>
        </div>
        <div class="p-4 sm:p-6 md:p-8 flex-grow flex flex-col justify-between space-y-4 md:space-y-6">
          <div class="space-y-2 md:space-y-3">
            <h3 class="font-serif text-lg sm:text-xl md:text-2xl font-bold text-brand-dark">The Ale & Opa-Eyin Bitters</h3>
            <p class="text-gray-500 text-xs sm:text-sm leading-relaxed">
              A traditional Yoruba recipe designed to provide fast, long-lasting relief from severe waist and spinal pain, colon congestion, and low body stamina.
            </p>
          </div>
          <div class="flex items-center justify-between pt-3 md:pt-4 border-t border-gray-100">
            <span class="text-gray-400 text-xs font-medium uppercase tracking-wider">100ml - 1000ml</span>
            <a 
              href="/product/opa_eyin" 
              class="text-brand-green hover:text-brand-dark text-xs sm:text-sm font-semibold tracking-wide flex items-center gap-1 group"
            >
              Learn More
              <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 transform transition-transform group-hover:translate-x-1" viewBox="0 0 20 20" fill="currentColor">
                <path fill-rule="evenodd" d="M7.293 14.707a1 1 0 010-1.414L10.586 10 7.293 6.707a1 1 0 011.414-1.414l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414 0z" clip-rule="evenodd" />
              </svg>
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Testimonials Summary Banner -->
  <section class="bg-brand-green text-white py-12 md:py-20 relative overflow-hidden">
    <div class="absolute inset-0 opacity-10 flex items-center justify-center">
      <img src="/logo.png" alt="Habby Herbal Background Logo" class="w-[400px] md:w-[600px] max-w-none object-contain pointer-events-none" />
    </div>
    
    <div class="max-w-4xl mx-auto px-4 sm:px-6 text-center relative z-10 space-y-6 md:space-y-8">
      <span class="text-brand-gold font-semibold uppercase tracking-widest text-xs">Healing Testimonies</span>
      
      <div class="space-y-3 md:space-y-4">
        <p class="font-serif italic text-lg sm:text-xl md:text-3xl leading-relaxed px-4">
          "I had suffered from chronic waist pain for over two years, making it impossible to sit at work. Within one week of taking the Opa-Eyin Bitters, the pain was completely gone. I cannot recommend this enough!"
        </p>
        <div>
          <h4 class="font-bold text-base md:text-lg text-brand-gold mt-4">Akinwumi O.</h4>
          <p class="text-brand-mint/70 text-xs">Lagos, Verified Customer</p>
        </div>
      </div>

      <div class="flex justify-center gap-4 pt-2 md:pt-4">
        <a 
          href="/reviews" 
          class="bg-white text-brand-dark hover:bg-brand-gold hover:text-white px-5 sm:px-6 py-2.5 md:py-3 rounded-lg md:rounded-xl font-semibold text-xs sm:text-sm transition"
        >
          Read More Testimonials
        </a>
      </div>
    </div>
  </section>

  <!-- Trust Motto Section -->
  <section class="max-w-7xl mx-auto px-4 sm:px-6 md:px-12 py-16 md:py-24 text-center">
    <div class="max-w-4xl mx-auto p-6 sm:p-8 md:p-12 lg:p-16 bg-white border border-gray-100 rounded-xl md:rounded-[2rem] shadow-2xl relative overflow-hidden flex flex-col items-center">
      <!-- Leaf Deco -->
      <div class="absolute -bottom-16 -right-16 w-48 opacity-10">
        <img src="/lf.png" alt="leaf" />
      </div>

      <span class="text-brand-green font-bold text-xs tracking-widest uppercase mb-3 md:mb-4">Our Direct Pledge</span>
      <h2 class="font-serif text-2xl sm:text-3xl md:text-5xl font-extrabold text-brand-dark max-w-2xl leading-tight px-4">
        "We Care, God Heals"
      </h2>
      <p class="text-gray-500 text-xs sm:text-sm md:text-base leading-relaxed max-w-2xl mt-3 md:mt-4 px-4">
        We pour our heart, expertise, and natural resources into every herbal formulation to guarantee safety and wellness. Join thousands of satisfied customers who have recovered their health through natural means.
      </p>

      <a 
        href="/contact" 
        class="mt-6 md:mt-8 bg-brand-green text-white hover:bg-brand-dark px-6 sm:px-8 py-2.5 md:py-3.5 rounded-lg md:rounded-xl font-semibold shadow-md transition tracking-wider text-xs md:text-sm"
      >
        Inquire / Reach Out Today
      </a>
    </div>
  </section>
</div>

