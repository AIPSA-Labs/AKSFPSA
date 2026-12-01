<script lang="ts">
	import { onMount } from 'svelte';
	import { list } from '$lib/stores/api';
	import type { FAQ } from '$lib/stores/data';
	import { STRINGS } from '$lib/constants/strings';

	let faqs = $state<FAQ[]>([]);
	let loading = $state(true);
	let search = $state('');
	let openIndex = $state<number | null>(null);

	onMount(async () => {
		try {
			faqs = await list<FAQ>('faqs');
		} catch {
			faqs = [];
		} finally {
			loading = false;
		}
	});

	const filtered = $derived(
		faqs.filter((f) => {
			const q = search.trim().toLowerCase();
			if (!q) {
				return true;
			}
			return f.question.toLowerCase().includes(q) || f.answer.toLowerCase().includes(q);
		})
	);

	const faqSchema = $derived({
		'@context': 'https://schema.org',
		'@type': 'FAQPage',
		mainEntity: faqs.map((f) => ({
			'@type': 'Question',
			name: f.question,
			acceptedAnswer: {
				'@type': 'Answer',
				text: f.answer
			}
		}))
	});

	const faqScript = $derived(
		`<script type="application/ld+json">${JSON.stringify(faqSchema)}</` + `script>`
	);

	function toggle(index: number) {
		openIndex = openIndex === index ? null : index;
	}
</script>

<svelte:head>
	{@html faqScript}
</svelte:head>

<section class="min-h-screen bg-background">
	<div class="mx-auto max-w-5xl px-6 py-20 lg:px-8">
		<p class="mb-4 text-xs font-medium tracking-widest text-primary uppercase">
			{STRINGS.FAQ_TAG}
		</p>

		<h1 class="text-4xl font-semibold text-primary">
			{STRINGS.FAQ_TITLE}
		</h1>

		<p class="mt-6 max-w-3xl leading-relaxed text-text-muted">
			{STRINGS.FAQ_SUBTITLE}
		</p>

		<div class="mt-10">
			<input
				type="text"
				placeholder="Search questions..."
				bind:value={search}
				class="w-full max-w-md rounded-md border border-border bg-surface px-4 py-3 text-sm outline-none transition focus:border-primary"
			/>
		</div>

		<div class="mt-10 space-y-4">
			{#if loading}
				<p class="py-10 text-center text-sm text-text-muted">Loading frequently asked questions...</p>
			{:else if filtered.length === 0}
				<p class="py-10 text-center text-sm text-text-muted">{STRINGS.FAQS_EMPTY}</p>
			{:else}
				{#each filtered as faq, index}
					<div class="overflow-hidden rounded-lg border border-border bg-surface">
						<button
							type="button"
							onclick={() => toggle(index)}
							class="flex w-full items-center justify-between p-6 text-left transition hover:bg-background"
						>
							<span class="font-medium text-primary">{faq.question}</span>
							<span class="ml-4 shrink-0 text-lg text-primary">
								{openIndex === index ? '−' : '+'}
							</span>
						</button>

						{#if openIndex === index}
							<div class="prose-content border-t border-border bg-background px-6 py-5 text-sm leading-relaxed text-text-muted">
								{@html faq.answer}
							</div>
						{/if}
					</div>
				{/each}
			{/if}
		</div>

		<div class="mt-16 rounded-lg border border-border bg-surface p-8">
			<h2 class="text-xl font-semibold text-primary">Still have questions?</h2>
			<p class="mt-2 text-sm text-text-muted">
				Reach out to our state office team and we will be happy to help.
			</p>
			<div class="mt-6">
				<a
					href="/contact"
					class="inline-block rounded-md bg-primary px-6 py-2.5 text-sm font-medium text-white transition hover:bg-primary-hover"
				>
					Contact Us
				</a>
			</div>
		</div>
	</div>
</section>
