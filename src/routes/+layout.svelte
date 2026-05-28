<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';
	import { page } from '$app/stores';

	let { children } = $props();
	let isOpen = $state(false);

	// Automatically close mobile menu when pathname changes
	$effect(() => {
		let path = $page.url.pathname;
		isOpen = false;
	});

	// Dynamic check for active link styling
	const isActive = (path: string) => {
		if (path === '/') {
			return $page.url.pathname === '/';
		}
		return $page.url.pathname.startsWith(path);
	};
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="flex flex-col min-h-screen">
	<!-- Top Sticky Nav -->
	<header class="sticky top-0 z-50 w-full glass border-b border-gray-200/80 transition-all duration-300">
		<div class="max-w-7xl mx-auto px-4 sm:px-6 md:px-12 py-2.5 flex items-center justify-between">
			<!-- Logo -->
			<a href="/" class="flex items-center gap-2 sm:gap-3 group">
				<img src="/logo.png" alt="Habby Herbal's Logo" class="h-8 md:h-10 w-auto object-contain transition-transform duration-300 group-hover:scale-105" />
				<div class="flex flex-col">
					<span class="font-serif font-bold text-sm sm:text-base md:text-lg text-brand-dark tracking-wide leading-none">Habby Herbal's</span>
					<span class="text-[8px] sm:text-[9px] tracking-widest text-brand-green font-semibold uppercase mt-0.5">We Care God Heals</span>
				</div>
			</a>

			<!-- Menu (desktop) -->
			<nav class="hidden md:block">
				<ul class="flex items-center gap-6 lg:gap-8 text-xs lg:text-sm font-medium tracking-wide">
					<li>
						<a 
							href="/" 
							class="relative py-2 transition-colors duration-300 {isActive('/') ? 'text-brand-green font-semibold' : 'text-gray-500 hover:text-brand-dark'}"
						>
							Home
							{#if isActive('/')}
								<span class="absolute bottom-0 left-0 right-0 h-0.5 bg-brand-green rounded-full"></span>
							{/if}
						</a>
					</li>
					<li>
						<a 
							href="/about" 
							class="relative py-2 transition-colors duration-300 {isActive('/about') ? 'text-brand-green font-semibold' : 'text-gray-500 hover:text-brand-dark'}"
						>
							About Us
							{#if isActive('/about')}
								<span class="absolute bottom-0 left-0 right-0 h-0.5 bg-brand-green rounded-full"></span>
							{/if}
						</a>
					</li>
					<li>
						<a 
							href="/product" 
							class="relative py-2 transition-colors duration-300 {isActive('/product') ? 'text-brand-green font-semibold' : 'text-gray-500 hover:text-brand-dark'}"
						>
							Our Products
							{#if isActive('/product')}
								<span class="absolute bottom-0 left-0 right-0 h-0.5 bg-brand-green rounded-full"></span>
							{/if}
						</a>
					</li>
					<li>
						<a 
							href="/reviews" 
							class="relative py-2 transition-colors duration-300 {isActive('/reviews') ? 'text-brand-green font-semibold' : 'text-gray-500 hover:text-brand-dark'}"
						>
							Reviews
							{#if isActive('/reviews')}
								<span class="absolute bottom-0 left-0 right-0 h-0.5 bg-brand-green rounded-full"></span>
							{/if}
						</a>
					</li>
					<li>
						<a 
							href="/contact" 
							class="relative py-2 transition-colors duration-300 {isActive('/contact') ? 'text-brand-green font-semibold' : 'text-gray-500 hover:text-brand-dark'}"
						>
							Contact Us
							{#if isActive('/contact')}
								<span class="absolute bottom-0 left-0 right-0 h-0.5 bg-brand-green rounded-full"></span>
							{/if}
						</a>
					</li>
				</ul>
			</nav>

			<!-- Contact Button (Desktop) -->
			<div class="hidden md:block">
				<a 
					href="/contact" 
					class="bg-brand-green text-white hover:bg-brand-dark px-4 lg:px-5 py-2 lg:py-2.5 rounded-lg lg:rounded-xl shadow-md transition duration-300 text-xs lg:text-sm font-semibold tracking-wider whitespace-nowrap"
				>
					Order Inquiry
				</a>
			</div>

			<!-- Hamburger (mobile) -->
			<button
				class="text-2xl md:hidden text-brand-dark focus:outline-none p-1 rounded-lg hover:bg-gray-100/50"
				aria-label="Open Menu"
				onclick={() => isOpen = !isOpen}
			>
				{#if isOpen}
					<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
					</svg>
				{:else}
					<svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-7 6h7" />
					</svg>
				{/if}
			</button>
		</div>
	</header>

	<!-- Mobile Menu Drawer -->
	{#if isOpen}
		<button 
			type="button" 
			class="md:hidden fixed inset-0 z-40 bg-gray-900/40 backdrop-blur-sm transition-opacity w-full h-full cursor-default border-none text-left" 
			onclick={() => isOpen = false}
			aria-label="Close Mobile Menu"
		></button>
			<div class="md:hidden fixed top-[44px] left-0 right-0 z-40 bg-white border-b border-gray-200 shadow-xl px-4 sm:px-6 py-4 flex flex-col gap-3 animate-slide-up">
			<a 
				href="/" 
				class="py-2 border-b border-gray-50 font-medium text-base {isActive('/') ? 'text-brand-green' : 'text-gray-600'}"
			>
				Home
			</a>
			<a 
				href="/about" 
				class="py-2 border-b border-gray-50 font-medium text-base {isActive('/about') ? 'text-brand-green' : 'text-gray-600'}"
			>
				About Us
			</a>
			<a 
				href="/product" 
				class="py-2 border-b border-gray-50 font-medium text-base {isActive('/product') ? 'text-brand-green' : 'text-gray-600'}"
			>
				Our Products
			</a>
			<a 
				href="/reviews" 
				class="py-2 border-b border-gray-50 font-medium text-base {isActive('/reviews') ? 'text-brand-green' : 'text-gray-600'}"
			>
				Reviews
			</a>
			<a 
				href="/contact" 
				class="py-2 border-b border-gray-50 font-medium text-base {isActive('/contact') ? 'text-brand-green' : 'text-gray-600'}"
			>
				Contact Us
			</a>
			<a 
				href="/contact" 
				class="mt-3 bg-brand-green text-white text-center py-2.5 rounded-lg shadow-md font-semibold tracking-wider text-sm"
			>
				Order Inquiry
			</a>
		</div>
	{/if}

	<!-- Main Body Content -->
	<main class="flex-grow">
		{@render children()}
	</main>

	<!-- Premium Unified Brand Footer -->
	<footer class="bg-brand-dark text-white border-t border-brand-green/20">
		<div class="max-w-7xl mx-auto px-4 sm:px-6 md:px-12 py-12 md:py-16">
			<div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-8 md:gap-12">
				<!-- Brand Bio -->
				<div class="sm:col-span-2 md:col-span-2 space-y-4 md:space-y-6">
					<div class="flex items-center gap-2 md:gap-3">
						<img src="/logo.png" alt="Habby Herbal's Logo" class="h-10 md:h-12 w-auto object-contain bg-white/5 p-1 rounded-lg md:rounded-xl" />
						<span class="font-serif font-bold text-lg md:text-2xl text-white tracking-wide">Habby Herbal's</span>
					</div>
					<p class="text-gray-300 text-xs md:text-sm max-w-md leading-relaxed">
						We are dedicated to providing pure, organic, and traditionally proven herbal mixtures that restore wellness and vitality. Operating under the absolute belief that <span class="text-brand-gold font-medium">We Care, God Heals</span>.
					</p>
					<!-- Direct Action -->
					<div class="flex flex-col sm:flex-row gap-2 sm:gap-3">
						<a 
							href="https://wa.me/2348027763812" 
							target="_blank" 
							rel="noopener noreferrer" 
							class="flex items-center justify-center sm:justify-start gap-2 text-xs bg-green-600 hover:bg-green-700 text-white px-3 sm:px-4 py-2 rounded-lg font-semibold transition whitespace-nowrap"
						>
							<svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
								<path d="M12.012 2c-5.506 0-9.989 4.478-9.99 9.984a9.96 9.96 0 001.333 4.993L2 22l5.13-1.347a9.923 9.923 0 004.887 1.28h.005c5.505 0 9.988-4.479 9.99-9.987A9.99 9.99 0 0012.012 2zm5.718 14.156c-.25.707-1.455 1.3-2.004 1.385-.5.08-1.15.118-1.85-.118a11.19 11.19 0 01-4.858-3.07 10.97 10.97 0 01-2.483-4.382c-.22-.728.167-1.135.535-1.503.22-.22.484-.543.726-.816.242-.272.323-.454.484-.76.162-.305.08-.574-.04-.816-.12-.242-1.077-2.593-1.477-3.562-.39-.94-.784-.812-1.077-.827-.272-.016-.583-.016-.895-.016a1.724 1.724 0 00-1.25.58c-.426.467-1.63 1.593-1.63 3.882 0 2.29 1.666 4.5 1.897 4.814.232.314 3.284 5.016 7.954 7.03 1.112.48 1.98.766 2.656.98.112.036.812.35 1.3.277.545-.08 1.677-.686 1.916-1.347.24-.66.24-1.226.168-1.347-.07-.12-.267-.202-.562-.35z"/>
							</svg>
							Chat on WhatsApp
						</a>
						<a 
							href="/contact" 
							class="flex items-center justify-center sm:justify-start gap-2 text-xs bg-white/10 hover:bg-white/20 text-white px-3 sm:px-4 py-2 rounded-lg font-semibold transition whitespace-nowrap"
						>
							Contact Details
						</a>
					</div>
				</div>

				<!-- Fast Links -->
				<div>
					<h4 class="font-serif font-bold text-base md:text-lg text-brand-gold mb-4 md:mb-6">Explore</h4>
					<ul class="space-y-2 md:space-y-3 text-xs md:text-sm">
						<li><a href="/" class="text-gray-300 hover:text-white transition">Home Page</a></li>
						<li><a href="/about" class="text-gray-300 hover:text-white transition">Our Story (About)</a></li>
						<li><a href="/product" class="text-gray-300 hover:text-white transition">Herbal Products</a></li>
						<li><a href="/reviews" class="text-gray-300 hover:text-white transition">Customer Reviews</a></li>
						<li><a href="/contact" class="text-gray-300 hover:text-white transition">Contact Details</a></li>
					</ul>
				</div>

				<!-- Store Info -->
				<div>
					<h4 class="font-serif font-bold text-base md:text-lg text-brand-gold mb-4 md:mb-6">Our Store</h4>
					<ul class="space-y-3 md:space-y-4 text-xs md:text-sm text-gray-300">
						<li class="flex items-start gap-2 md:gap-3">
							<span class="text-brand-gold shrink-0 mt-0.5 md:mt-1">
								<svg xmlns="http://www.w3.org/2000/svg" class="h-4 md:h-5 w-4 md:w-5" viewBox="0 0 20 20" fill="currentColor">
									<path fill-rule="evenodd" d="M5.05 4.05a7 7 0 119.9 9.9L10 18.9l-4.95-4.95a7 7 0 010-9.9zM10 11a2 2 0 100-4 2 2 0 000 4z" clip-rule="evenodd" />
								</svg>
							</span>
							<span>No. 12, Healing Herb Avenue, Lagos, Nigeria</span>
						</li>
						<li class="flex items-center gap-2 md:gap-3">
							<span class="text-brand-gold shrink-0">
								<svg xmlns="http://www.w3.org/2000/svg" class="h-4 md:h-5 w-4 md:w-5" viewBox="0 0 20 20" fill="currentColor">
									<path d="M2 3a1 1 0 011-1h2.153a1 1 0 01.986.836l.74 4.435a1 1 0 01-.54 1.06l-1.548.773a11.037 11.037 0 006.105 6.105l.774-1.548a1 1 0 011.059-.54l4.435.74a1 1 0 01.836.986V17a1 1 0 01-1 1h-2C7.82 18 2 12.18 2 5V3z" />
								</svg>
							</span>
							<span>08027763812</span>
						</li>
						<li class="flex items-center gap-2 md:gap-3">
							<span class="text-brand-gold shrink-0">
								<svg xmlns="http://www.w3.org/2000/svg" class="h-4 md:h-5 w-4 md:w-5" viewBox="0 0 20 20" fill="currentColor">
									<path d="M2.003 5.884L10 9.882l7.997-3.998A2 2 0 0016 4H4a2 2 0 00-1.997 1.884z" />
									<path d="M18 8.118l-8 4-8-4V14a2 2 0 002 2h12a2 2 0 002-2V8.118z" />
								</svg>
							</span>
							<span>info@habbyherbals.com</span>
						</li>
					</ul>
				</div>
			</div>

			<!-- Copyright Info -->
			<div class="mt-12 md:mt-16 pt-6 md:pt-8 border-t border-white/10 flex flex-col md:flex-row items-center justify-between text-xs text-gray-400 gap-3 md:gap-4">
				<p>&copy; {new Date().getFullYear()} Habby Herbal's. All rights reserved.</p>
				<p class="font-serif italic text-brand-gold/80">"We Care, God Heals"</p>
			</div>
		</div>
	</footer>
</div>

