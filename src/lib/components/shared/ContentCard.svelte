<script lang="ts">
	import { ArrowUpRight, X } from '@lucide/svelte';

	let { title = '', excerpt = '', content = '', ctaLabel = '', ctaHref = '', category = '' }: {
		title?: string;
		excerpt?: string;
		content?: string;
		ctaLabel?: string;
		ctaHref?: string;
		category?: string;
	} = $props();

	let modalOpen = $state(false);
	const hasExpandableContent = $derived(Boolean(content));

	function closeModal() {
		modalOpen = false;
	}

	function handleKeydown(e: KeyboardEvent) {
		if (e.key === 'Escape' && modalOpen) {
			closeModal();
		}
	}
</script>

<svelte:window onkeydown={handleKeydown} />

<div
	class="flex h-full flex-col justify-between rounded-lg border border-border bg-surface p-6 transition {hasExpandableContent
		? 'hover:border-primary/40 hover:shadow-md'
		: 'hover:shadow-md'}"
>
	<div>
		{#if category}
			<span class="text-xs tracking-wide text-text-muted uppercase">{category}</span>
		{/if}

		{#if hasExpandableContent}
			<button
				type="button"
				onclick={() => (modalOpen = true)}
				class="group w-full cursor-pointer text-left"
			>
				<h2 class="mt-1 text-xl leading-tight font-semibold text-primary group-hover:underline">
					{title}
				</h2>

				{#if excerpt}
					<p class="mt-3 text-sm leading-relaxed text-text-muted">{excerpt}</p>
				{/if}

				<span class="mt-5 inline-flex items-center gap-1.5 text-xs font-medium tracking-wide text-primary uppercase">
					View Details
					<ArrowUpRight size={14} />
				</span>
			</button>
		{:else}
			<div class="w-full text-left">
				<h2 class="mt-1 text-xl leading-tight font-semibold text-primary">{title}</h2>

				{#if excerpt}
					<p class="mt-3 text-sm leading-relaxed text-text-muted">{excerpt}</p>
				{/if}
			</div>
		{/if}
	</div>

	{#if ctaLabel && ctaHref}
		<div class="mt-6">
			<a
				href={ctaHref}
				class="inline-block rounded-md border border-primary px-6 py-2 text-sm font-medium tracking-wide text-primary transition hover:bg-background"
			>
				{ctaLabel}
			</a>
		</div>
	{/if}
</div>

{#if modalOpen && content}
	<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_static_element_interactions -->
	<div
		class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 p-4 backdrop-blur-xs"
		onclick={closeModal}
	>
		<div
			role="dialog"
			aria-modal="true"
			aria-label={title}
			tabindex="-1"
			class="flex max-h-[85vh] w-full max-w-3xl flex-col overflow-hidden rounded-xl border border-border bg-surface shadow-2xl"
			onclick={(e) => e.stopPropagation()}
		>
			<div class="flex items-start justify-between gap-4 border-b border-border px-6 py-4">
				<div>
					{#if category}
						<span class="text-xs tracking-wide text-text-muted uppercase">{category}</span>
					{/if}
					<h2 class="text-xl font-semibold text-primary">{title}</h2>
				</div>
				<button
					type="button"
					onclick={closeModal}
					aria-label="Close"
					class="shrink-0 cursor-pointer rounded-lg p-1.5 text-text-muted transition hover:bg-background hover:text-primary"
				>
					<X size={20} />
				</button>
			</div>

			<div class="prose-content overflow-y-auto px-6 py-5">
				{#if excerpt}
					<p class="font-medium text-text">{excerpt}</p>
				{/if}
				{@html content}
			</div>

			<div class="flex justify-end gap-3 border-t border-border bg-background px-6 py-3">
				<a
					href="/contact"
					class="rounded-md bg-primary px-5 py-2 text-sm font-medium text-white transition hover:bg-primary-hover"
				>
					Enquire Now
				</a>
				<button
					type="button"
					onclick={closeModal}
					class="cursor-pointer rounded-md border border-border px-4 py-2 text-sm font-medium text-text-muted transition hover:bg-surface"
				>
					Close
				</button>
			</div>
		</div>
	</div>
{/if}

<style>
	:global(.prose-content h2) {
		font-size: 1.25rem;
		font-weight: 600;
		color: var(--color-text);
		margin-top: 1.5rem;
		margin-bottom: 0.75rem;
	}
	:global(.prose-content h3) {
		font-size: 1.1rem;
		font-weight: 600;
		color: var(--color-text);
		margin-top: 1.25rem;
		margin-bottom: 0.5rem;
	}
	:global(.prose-content p) {
		color: var(--color-text-muted);
		line-height: 1.75;
		margin-bottom: 0.75rem;
		font-size: 0.9375rem;
	}
	:global(.prose-content ul),
	:global(.prose-content ol) {
		padding-left: 1.5rem;
		margin-bottom: 0.75rem;
		color: var(--color-text-muted);
	}
	:global(.prose-content li) {
		margin-bottom: 0.375rem;
		font-size: 0.9375rem;
	}
	:global(.prose-content blockquote) {
		border-left: 3px solid var(--color-primary);
		padding-left: 1rem;
		margin: 0.75rem 0;
		font-style: italic;
		color: var(--color-text-muted);
	}
	:global(.prose-content a) {
		color: var(--color-primary);
		text-decoration: underline;
	}
	:global(.prose-content img) {
		max-width: 100%;
		max-height: 28rem;
		width: auto;
		height: auto;
		margin: 0 auto 1rem auto;
		display: block;
		border-radius: 0.5rem;
		object-fit: contain;
	}
</style>
