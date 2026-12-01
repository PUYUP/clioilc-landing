<script>
	import { page } from '$app/state';
	import '../app.css';
	import { TRACKER_REPO } from '$lib/site.js';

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
		{/each}
		<a href={TRACKER_REPO} class="gh" target="_blank" rel="noopener" aria-label="clioilc tracker on GitHub" title="clioilc tracker on GitHub">
			<svg width="20" height="20" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/></svg>
		</a>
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
