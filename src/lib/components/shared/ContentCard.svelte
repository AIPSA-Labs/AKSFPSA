<script lang="ts">
	import { ChevronDown } from '@lucide/svelte';

	let { title = '', excerpt = '', content = '', ctaLabel = '', ctaHref = '', category = '' }: {
		title?: string;
		excerpt?: string;
		content?: string;
		ctaLabel?: string;
		ctaHref?: string;
		category?: string;
	} = $props();

	let expanded = $state(false);
	const hasExpandableContent = $derived(Boolean(content));
</script>

<div
	class="flex flex-col rounded-lg border border-border bg-surface p-6 transition {hasExpandableContent
		? 'hover:border-primary/40 hover:shadow-md'
		: 'hover:shadow-md'}"
>
	{#if category}
		<span class="text-xs tracking-wide text-text-muted uppercase">{category}</span>
	{/if}

	{#if hasExpandableContent}
		<button
			type="button"
			onclick={() => (expanded = !expanded)}
			aria-expanded={expanded}
			class="group w-full cursor-pointer text-left"
		>
			<div class="flex items-start justify-between gap-3">
				<h2 class="mt-1 text-xl leading-tight font-semibold text-primary group-hover:underline">
					{title}
				</h2>
				<ChevronDown
					size={18}
					class="mt-1.5 shrink-0 text-primary transition-transform duration-200 {expanded
						? 'rotate-180'
						: ''}"
				/>
			</div>

			{#if excerpt}
				<p class="mt-3 text-sm leading-relaxed text-text-muted">{excerpt}</p>
			{/if}

			<span class="mt-4 inline-flex items-center gap-1 text-xs font-medium tracking-wide text-primary uppercase">
				{expanded ? 'Hide Details' : 'View Details'}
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

	{#if content && expanded}
		<div class="prose-content mt-4 border-t border-border pt-4">
			{@html content}
		</div>
	{/if}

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
		width: 100%;
		height: auto;
		border-radius: 0.5rem;
		margin-bottom: 1rem;
	}
</style>
