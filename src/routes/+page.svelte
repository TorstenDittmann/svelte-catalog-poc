<script lang="ts">
	import { Catalog } from '$lib/index.js';

	// Automatically discover all .stories.svelte files
	const stories = import.meta.glob('./**/*.stories.svelte');
</script>

<Catalog title="Component Catalog" {stories} />
