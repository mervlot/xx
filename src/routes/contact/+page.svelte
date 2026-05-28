<script lang="ts">
  // Contact page — no form, WhatsApp + phone only
</script>

<svelte:head>
  <title>Contact Us | Habby Herbal's</title>
  <meta name="description" content="Reach Habby Herbal's via WhatsApp or phone call. Ask about dosage, products, or place an order directly." />
</svelte:head>

<div class="relative min-h-screen bg-cream overflow-hidden pb-16 sm:pb-24">
  <!-- Backdrop Glows -->
  <div class="absolute top-0 right-1/4 w-[40vw] h-[40vw] bg-brand-mint rounded-full filter blur-[120px] opacity-40 -z-10"></div>
  <div class="absolute bottom-10 left-10 w-[30vw] h-[30vw] bg-brand-sage/15 rounded-full filter blur-[100px] opacity-35 -z-10"></div>

  <section class="max-w-6xl mx-auto px-4 sm:px-6 md:px-12 pt-12 sm:pt-16">
    <!-- Header -->
    <div class="text-center max-w-2xl mx-auto space-y-3 md:space-y-4 mb-12 md:mb-16 animate-fade-in">
      <span class="text-brand-green font-semibold uppercase tracking-widest text-xs">Reach Out</span>
      <h1 class="font-serif text-3xl sm:text-4xl md:text-6xl font-bold text-brand-dark">Contact Us</h1>
      <div class="w-16 h-1 bg-brand-gold mx-auto rounded-full mt-2"></div>
      <p class="text-gray-600 font-light text-xs sm:text-base md:text-lg px-4">
        Have questions about dosage, ingredients, or shipping? Message us directly on WhatsApp or give us a call — we respond fast.
      </p>
    </div>

    <!-- Contact Grid Split -->
    <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 md:gap-12 lg:gap-16 items-start text-left">

      <!-- Left Column: Store Details -->
      <div class="lg:col-span-5 space-y-6 md:space-y-8">

        <!-- Contact Info Cards -->
        <div class="bg-white p-6 sm:p-8 rounded-2xl md:rounded-3xl border border-gray-100 shadow-lg space-y-4 md:space-y-6">
          <h3 class="font-serif font-bold text-lg md:text-2xl text-brand-dark">Get In Touch</h3>

          <div class="space-y-4 md:space-y-6">
            <!-- Address -->
            <div class="flex items-start gap-3 md:gap-4">
              <div class="w-9 md:w-10 h-9 md:h-10 bg-brand-green/10 text-brand-green rounded-lg md:rounded-xl flex items-center justify-center shrink-0">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 md:h-5 w-4 md:w-5" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd" />
                </svg>
              </div>
              <div class="space-y-1">
                <span class="text-xs font-bold text-gray-400 uppercase tracking-wider block">Location</span>
                <p class="text-gray-600 text-xs md:text-sm leading-relaxed">Lagos, Nigeria</p>
              </div>
            </div>

            <!-- Phone -->
            <div class="flex items-start gap-3 md:gap-4">
              <div class="w-9 md:w-10 h-9 md:h-10 bg-brand-green/10 text-brand-green rounded-lg md:rounded-xl flex items-center justify-center shrink-0">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 md:h-5 w-4 md:w-5" viewBox="0 0 20 20" fill="currentColor">
                  <path d="M2 3a1 1 0 011-1h2.153a1 1 0 01.986.836l.74 4.435a1 1 0 01-.54 1.06l-1.548.773a11.037 11.037 0 006.105 6.105l.774-1.548a1 1 0 011.059-.54l4.435.74a1 1 0 01.836.986V17a1 1 0 01-1 1h-2C7.82 18 2 12.18 2 5V3z" />
                </svg>
              </div>
              <div class="space-y-1">
                <span class="text-xs font-bold text-gray-400 uppercase tracking-wider block">Call Or Text</span>
                <p class="text-gray-600 text-xs md:text-sm leading-relaxed">
                  <a href="tel:+2348027763812" class="hover:text-brand-green transition font-medium">+234 802 776 3812</a>
                </p>
              </div>
            </div>

            <!-- Opening Hours -->
            <div class="flex items-start gap-3 md:gap-4">
              <div class="w-9 md:w-10 h-9 md:h-10 bg-brand-green/10 text-brand-green rounded-lg md:rounded-xl flex items-center justify-center shrink-0">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 md:h-5 w-4 md:w-5" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm1-12a1 1 0 10-2 0v4a1 1 0 00.293.707l2.8 2.8a1 1 0 101.414-1.414L11 9.586V6z" clip-rule="evenodd" />
                </svg>
              </div>
              <div class="space-y-1">
                <span class="text-xs font-bold text-gray-400 uppercase tracking-wider block">Opening Hours</span>
                <p class="text-gray-600 text-xs md:text-sm leading-relaxed">Mon - Sat: 8:00 AM - 6:00 PM</p>
                <p class="text-brand-gold text-[10px] md:text-xs italic font-medium">Closed on Sundays</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Direct call card -->
        <a
          id="direct-call-btn"
          href="tel:+2348027763812"
          class="flex items-center gap-3 md:gap-4 bg-white border border-gray-100 p-4 md:p-6 rounded-2xl md:rounded-3xl shadow-md hover:shadow-xl hover:border-brand-green/30 transition duration-300 group"
        >
          <div class="w-12 md:w-14 h-12 md:h-14 bg-brand-green/10 text-brand-green rounded-lg md:rounded-2xl flex items-center justify-center shrink-0 group-hover:bg-brand-green group-hover:text-white transition duration-300">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-5 md:h-6 w-5 md:w-6" viewBox="0 0 20 20" fill="currentColor">
              <path d="M2 3a1 1 0 011-1h2.153a1 1 0 01.986.836l.74 4.435a1 1 0 01-.54 1.06l-1.548.773a11.037 11.037 0 006.105 6.105l.774-1.548a1 1 0 011.059-.54l4.435.74a1 1 0 01.836.986V17a1 1 0 01-1 1h-2C7.82 18 2 12.18 2 5V3z" />
            </svg>
          </div>
          <div>
            <p class="font-serif font-bold text-brand-dark text-xs md:text-base">Tap to Call Now</p>
            <p class="text-brand-green text-xs md:text-sm font-semibold">0802 776 3812</p>
          </div>
        </a>

      </div>

      <!-- Right Column: WhatsApp CTA Cards -->
      <div class="lg:col-span-7 space-y-8">

        <!-- Main WhatsApp Card -->
        <div class="bg-gradient-to-br from-green-600 to-green-800 text-white p-10 md:p-12 rounded-[2rem] shadow-2xl space-y-6 relative overflow-hidden">
          <!-- Decorative circle -->
          <div class="absolute -top-16 -right-16 w-48 h-48 bg-white/5 rounded-full"></div>
          <div class="absolute -bottom-12 -left-12 w-36 h-36 bg-white/5 rounded-full"></div>

          <div class="relative z-10 space-y-6">
            <div class="w-16 h-16 bg-white/15 rounded-2xl flex items-center justify-center">
              <!-- WhatsApp icon -->
              <svg xmlns="http://www.w3.org/2000/svg" class="h-9 w-9" fill="currentColor" viewBox="0 0 24 24">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
              </svg>
            </div>

            <div>
              <h2 class="font-serif font-bold text-2xl md:text-3xl leading-tight">Chat on WhatsApp</h2>
              <p class="text-green-100 text-sm leading-relaxed mt-3 font-light">
                The fastest way to reach us. Ask about dosage, place an order, or discuss your health condition directly with our herbal consultant. We typically respond within minutes.
              </p>
            </div>

            <div class="space-y-3">
              <a
                id="whatsapp-general-btn"
                href="https://wa.me/2348027763812?text=Hello%20Habby%20Herbal's%2C%20I%20have%20an%20inquiry%20about%20your%20herbal%20products."
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center gap-3 bg-white text-green-700 hover:bg-brand-gold hover:text-white px-8 py-4 rounded-xl font-bold transition duration-300 text-sm shadow-lg tracking-wide w-full justify-center"
              >
                Start WhatsApp Chat
                <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" viewBox="0 0 20 20" fill="currentColor">
                  <path fill-rule="evenodd" d="M7.293 14.707a1 1 0 010-1.414L10.586 10 7.293 6.707a1 1 0 011.414-1.414l4 4a1 1 0 010 1.414l-4 4a1 1 0 01-1.414 0z" clip-rule="evenodd" />
                </svg>
              </a>
            </div>
          </div>
        </div>

        <!-- Quick Product Inquiry Shortcuts -->
        <div class="bg-white border border-gray-100 p-8 rounded-3xl shadow-lg space-y-4">
          <h3 class="font-serif font-bold text-xl text-brand-dark">Quick Product Inquiry</h3>
          <p class="text-gray-500 text-xs">Tap a product below to open a pre-filled WhatsApp message.</p>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <!-- Habby Lady Kila -->
            <a
              id="whatsapp-ladykila-btn"
              href="https://wa.me/2348027763812?text=Hello%20Habby%20Herbal's%2C%20I%20am%20interested%20in%20the%20Habby%20Lady%20Kila%20Herbal%20Honey%20for%20men's%20libido%20and%20performance.%20Please%20share%20dosage%20and%20pricing."
              target="_blank"
              rel="noopener noreferrer"
              class="flex items-center gap-3 p-4 bg-brand-gold/5 border border-brand-gold/20 rounded-2xl hover:border-brand-gold hover:bg-brand-gold/10 transition duration-300 group"
            >
              <img src="/lk500.png" alt="Lady Kila" class="w-12 h-12 object-contain" />
              <div>
                <p class="font-serif font-bold text-brand-dark text-sm group-hover:text-brand-green transition">Habby Lady Kila</p>
                <p class="text-gray-400 text-xs">Men's Libido & Performance</p>
              </div>
            </a>

            <!-- Ale & Opa-Eyin -->
            <a
              id="whatsapp-opaeyin-btn"
              href="https://wa.me/2348027763812?text=Hello%20Habby%20Herbal's%2C%20I%20am%20interested%20in%20the%20Ale%20%26%20Opa-Eyin%20Bitters.%20Please%20share%20dosage%20and%20pricing."
              target="_blank"
              rel="noopener noreferrer"
              class="flex items-center gap-3 p-4 bg-brand-green/5 border border-brand-green/20 rounded-2xl hover:border-brand-green hover:bg-brand-green/10 transition duration-300 group"
            >
              <img src="/AO500.png" alt="Ale & Opa-Eyin" class="w-12 h-12 object-contain" />
              <div>
                <p class="font-serif font-bold text-brand-dark text-sm group-hover:text-brand-green transition">Ale & Opa-Eyin Bitters</p>
                <p class="text-gray-400 text-xs">Vitality & Pain Relief</p>
              </div>
            </a>
          </div>
        </div>

      </div>

    </div>
  </section>
</div>
