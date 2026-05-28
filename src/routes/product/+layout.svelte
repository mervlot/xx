<script lang="ts">
	let { children } = $props();
</script>

<div class="bg-cream min-h-screen pb-24">
	{@render children()}
</div>