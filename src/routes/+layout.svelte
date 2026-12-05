<script lang="ts">
	import { base } from '$app/paths';
	import { page } from '$app/stores';
	import favicon from '$lib/assets/favicon.svg';
	import SiteHeader from '$lib/components/SiteHeader.svelte';
	import ArrowLeft from '@lucide/svelte/icons/arrow-left';
	import { onMount } from 'svelte';
	import { initWaveTransition } from '$lib/wave-transition';
	import './layout.css';
	import '$lib/styles/client-brief.css';

	let { data, children } = $props();

	// Fluid wipe takeover back to the portfolio case study (sandbox only): a splash in the other
	// theme's canvas opens across the window, the case study opens inside it (the portfolio's wipe
	// turned 180°), then the browser navigates to it. (Canvas colors: layout.css --color-canvas.)
	onMount(() => {
		if (!data.sandbox) return;
		initWaveTransition({
			frames: `${base}/fluid.json`,
			background: { light: '#f8f7ff', dark: '#0e0c18' },
			rotate: true
		});
	});

	const canonicalUrl = $derived(
		data.sandbox
			? `${$page.url.origin}${$page.url.pathname}`
			: `https://clientell.daneoleary.com${$page.url.pathname}`
	);

	// Sandbox title formula: "{Project} Sandbox: {What it is} — Dane O'Leary" (50–60 characters).
	const title = $derived(
		data.sandbox ? "ClienTell Sandbox: Client Onboarding Portal — Dane O'Leary" : 'ClienTell'
	);
	const description = $derived(
		data.sandbox
			? 'Try ClienTell with sample clients and your own private copy. Set up an admin account, build a creative brief, draft a contract, or sign in as a client.'
			: 'ClienTell keeps client briefs, contracts, and approvals in one place.'
	);

	// The picture link previews show (1200×630).
	const socialImage = $derived(
		data.sandbox
			? {
					src: 'https://sandbox.daneoleary.com/clientell/social.jpg',
					type: 'image/jpeg',
					alt: 'The ClienTell logo on the front of an open file drawer, with creative briefs, scopes of work, and service agreements coming out of it'
				}
			: {
					src: 'https://clientell.daneoleary.com/clientell-social-card.png',
					type: 'image/png',
					alt: 'ClienTell logo on a blurple background'
				}
	);
</script>

<svelte:head>
	<link rel="icon" href={favicon} type="image/svg+xml" />
	<link rel="canonical" href={canonicalUrl} />
	<meta name="description" content={description} />
	<meta property="og:type" content={data.sandbox ? 'article' : 'website'} />
	{#if data.sandbox}
		<!-- The project's date, as on its case study. -->
		<meta name="author" content="Dane O'Leary" />
		<meta property="article:published_time" content="2026-11-19T12:00:00Z" />
		<meta name="publish_date" property="og:publish_date" content="2026-11-19T12:00:00Z" />
	{/if}
	<meta property="og:site_name" content="ClienTell" />
	<meta property="og:title" content={title} />
	<meta property="og:description" content={description} />
	<meta property="og:url" content={canonicalUrl} />
	<meta property="og:image" content={socialImage.src} />
	<meta property="og:image:type" content={socialImage.type} />
	<meta property="og:image:width" content="1200" />
	<meta property="og:image:height" content="630" />
	<meta property="og:image:alt" content={socialImage.alt} />
	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content={title} />
	<meta name="twitter:description" content={description} />
	<meta name="twitter:image" content={socialImage.src} />
	<meta name="twitter:image:alt" content={socialImage.alt} />
	<meta name="theme-color" content="#5340ed" media="(prefers-color-scheme: light)" />
	<meta name="theme-color" content="#191627" media="(prefers-color-scheme: dark)" />
	<title>{title}</title>
</svelte:head>

<div class="app-shell site-shell">
	{#if data.sandbox}
		<div class="sandbox-banner" role="note">
			<p>
				<strong class="sandbox-banner__title">Sandbox demo.</strong>
				<span class="sandbox-banner__long">
					Sample clients and data, private to your browser. Emails are switched off, and nothing is
					monitored.
				</span>
				<span class="sandbox-banner__short">Emails are off.</span>
			</p>
			<form method="POST" action="{base}/sandbox/reset">
				<button type="submit" class="sandbox-reset">Start over</button>
			</form>
		</div>
	{/if}
	<SiteHeader admin={data.auth.admin} client={data.auth.client} />
	<main class="site-main" class:site-main--with-fab={Boolean(data.caseStudyUrl)}>
		{@render children()}
	</main>

	{#if data.caseStudyUrl}
		<a class="case-study-fab" href={data.caseStudyUrl} data-wave>
			<ArrowLeft size={18} strokeWidth={2.25} aria-hidden="true" />
			<span>Case study</span>
		</a>
	{/if}
</div>

<style>
	.site-shell {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
	}

	.sandbox-banner {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: center;
		gap: 0.5rem 1rem;
		padding: 0.5rem 1rem;
		/* Brand blurple in both themes: white text is 6.3:1 (the lighter dark-mode accent isn't). */
		background: var(--brand-blurple);
		color: #ffffff;
		font-size: 0.8125rem;
		line-height: 1.4;
		text-align: center;
	}

	.sandbox-banner p {
		margin: 0;
	}

	.sandbox-banner__short {
		display: none;
	}

	@media (max-width: 640px) {
		.sandbox-banner {
			flex-wrap: nowrap;
			justify-content: space-between;
			padding-block: 0.375rem;
			text-align: left;
		}

		.sandbox-banner__long {
			display: none;
		}

		.sandbox-banner__short {
			display: inline;
		}
	}

	.sandbox-reset {
		padding: 0.2rem 0.7rem;
		border: 1px solid #ffffff;
		border-radius: 999px;
		background: transparent;
		color: inherit;
		font: inherit;
		font-weight: 600;
		cursor: pointer;
	}

	.sandbox-reset {
		flex-shrink: 0;
		min-height: 1.75rem;
		white-space: nowrap;
	}

	.sandbox-reset:hover {
		background: rgb(255 255 255 / 15%);
	}

	.sandbox-reset:focus-visible {
		outline: 2px solid #ffffff;
		outline-offset: 2px;
	}

	.site-main {
		flex: 1;
		width: 100%;
	}

	/* Leave room so the floating button never covers the last of the page content. */
	.site-main--with-fab {
		padding-bottom: calc(var(--layout-padding-y) + 4.5rem);
	}

	/* Sandbox only: floating link back to the portfolio case study. */
	.case-study-fab {
		position: fixed;
		left: max(1rem, calc(env(safe-area-inset-left, 0px) + 1rem));
		bottom: max(1rem, calc(env(safe-area-inset-bottom, 0px) + 1rem));
		z-index: 7000;
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		min-height: 3rem;
		padding: 0 1.125rem 0 0.875rem;
		border: 1px solid rgb(255 255 255 / 35%);
		border-radius: 999px;
		/* Brand blurple in both themes: white text is 6.3:1. */
		background: var(--brand-blurple);
		color: #ffffff;
		font-size: 0.9375rem;
		font-weight: 600;
		letter-spacing: -0.005em;
		text-decoration: none;
		box-shadow:
			0 6px 16px rgb(24 20 60 / 28%),
			0 1px 3px rgb(24 20 60 / 20%);
		transition:
			transform 0.15s ease,
			box-shadow 0.15s ease,
			background-color 0.15s ease;
	}

	.case-study-fab:hover {
		background: var(--brand-blurple-deep);
		transform: translateY(-1px);
		box-shadow:
			0 10px 22px rgb(24 20 60 / 32%),
			0 2px 4px rgb(24 20 60 / 20%);
	}

	.case-study-fab:focus-visible {
		outline: 3px solid var(--color-focus-ring);
		outline-offset: 3px;
	}

	@media (prefers-reduced-motion: reduce) {
		.case-study-fab {
			transition: none;
		}

		.case-study-fab:hover {
			transform: none;
		}
	}
</style>
