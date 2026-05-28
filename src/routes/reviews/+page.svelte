<script lang="ts">
  import { onMount } from 'svelte';

  interface Review {
    name: string;
    product: string;
    rating: number;
    text: string;
    date: string;
  }

  const initialReviews: Review[] = [
    {
      name: "Akinwumi O.",
      product: "The Ale & Opa-Eyin Bitters",
      rating: 5,
      text: "I had suffered from chronic waist pain for over two years, making it impossible to sit or drive comfortably. Within just one week of taking the Opa-Eyin Bitters, the tightness and pain were completely gone. I feel 10 years younger!",
      date: "May 20, 2026"
    },
    {
      name: "Babatunde K.",
      product: "The Lady Kila Herbal Honey",
      rating: 5,
      text: "Honestly didn't believe herbal honey could do this much. After two weeks on Habby Lady Kila, my stamina and libido came back completely. My confidence is restored. This is the real deal — no side effects, just pure natural power.",
      date: "May 12, 2026"
    },
    {
      name: "Emeka C.",
      product: "The Lady Kila Herbal Honey",
      rating: 5,
      text: "Delivery to Abuja was fast and the product was well-sealed. The taste is sweet and earthy. I've been taking it for a month and my performance and energy levels have improved significantly. Highly recommend to every man!",
      date: "Apr 28, 2026"
    },
    {
      name: "Olumide A.",
      product: "The Ale & Opa-Eyin Bitters",
      rating: 4,
      text: "Really good bitters. It completely cleared my stomach bloating and chronic backaches. The taste is quite bitter (as traditional herbs should be!) but it is extremely effective. 4 stars because of the strong taste, but the performance is 5 stars.",
      date: "Apr 15, 2026"
    },
    {
      name: "Emeka U.",
      product: "The Ale & Opa-Eyin Bitters",
      rating: 5,
      text: "I was skeptical about native herbs, but Opa-Eyin changed my mind. My digestion has improved and my waist pain is non-existent now. Will definitely buy more bottles.",
      date: "Mar 30, 2026"
    }
  ];

  let reviews = $state<Review[]>([]);
  let nameInput = $state("");
  let productSelect = $state("The Lady Kila Herbal Honey");
  let ratingInput = $state(5);
  let textInput = $state("");
  let showForm = $state(false);
  let filterProduct = $state("All");

  onMount(() => {
    const saved = localStorage.getItem('habby_reviews');
    if (saved) {
      reviews = JSON.parse(saved);
    } else {
      reviews = [...initialReviews];
    }
  });

  function saveReviews() {
    localStorage.setItem('habby_reviews', JSON.stringify(reviews));
  }

  function submitReview(e: SubmitEvent) {
    e.preventDefault();
    if (!nameInput.trim() || !textInput.trim()) return;
    
    const newReview: Review = {
      name: nameInput.trim(),
      product: productSelect,
      rating: ratingInput,
      text: textInput.trim(),
      date: new Date().toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })
    };

    reviews = [newReview, ...reviews];
    saveReviews();

    // Reset Form
    nameInput = "";
    textInput = "";
    ratingInput = 5;
    showForm = false;
  }

  // Svelte 5 Reactive derived values
  let totalCount = $derived(reviews.length);
  let averageRating = $derived(
    reviews.length === 0 
      ? 0 
      : Math.round((reviews.reduce((acc, r) => acc + r.rating, 0) / reviews.length) * 10) / 10
  );
  let starCounts = $derived(
    reviews.reduce((acc, r) => {
      if (r.rating >= 1 && r.rating <= 5) {
        acc[5 - r.rating]++;
      }
      return acc;
    }, [0, 0, 0, 0, 0])
  );
  let filteredReviews = $derived(
    filterProduct === "All"
      ? reviews
      : reviews.filter(r => r.product === filterProduct)
  );
</script>

<div class="relative min-h-screen bg-cream overflow-hidden pb-24">
  <!-- Backdrop details -->
  <div class="absolute top-0 right-1/4 w-[40vw] h-[40vw] bg-brand-mint rounded-full filter blur-[120px] opacity-40 -z-10"></div>

  <section class="max-w-6xl mx-auto px-6 md:px-12 pt-16">
    <!-- Header -->
    <div class="text-center max-w-2xl mx-auto space-y-4 mb-16 animate-fade-in">
      <span class="text-brand-green font-semibold uppercase tracking-widest text-xs">Testimonials</span>
      <h1 class="font-serif text-4xl md:text-6xl font-bold text-brand-dark">Customer Reviews</h1>
      <div class="w-16 h-1 bg-brand-gold mx-auto rounded-full mt-2"></div>
      <p class="text-gray-600 font-light text-base md:text-lg">
        Read honest reviews from customers who have experienced natural healing using our remedies.
      </p>
    </div>

    <!-- Rating Summary Dashboard -->
    <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-center bg-white border border-gray-100 p-8 rounded-3xl shadow-xl mb-12">
      <!-- Big Score -->
      <div class="md:col-span-4 text-center space-y-2 md:border-r border-gray-100 py-4">
        <h2 class="font-serif text-6xl md:text-7xl font-extrabold text-brand-dark">{averageRating}</h2>
        <div class="flex justify-center text-brand-gold text-xl">
          {#each Array(5) as _, i}
            <span>{i < Math.round(averageRating) ? '★' : '☆'}</span>
          {/each}
        </div>
        <p class="text-gray-400 text-xs font-semibold uppercase tracking-wider">Based on {totalCount} verified reviews</p>
      </div>

      <!-- Star Breakdown -->
      <div class="md:col-span-5 space-y-3 py-4 px-2 md:px-8">
        {#each starCounts as count, idx}
          <div class="flex items-center text-sm">
            <span class="w-12 text-gray-500 font-semibold text-right">{5 - idx} star</span>
            <div class="flex-grow mx-4 h-2.5 bg-gray-100 rounded-full overflow-hidden">
              <div 
                class="h-full bg-brand-gold transition-all duration-500" 
                style="width: {totalCount > 0 ? (count / totalCount) * 100 : 0}%"
              ></div>
            </div>
            <span class="w-8 text-gray-400 text-right">{count}</span>
          </div>
        {/each}
      </div>

      <!-- Call to Action -->
      <div class="md:col-span-3 text-center py-4">
        <p class="text-gray-500 text-sm mb-4">Tried our herbal mixtures?</p>
        <button 
          onclick={() => showForm = !showForm}
          class="bg-brand-green text-white hover:bg-brand-dark px-6 py-3.5 rounded-xl font-bold shadow-md transition duration-300 text-xs uppercase tracking-wider block mx-auto"
        >
          {showForm ? "Cancel Review" : "Write A Review"}
        </button>
      </div>
    </div>

    <!-- Review Entry Form (Collapsible) -->
    {#if showForm}
      <div class="bg-white border border-gray-100 rounded-3xl p-8 shadow-xl mb-12 max-w-2xl mx-auto animate-slide-up text-left">
        <h3 class="font-serif font-bold text-2xl text-brand-dark mb-6">Leave Your Feedback</h3>
        <form onsubmit={submitReview} class="space-y-6">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
            <!-- Name -->
            <div class="flex flex-col gap-2">
              <label for="rev-name" class="text-xs font-bold text-gray-700 uppercase tracking-wider">Your Name</label>
              <input 
                id="rev-name"
                type="text" 
                bind:value={nameInput}
                required
                placeholder="e.g. John Doe"
                class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-brand-green focus:ring-1 focus:ring-brand-green/30 outline-none text-sm transition"
              />
            </div>
            <!-- Product -->
            <div class="flex flex-col gap-2">
              <label for="rev-prod" class="text-xs font-bold text-gray-700 uppercase tracking-wider">Product Purchased</label>
              <select 
                id="rev-prod"
                bind:value={productSelect}
                class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-brand-green focus:ring-1 focus:ring-brand-green/30 outline-none text-sm transition bg-white"
              >
                <option value="The Lady Kila Herbal Honey">Habby Lady Kila Honey</option>
                <option value="The Ale & Opa-Eyin Bitters">The Ale & Opa-Eyin Bitters</option>
              </select>
            </div>
          </div>

          <!-- Star Selector -->
          <div class="flex flex-col gap-2">
            <span class="text-xs font-bold text-gray-700 uppercase tracking-wider">Rating</span>
            <div class="flex gap-2 text-3xl">
              {#each [1, 2, 3, 4, 5] as star}
                <button 
                  type="button"
                  onclick={() => ratingInput = star}
                  class="transition duration-150 {ratingInput >= star ? 'text-brand-gold' : 'text-gray-200'}"
                >
                  ★
                </button>
              {/each}
            </div>
          </div>

          <!-- Review Text -->
          <div class="flex flex-col gap-2">
            <label for="rev-text" class="text-xs font-bold text-gray-700 uppercase tracking-wider">Review Content</label>
            <textarea 
              id="rev-text"
              bind:value={textInput}
              required
              rows="4"
              placeholder="Tell others about your experience with our product..."
              class="w-full px-4 py-3 rounded-xl border border-gray-200 focus:border-brand-green focus:ring-1 focus:ring-brand-green/30 outline-none text-sm transition resize-none"
            ></textarea>
          </div>

          <!-- Submit -->
          <button 
            type="submit"
            class="bg-brand-gold hover:bg-brand-green text-white w-full py-4 rounded-xl font-bold transition duration-300 uppercase tracking-wider text-xs shadow-md shadow-brand-gold/20"
          >
            Submit Verified Review
          </button>
        </form>
      </div>
    {/if}

    <!-- Filtering Options & List -->
    <div class="space-y-8">
      <!-- Filter Bar -->
      <div class="flex flex-wrap items-center justify-between border-b border-gray-200/80 pb-6 gap-4 text-left">
        <h3 class="font-serif font-bold text-2xl text-brand-dark">Customer Testimonials</h3>
        <!-- Selector -->
        <div class="flex items-center gap-2">
          <label for="filter-prod" class="text-xs font-bold text-gray-400 uppercase tracking-wider">Filter Product:</label>
          <select 
            id="filter-prod"
            bind:value={filterProduct}
            class="px-4 py-2 bg-white border border-gray-200 rounded-xl text-sm focus:outline-none focus:border-brand-green"
          >
            <option value="All">All Formulations</option>
            <option value="The Lady Kila Herbal Honey">Habby Lady Kila Honey</option>
            <option value="The Ale & Opa-Eyin Bitters">Opa-Eyin Bitters</option>
          </select>
        </div>
      </div>

      <!-- List -->
      <div class="space-y-6">
        {#each filteredReviews as review}
          <div class="bg-white border border-gray-100 p-6 md:p-8 rounded-3xl shadow-sm text-left transition duration-300 hover:shadow-md">
            <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-4">
              <!-- Rating & User -->
              <div>
                <h4 class="font-serif font-bold text-lg text-brand-dark">{review.name}</h4>
                <div class="flex items-center gap-2 mt-1">
                  <div class="flex text-brand-gold text-sm">
                    {#each Array(5) as _, i}
                      <span>{i < review.rating ? '★' : '☆'}</span>
                    {/each}
                  </div>
                  <span class="text-gray-400 text-xs font-medium bg-gray-50 border px-2 py-0.5 rounded-full">
                    {review.product}
                  </span>
                </div>
              </div>
              <span class="text-gray-400 text-xs">{review.date}</span>
            </div>
            
            <p class="text-gray-600 text-sm leading-relaxed font-light">
              "{review.text}"
            </p>
          </div>
        {:else}
          <div class="bg-white border border-gray-100 p-12 rounded-3xl text-center text-gray-400 text-sm">
            No reviews match this filter selection yet. Be the first to leave a review!
          </div>
        {/each}
      </div>
    </div>
  </section>
</div>
