<script lang="ts">
  const products = [
    { id: 1, volume: "100ml", price: "₦2,000", img: "/AO500.png", alt: "opa eyin 100 ml" },
    { id: 2, volume: "250ml", price: "₦4,000", img: "/AO500.png", alt: "opa eyin 250 ml" },
    { id: 3, volume: "500ml", price: "₦7,000", img: "/AO500.png", alt: "opa eyin 500 ml" },
    { id: 4, volume: "1000ml", price: "₦12,500", img: "/AO500.png", alt: "opa eyin 1000 ml" },
  ];

  let selectedIndex = $state(2); // Default to 500ml
  let selected = $derived(products[selectedIndex]);

  // Construct WhatsApp text message
  let whatsappUrl = $derived(() => {
    const text = encodeURIComponent(`Hello Habby Herbal's, I am interested in ordering the Ale & Opa-Eyin Bitters (${selected.volume}) for ${selected.price}. Please guide me on payment and delivery.`);
    return `https://wa.me/2348031234567?text=${text}`;
  });

  // Construct Contact Page URL
  let contactUrl = $derived(() => {
    return `/contact?product=Ale%20%26%20Opa-Eyin%20Bitters&volume=${selected.volume}`;
  });
</script>

<div class="max-w-7xl mx-auto px-6 md:px-12 py-12">
  <!-- Back navigation -->
  <a href="/product" class="inline-flex items-center gap-2 text-brand-green hover:text-brand-dark transition-colors font-medium text-sm mb-10 group">
    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4 transform transition-transform group-hover:-translate-x-1" viewBox="0 0 20 20" fill="currentColor">
      <path fill-rule="evenodd" d="M9.707 16.707a1 1 0 01-1.414 0l-6-6a1 1 0 010-1.414l6-6a1 1 0 011.414 1.414L5.414 9H17a1 1 0 110 2H5.414l4.293 4.293a1 1 0 010 1.414z" clip-rule="evenodd" />
    </svg>
    Back to Catalog
  </a>

  <!-- Grid Details -->
  <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
    
    <!-- Left: Image Showcase -->
    <div class="lg:col-span-5 flex flex-col items-center">
      <div class="bg-white border border-gray-100 rounded-3xl p-8 shadow-xl relative w-full flex justify-center items-center min-h-[350px] md:min-h-[450px]">
        <img
          class="h-64 md:h-96 object-contain rounded-2xl select-none transition-all duration-300 transform hover:scale-105"
          src={selected.img}
          alt={selected.alt}
          draggable="false"
        />
        <!-- Category Badge -->
        <span class="absolute top-4 left-4 bg-brand-green text-white text-[10px] font-bold px-3 py-1.5 rounded-full uppercase tracking-wider">
          Traditional formula
        </span>
      </div>
      <!-- Mini Gallery/Selector -->
      <div class="flex gap-4 mt-6">
        {#each products as item, index}
          <button 
            onclick={() => selectedIndex = index}
            class="w-16 h-16 rounded-xl border-2 flex items-center justify-center p-2 bg-white transition duration-200 {selectedIndex === index ? 'border-brand-green shadow' : 'border-gray-200 hover:border-brand-green/50'}"
          >
            <span class="text-[10px] font-bold text-gray-600">{item.volume}</span>
          </button>
        {/each}
      </div>
    </div>

    <!-- Right: Product Information -->
    <div class="lg:col-span-7 space-y-8 text-left">
      <div class="space-y-3">
        <div class="flex items-center gap-3">
          <span class="text-xs font-semibold bg-brand-green/10 text-brand-green px-3 py-1 rounded-full uppercase tracking-wider">Vitality & Pain Relief</span>
          <div class="flex text-brand-gold text-sm">★★★★★</div>
          <span class="text-gray-400 text-xs">(64 reviews)</span>
        </div>
        <h1 class="font-serif text-4xl md:text-5xl font-extrabold text-brand-dark leading-tight">The Ale & Opa-Eyin Bitters</h1>
        <p class="text-brand-green font-serif text-3xl font-bold mt-2">{selected.price}</p>
      </div>

      <!-- Quick description -->
      <div class="space-y-4 text-gray-600 leading-relaxed font-light">
        <p>
          Ale & Opa-Eyin Bitters is an authentic, premium herbal recipe derived from native barks and roots. Translating literally to "night-time vitality and back relief," this formula is highly valued for treating chronic lower back strain, cleansing the intestinal tract, and restoring healthy body metabolism.
        </p>
      </div>

      <!-- Size Selector -->
      <div class="space-y-3">
        <span class="text-xs font-bold text-gray-700 uppercase tracking-widest block">Select Volume:</span>
        <div class="flex flex-wrap gap-3">
          {#each products as item, index}
            <button
              onclick={() => selectedIndex = index}
              class="px-5 py-3 rounded-xl border-2 font-semibold text-sm transition duration-200 flex flex-col items-center min-w-[80px] {selectedIndex === index ? 'border-brand-green bg-brand-green/5 text-brand-dark' : 'border-gray-200 hover:border-brand-green/40 text-gray-500 bg-white'}"
            >
              <span>{item.volume}</span>
              <span class="text-xs font-normal text-gray-400 mt-0.5">{item.price}</span>
            </button>
          {/each}
        </div>
      </div>

      <!-- Benefits -->
      <div class="space-y-4 bg-white border border-gray-100 p-6 rounded-2xl shadow-sm">
        <h3 class="font-serif font-bold text-lg text-brand-dark">Key Benefits</h3>
        <ul class="space-y-3 text-sm text-gray-600">
          <li class="flex items-start gap-3">
            <span class="text-brand-green shrink-0 mt-1">✔</span>
            <span><strong>Waist & Spinal Relief:</strong> Relieves persistent waist aches, backbone soreness, and muscular stiffness.</span>
          </li>
          <li class="flex items-start gap-3">
            <span class="text-brand-green shrink-0 mt-1">✔</span>
            <span><strong>Colon & Internal Cleansing:</strong> Flushes toxic accumulations from the intestinal tract to alleviate constipation and bloat.</span>
          </li>
          <li class="flex items-start gap-3">
            <span class="text-brand-green shrink-0 mt-1">✔</span>
            <span><strong>Stamina & Vitality:</strong> Recharges physical energy levels and general body metabolism for both men and women.</span>
          </li>
          <li class="flex items-start gap-3">
            <span class="text-brand-green shrink-0 mt-1">✔</span>
            <span><strong>Anti-inflammatory:</strong> Prepared with bioactive tree barks that fight systemic swelling and join aches.</span>
          </li>
        </ul>
      </div>

      <!-- Dosage instructions -->
      <div class="space-y-4">
        <h3 class="font-serif font-bold text-lg text-brand-dark">Recommended Dosage</h3>
        <p class="text-sm text-gray-600 leading-relaxed font-light">
          Take <strong>one (1) small shot glass (approx. 30ml)</strong> once daily, preferably at night before retiring, or in the morning. Dilute with warm water if desired.
        </p>
        <div class="bg-red-50 border-l-4 border-red-500 p-4 rounded-r-xl">
          <p class="text-xs text-red-800 leading-normal">
            <strong>CAUTION:</strong> Not suitable for pregnant women or children under the age of 12. Drink responsibly.
          </p>
        </div>
      </div>

      <!-- Checkout / Action buttons -->
      <div class="flex flex-col sm:flex-row gap-4 pt-4 border-t border-gray-100">
        <a
          href={whatsappUrl()}
          target="_blank"
          rel="noopener noreferrer"
          class="flex-1 bg-green-600 hover:bg-green-700 text-white py-4 rounded-2xl text-center font-bold tracking-wide text-sm flex items-center justify-center gap-2 shadow-lg shadow-green-600/20 transition duration-300"
        >
          <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
            <path d="M12.012 2c-5.506 0-9.989 4.478-9.99 9.984a9.96 9.96 0 001.333 4.993L2 22l5.13-1.347a9.923 9.923 0 004.887 1.28h.005c5.505 0 9.988-4.479 9.99-9.987A9.99 9.99 0 0012.012 2zm5.718 14.156c-.25.707-1.455 1.3-2.004 1.385-.5.08-1.15.118-1.85-.118a11.19 11.19 0 01-4.858-3.07 10.97 10.97 0 01-2.483-4.382c-.22-.728.167-1.135.535-1.503.22-.22.484-.543.726-.816.242-.272.323-.454.484-.76.162-.305.08-.574-.04-.816-.12-.242-1.077-2.593-1.477-3.562-.39-.94-.784-.812-1.077-.827-.272-.016-.583-.016-.895-.016a1.724 1.724 0 00-1.25.58c-.426.467-1.63 1.593-1.63 3.882 0 2.29 1.666 4.5 1.897 4.814.232.314 3.284 5.016 7.954 7.03 1.112.48 1.98.766 2.656.98.112.036.812.35 1.3.277.545-.08 1.677-.686 1.916-1.347.24-.66.24-1.226.168-1.347-.07-.12-.267-.202-.562-.35z"/>
          </svg>
          Order {selected.volume} via WhatsApp
        </a>
        <a
          href={contactUrl()}
          class="flex-1 bg-white text-brand-green border-2 border-brand-green/20 hover:border-brand-green py-4 rounded-2xl text-center font-bold tracking-wide text-sm flex items-center justify-center transition duration-300"
        >
          Send Product Inquiry Form
        </a>
      </div>

    </div>

  </div>
</div>