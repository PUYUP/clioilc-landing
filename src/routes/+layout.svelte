<script>
	import { page } from '$app/state';
	import '../app.css';

	let { children } = $props();

	let scrollY = $state(0);
	const scrolled = $derived(scrollY > 8);
	const showTop = $derived(scrollY > 400);

	function toTop() {
		const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
		window.scrollTo({ top: 0, behavior: reduce ? 'auto' : 'smooth' });
	}

	const links = [
		{ href: '/', label: 'Home' },
		{ href: '/docs', label: 'Docs' },
		{ href: '/terms', label: 'Terms' },
		{ href: '/privacy', label: 'Privacy' },
		{ href: '/about', label: 'About' },
		{ href: '/contact', label: 'Contact' }
	];

	const isHome = $derived(page.url.pathname === '/');
	const navLinks = $derived(isHome ? links.slice(1) : links);
</script>

<svelte:window bind:scrollY />

<nav class="nav" class:scrolled>
	<a href="/" class="logo">clioilc</a>
	<div>
		{#each navLinks as link}
			<a href={link.href}>{link.label}</a>
			{#if link !== navLinks[navLinks.length - 1]}&nbsp;&nbsp;{/if}
		{/each}
	</div>
</nav>

<main>
	{@render children()}
</main>

<button
	class="to-top"
	class:visible={showTop}
	onclick={toTop}
	aria-label="Back to top"
	title="Back to top"
	tabindex={showTop ? 0 : -1}
>
	<svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 19V5M5 12l7-7 7 7" /></svg>
</button>

<footer>
	<div class="footer-nav">
		{#each links as link}
			<a href={link.href}>{link.label}</a>
		{/each}
	</div>
	<p>clioilc — observability for AI coding agents</p>
	<p style="margin-top: 0.5rem;">&copy; 2026 clioilc. All rights reserved.</p>
</footer>
