<script lang="ts">
  // About Page script
  let faqOpen = $state([false, false, false, false]);

  function toggleFaq(index: number) {
    faqOpen[index] = !faqOpen[index];
  }
</script>

<div class="relative min-h-screen bg-cream overflow-hidden pb-8 sm:pb-12">
  <!-- Top Decorative Blur -->
  <div class="absolute top-0 right-1/4 w-[40vw] h-[40vw] bg-brand-mint rounded-full filter blur-[120px] opacity-40 -z-10"></div>

  <section class="max-w-6xl mx-auto px-4 sm:px-6 md:px-12 pt-12 sm:pt-16 pb-16 md:pb-20">
    <!-- Header -->
    <div class="text-center max-w-2xl mx-auto space-y-3 md:space-y-4 mb-12 md:mb-16 animate-fade-in">
      <span class="text-brand-green font-semibold uppercase tracking-widest text-xs">Our Heritage</span>
      <h1 class="font-serif text-3xl sm:text-4xl md:text-6xl font-bold text-brand-dark">About Habby Herbal's</h1>
      <div class="w-16 h-1 bg-brand-gold mx-auto rounded-full mt-2"></div>
      <p class="text-gray-600 font-light text-sm sm:text-base md:text-lg px-4">
        Bridging the gap between age-old traditional Yoruba botanical knowledge and modern lifestyle wellness.
      </p>
    </div>

    <!-- Split Story -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 md:gap-12 lg:gap-20 items-center">
      <div class="lg:col-span-5 relative">
        <div class="bg-white/70 p-4 sm:p-6 md:p-10 rounded-2xl md:rounded-[2rem] border border-white/50 shadow-2xl relative">
          <img src="/logo.png" alt="Habby Herbal Seal" class="w-48 sm:w-64 md:w-80 object-contain mx-auto" />
        </div>
        <!-- Decorative leaf -->
        <div class="absolute -bottom-8 -left-8 w-24 animate-[float_6s_ease-in-out_infinite] opacity-35">
          <img src="/lf.png" alt="leaf" class="w-full h-auto" />
        </div>
      </div>

      <div class="lg:col-span-7 space-y-4 md:space-y-6 text-left">
        <h2 class="font-serif text-xl sm:text-2xl md:text-3xl font-bold text-brand-dark">"We Care, God Heals"</h2>
        <p class="text-gray-600 text-xs sm:text-sm md:text-base leading-relaxed font-light">
          At Habby Herbal's, we believe that nature is the ultimate pharmacy. Our journey began years ago with a simple mission: to make authentic, highly effective native organic formulations accessible to everyone, safely and cleanly.
        </p>
        <p class="text-gray-600 text-xs sm:text-sm md:text-base leading-relaxed font-light">
          We specialize in formulating potent mixtures from carefully harvested roots, tree barks, leaves, and pure organic honey. Our two main flagships—<strong>The Habby Lady Kila Herbal Honey</strong> and <strong>The Ale & Opa-Eyin Bitters</strong>—have helped thousands of people naturally restore men's vitality and libido, and eliminate chronic pain.
        </p>
        
        <!-- Core Pillars List -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 md:gap-6 pt-2 md:pt-4">
          <div class="flex gap-3">
            <span class="text-brand-green text-xl font-bold shrink-0">✓</span>
            <div>
              <h4 class="font-serif font-bold text-brand-dark text-sm">Hygienically Prepared</h4>
              <p class="text-gray-500 text-xs mt-1 leading-normal">
                All ingredients are thoroughly washed, boiled, and sealed under strict safety conditions.
              </p>
            </div>
          </div>
          <div class="flex gap-3">
            <span class="text-brand-green text-xl font-bold shrink-0">✓</span>
            <div>
              <h4 class="font-serif font-bold text-brand-dark text-sm">Ethically Harvested</h4>
              <p class="text-gray-500 text-xs mt-1 leading-normal">
                We work directly with local farmers in southwestern Nigeria to source mature, active medicinal roots.
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Standards and Safety section -->
  <section class="bg-brand-mint/40 py-12 md:py-20 border-y border-brand-green/10">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 md:px-12">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 md:gap-12 items-center">
        <div class="text-left space-y-4 md:space-y-6">
          <span class="text-brand-green font-bold text-xs uppercase tracking-wider">Quality Assurance</span>
          <h2 class="font-serif text-2xl sm:text-3xl md:text-4xl font-bold text-brand-dark">Prepared With Utmost Care</h2>
          <p class="text-gray-600 text-xs sm:text-sm md:text-base leading-relaxed font-light">
            One of the biggest concerns with herbal remedies is safety and dosage standardization. We have solved this. Every single batch of our bitters and herbal honeys undergoes strict temperature control and filtration processes.
          </p>
          <p class="text-gray-600 text-xs sm:text-sm md:text-base leading-relaxed font-light">
            We ensure our formulations contain exact concentrations of active ingredients, protecting your liver and kidneys while providing targeted, fast-acting relief for the targeted disease.
          </p>
        </div>

        <!-- Infographics -->
        <div class="grid grid-cols-2 gap-3 md:gap-4">
          <div class="bg-white p-4 sm:p-6 rounded-lg md:rounded-2xl border border-gray-100 shadow text-center space-y-2">
            <span class="text-2xl md:text-3xl">🍃</span>
            <h4 class="font-serif font-bold text-brand-dark text-xs md:text-sm">100% Organic</h4>
            <p class="text-gray-400 text-[10px] sm:text-xs">Zero chemicals or preservatives added.</p>
          </div>
          <div class="bg-white p-4 sm:p-6 rounded-lg md:rounded-2xl border border-gray-100 shadow text-center space-y-2">
            <span class="text-2xl md:text-3xl">🍯</span>
            <h4 class="font-serif font-bold text-brand-dark text-xs md:text-sm">Pure Honey Base</h4>
            <p class="text-gray-400 text-[10px] sm:text-xs">Only natural wild honey utilized.</p>
          </div>
          <div class="bg-white p-4 sm:p-6 rounded-lg md:rounded-2xl border border-gray-100 shadow text-center space-y-2">
            <span class="text-2xl md:text-3xl">🔒</span>
            <h4 class="font-serif font-bold text-brand-dark text-xs md:text-sm">Safe Dosage</h4>
            <p class="text-gray-400 text-[10px] sm:text-xs">Clear instructions with every single purchase.</p>
          </div>
          <div class="bg-white p-4 sm:p-6 rounded-lg md:rounded-2xl border border-gray-100 shadow text-center space-y-2">
            <span class="text-2xl md:text-3xl">🚀</span>
            <h4 class="font-serif font-bold text-brand-dark text-xs md:text-sm">Proven Efficacy</h4>
            <p class="text-gray-400 text-[10px] sm:text-xs">95%+ customer satisfaction rate.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- FAQ Accordion -->
  <section class="max-w-4xl mx-auto px-4 sm:px-6 pt-16 md:pt-24 pb-8 md:pb-12">
    <div class="text-center space-y-3 md:space-y-4 mb-12">
      <span class="text-brand-green font-semibold uppercase tracking-wider text-xs">Got Questions?</span>
      <h2 class="font-serif text-2xl sm:text-3xl md:text-4xl font-bold text-brand-dark">Frequently Asked Questions</h2>
      <p class="text-gray-500 text-xs sm:text-sm px-4">Find answers to quick inquiries about our products and ordering methods.</p>
    </div>

    <!-- FAQ Items -->
    <div class="space-y-3 md:space-y-4 text-left">
      <!-- Item 1 -->
      <div class="bg-white rounded-lg md:rounded-2xl border border-gray-100 shadow-sm overflow-hidden transition duration-300">
        <button 
          onclick={() => toggleFaq(0)} 
          class="w-full px-4 sm:px-6 py-4 md:py-5 flex items-center justify-between text-left font-serif font-bold text-sm md:text-base text-brand-dark hover:text-brand-green transition duration-200"
        >
          <span>Are your herbal mixtures safe for everyone?</span>
          <span class="text-lg text-brand-green">{faqOpen[0] ? '−' : '+'}</span>
        </button>
        {#if faqOpen[0]}
          <div class="px-4 sm:px-6 pb-4 md:pb-5 text-gray-500 text-xs md:text-sm leading-relaxed font-light border-t border-gray-50 pt-4 animate-fade-in">
            Our products are formulated from natural forest roots and herbs and are generally safe. However, due to the active uterine cleansing properties, they are <strong>NOT suitable for pregnant or breastfeeding women</strong>. We advise everyone to strictly adhere to the recommended dosages.
          </div>
        {/if}
      </div>

      <!-- Item 2 -->
      <div class="bg-white rounded-lg md:rounded-2xl border border-gray-100 shadow-sm overflow-hidden transition duration-300">
        <button 
          onclick={() => toggleFaq(1)} 
          class="w-full px-4 sm:px-6 py-4 md:py-5 flex items-center justify-between text-left font-serif font-bold text-sm md:text-base text-brand-dark hover:text-brand-green transition duration-200"
        >
          <span>How fast can I expect to feel results?</span>
          <span class="text-lg text-brand-green">{faqOpen[1] ? '−' : '+'}</span>
        </button>
        {#if faqOpen[1]}
          <div class="px-4 sm:px-6 pb-4 md:pb-5 text-gray-500 text-xs md:text-sm leading-relaxed font-light border-t border-gray-50 pt-4 animate-fade-in">
            For the Ale & Opa-Eyin Bitters, many customers report relief from waist pain within 3 to 5 days of regular dosage. For Habby Lady Kila Herbal Honey, improvements in stamina, libido, and sexual performance are typically felt within 7 to 14 days of consistent daily use.
          </div>
        {/if}
      </div>

      <!-- Item 3 -->
      <div class="bg-white rounded-2xl border border-gray-100 shadow-sm overflow-hidden transition duration-300">
        <button 
          onclick={() => toggleFaq(2)} 
          class="w-full px-6 py-5 flex items-center justify-between text-left font-serif font-bold text-brand-dark hover:text-brand-green transition duration-200"
        >
          <span>How can I place an order since there is no checkout?</span>
          <span class="text-lg text-brand-green">{faqOpen[2] ? '−' : '+'}</span>
        </button>
        {#if faqOpen[2]}
          <div class="px-6 pb-5 text-gray-500 text-sm leading-relaxed font-light border-t border-gray-50 pt-4 animate-fade-in">
            To ensure personalized dosage guidance, we process orders directly through <strong>WhatsApp</strong> or our <strong>Contact Inquiry Form</strong>. You can click the "Order via WhatsApp" button on any product detail page, which will pre-fill an inquiry. We will then coordinate shipping details and payment directly.
          </div>
        {/if}
      </div>

      <!-- Item 4 -->
      <div class="bg-white rounded-2xl border border-gray-100 shadow-sm overflow-hidden transition duration-300">
        <button 
          onclick={() => toggleFaq(3)} 
          class="w-full px-6 py-5 flex items-center justify-between text-left font-serif font-bold text-brand-dark hover:text-brand-green transition duration-200"
        >
          <span>Do you ship nationwide or internationally?</span>
          <span class="text-lg text-brand-green">{faqOpen[3] ? '−' : '+'}</span>
        </button>
        {#if faqOpen[3]}
          <div class="px-6 pb-5 text-gray-500 text-sm leading-relaxed font-light border-t border-gray-50 pt-4 animate-fade-in">
            Yes, we provide nationwide door-to-door delivery across all states in Nigeria using reliable courier partners. We also accommodate international bulk shipping. Shipping costs vary depending on location and order volume.
          </div>
        {/if}
      </div>
    </div>
  </section>
</div>
