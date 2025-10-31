<script lang="ts">
	import type { Snippet } from 'svelte';
	import { getContext, onMount } from 'svelte';

	interface Props {
		title: string;
		description?: string;
		children: Snippet;
	}

	let { title, description, children }: Props = $props();

	const catalog = getContext<{
		registerVariant: (
			id: string,
			title: string,
			sectionTitle: string,
			description?: string
		) => void;
		selectedId: string;
	}>('catalog');

	const section = getContext<{ title: string }>('section');

	let variantId = $derived(
		'variant-' +
			title
				.toLowerCase()
				.replace(/[^a-z0-9]+/g, '-')
				.replace(/(^-|-$)/g, '')
	);

	let isSelected = $derived(catalog?.selectedId === variantId);

	onMount(() => {
		if (catalog && section) {
			catalog.registerVariant(variantId, title, section.title, description);
		}
	});
</script>

<div class="variant-wrapper" class:visible={isSelected}>
	{@render children()}
</div>

<style>
	.variant-wrapper {
		display: none;
		width: 100%;
	}

	.variant-wrapper.visible {
		display: flex;
		align-items: center;
		justify-content: center;
	}
</style>
