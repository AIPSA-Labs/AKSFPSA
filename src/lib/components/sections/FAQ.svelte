<script lang="ts">
	import { onMount } from 'svelte';
	import { list } from '$lib/stores/api';
	import type { FAQ } from '$lib/stores/data';
	import { STRINGS } from '$lib/constants/strings';

	// - Maximum number of FAQs displayed on the home page
	const HOME_FAQS_LIMIT = 5;

	let faqs = $state<FAQ[]>([]);
	let loading = $state(true);
	let openIndex = $state<number | null>(null);

	onMount(async () => {
		try {
			const items = await list<FAQ>('faqs');
			faqs = items.slice(0, HOME_FAQS_LIMIT);
		} catch {
			faqs = [];
		} finally {
			loading = false;
		}
	});

	function toggle(index: number) {
		openIndex = openIndex === index ? null : index;
	}
</script>

<section class="border-t border-border bg-surface">
	<div class="mx-auto max-w-7xl px-6 py-20 lg:px-8">
		<div class="max-w-3xl">
			<p class="mb-4 text-xs font-medium tracking-widest text-primary uppercase">
				{STRINGS.FAQ_TAG}
			</p>

			<h2 class="text-3xl font-semibold text-primary lg:text-4xl">
				{STRINGS.FAQ_TITLE}
			</h2>

			<p class="mt-6 leading-relaxed text-text-muted">
				{STRINGS.FAQ_SUBTITLE}
			</p>
		</div>

		<div class="mt-12 space-y-4">
			{#if loading}
				<p class="py-8 text-center text-sm text-text-muted">Loading FAQs...</p>
			{:else if faqs.length === 0}
				<p class="py-8 text-center text-sm text-text-muted">{STRINGS.FAQS_EMPTY}</p>
			{:else}
				{#each faqs as faq, index}
					<div class="overflow-hidden rounded-lg border border-border bg-background">
						<button
							type="button"
							onclick={() => toggle(index)}
							class="flex w-full items-center justify-between p-6 text-left transition hover:bg-surface"
						>
							<span class="font-medium text-primary">{faq.question}</span>
							<span class="ml-4 shrink-0 text-lg text-primary">
								{openIndex === index ? '−' : '+'}
							</span>
						</button>

						{#if openIndex === index}
							<div class="prose-content px-6 pb-6 text-sm leading-relaxed text-text-muted">
								{@html faq.answer}
							</div>
						{/if}
					</div>
				{/each}
			{/if}
		</div>

		<div class="mt-12">
			<a
				href="/faq"
				class="inline-block rounded-md border border-primary px-8 py-3 font-medium tracking-wide text-primary transition hover:bg-background"
			>
				{STRINGS.FAQ_VIEW_ALL}
			</a>
		</div>
	</div>
</section>
