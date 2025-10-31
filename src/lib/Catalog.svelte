<script lang="ts">
	import { setContext, onMount } from 'svelte';

	interface Props {
		title?: string;
		stories: Record<string, () => Promise<any>>;
	}

	interface StoryItem {
		id: string;
		title: string;
		section: string;
		render: () => any;
	}

	let { title = 'Component Catalog', stories }: Props = $props();
	let sidebarOpen = $state(true);
	let registeredStories = $state<StoryItem[]>([]);
	let selectedId = $state<string>('');
	let loading = $state(true);
	let loadedModules = $state<any[]>([]);

	function toggleSidebar() {
		sidebarOpen = !sidebarOpen;
	}

	function selectStory(id: string) {
		selectedId = id;
		// Close sidebar on mobile after selection
		if (typeof window !== 'undefined' && window.innerWidth <= 768) {
			sidebarOpen = false;
		}
	}

	// Parse story path to extract section name
	function parseStoryPath(path: string): { section: string; fileName: string } {
		// Remove leading ./ and trailing .stories.svelte
		const cleaned = path.replace(/^\.\//, '').replace(/\.stories\.svelte$/, '');
		const parts = cleaned.split('/');

		if (parts.length === 1) {
			// Single file like "Button.stories.svelte" -> section: "Components", fileName: "Button"
			return {
				section: 'Components',
				fileName: parts[0]
			};
		} else {
			// Path like "buttons/Button.stories.svelte" -> section: "Buttons", fileName: "Button"
			const section = parts[0]
				.split('-')
				.map((word) => word.charAt(0).toUpperCase() + word.slice(1))
				.join(' ');
			const fileName = parts[parts.length - 1];
			return { section, fileName };
		}
	}

	// Context for Story components to register themselves
	const catalogContext = {
		registerStory: (id: string, storyTitle: string, section: string, render: () => any) => {
			registeredStories = [
				...registeredStories,
				{
					id,
					title: storyTitle,
					section,
					render
				}
			];
			// Select first story by default
			if (selectedId === '') {
				selectedId = id;
			}
		},
		get selectedId() {
			return selectedId;
		}
	};

	setContext('catalog', catalogContext);

	// Load all story files
	onMount(async () => {
		const modules = [];

		for (const [path, loader] of Object.entries(stories)) {
			const module = await loader();
			const { section, fileName } = parseStoryPath(path);

			// Set context for this stories file
			modules.push({
				component: module.default,
				section,
				fileName,
				path
			});
		}

		loadedModules = modules;
		loading = false;
	});

	// Group stories by section
	let groupedStories = $derived.by(() => {
		const sections: { [key: string]: StoryItem[] } = {};
		registeredStories.forEach((story) => {
			if (!sections[story.section]) {
				sections[story.section] = [];
			}
			sections[story.section].push(story);
		});
		return sections;
	});

	let selectedStory = $derived(registeredStories.find((s) => s.id === selectedId));
</script>

<div class="catalog">
	<aside class="sidebar" class:collapsed={!sidebarOpen}>
		<div class="sidebar-header">
			<h1 class="sidebar-title">{title}</h1>
			<button class="sidebar-toggle" onclick={toggleSidebar} aria-label="Toggle sidebar">
				{#if sidebarOpen}
					<svg width="16" height="16" viewBox="0 0 16 16" fill="none">
						<path
							d="M10 12L6 8L10 4"
							stroke="currentColor"
							stroke-width="2"
							stroke-linecap="round"
							stroke-linejoin="round"
						/>
					</svg>
				{:else}
					<svg width="16" height="16" viewBox="0 0 16 16" fill="none">
						<path
							d="M6 4L10 8L6 12"
							stroke="currentColor"
							stroke-width="2"
							stroke-linecap="round"
							stroke-linejoin="round"
						/>
					</svg>
				{/if}
			</button>
		</div>
		<nav class="sidebar-nav">
			{#if loading}
				<div class="loading">Loading stories...</div>
			{:else}
				{#each Object.entries(groupedStories) as [section, stories] (section)}
					<div class="nav-section">
						<div class="nav-section-title">{section}</div>
						{#each stories as story (story.id)}
							<button
								class="nav-variant-link"
								class:active={selectedId === story.id}
								onclick={() => selectStory(story.id)}
							>
								{story.title}
							</button>
						{/each}
					</div>
				{/each}
			{/if}
		</nav>
	</aside>

	<main class="main-content">
		{#if selectedStory}
			<div class="canvas-header">
				<div class="canvas-breadcrumb">
					<span class="breadcrumb-section">{selectedStory.section}</span>
					<span class="breadcrumb-separator">/</span>
					<span class="breadcrumb-variant">{selectedStory.title}</span>
				</div>
			</div>
		{/if}

		<div class="canvas">
			<div class="canvas-content">
				{#if loading}
					<div class="loading-state">
						<div class="spinner"></div>
						<p>Loading stories...</p>
					</div>
				{:else}
					<!-- Render all story files (they contain Story components) -->
					{#each loadedModules as module (module.path)}
						<div style="display: contents;">
							{@const Component = module.component}
							<Component section={module.section} fileName={module.fileName} />
						</div>
					{/each}

					{#if registeredStories.length === 0}
						<div class="empty-state">
							<svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="currentColor">
								<rect x="3" y="3" width="18" height="18" rx="2" ry="2" stroke-width="2" />
								<line x1="9" y1="9" x2="15" y2="9" stroke-width="2" />
								<line x1="9" y1="15" x2="15" y2="15" stroke-width="2" />
							</svg>
							<h2>No stories found</h2>
							<p>Add .stories.svelte files to see them here</p>
						</div>
					{/if}
				{/if}
			</div>
		</div>
	</main>

	<button class="mobile-toggle" onclick={toggleSidebar} aria-label="Toggle menu">
		<svg width="20" height="20" viewBox="0 0 20 20" fill="none">
			<path
				d="M3 5H17M3 10H17M3 15H17"
				stroke="currentColor"
				stroke-width="2"
				stroke-linecap="round"
			/>
		</svg>
	</button>
</div>

<style>
	.catalog {
		display: flex;
		min-height: 100vh;
		background: #ffffff;
		font-family:
			system-ui,
			-apple-system,
			BlinkMacSystemFont,
			'Segoe UI',
			Roboto,
			sans-serif;
		position: relative;
	}

	/* Sidebar */
	.sidebar {
		width: 280px;
		background: #f6f9fc;
		border-right: 1px solid #e3e8ef;
		display: flex;
		flex-direction: column;
		position: fixed;
		left: 0;
		top: 0;
		height: 100vh;
		transition: transform 0.3s ease;
		z-index: 100;
	}

	.sidebar.collapsed {
		transform: translateX(-280px);
	}

	.sidebar-header {
		padding: 1.25rem 1rem;
		border-bottom: 1px solid #e3e8ef;
		display: flex;
		align-items: center;
		justify-content: space-between;
		background: #ffffff;
		flex-shrink: 0;
	}

	.sidebar-title {
		margin: 0;
		font-size: 1.125rem;
		font-weight: 600;
		color: #1a1a1a;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.sidebar-toggle {
		background: none;
		border: none;
		padding: 0.25rem;
		cursor: pointer;
		color: #6b7280;
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 4px;
		transition: all 0.2s;
	}

	.sidebar-toggle:hover {
		background: #f3f4f6;
		color: #1a1a1a;
	}

	.sidebar-nav {
		flex: 1;
		overflow-y: auto;
		padding: 1rem 0;
	}

	.loading {
		padding: 1rem;
		text-align: center;
		color: #6b7280;
		font-size: 0.875rem;
	}

	.nav-section {
		margin-bottom: 1.5rem;
	}

	.nav-section-title {
		padding: 0.5rem 1rem;
		font-size: 0.75rem;
		font-weight: 600;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		color: #6b7280;
		margin: 0 0.5rem 0.25rem;
	}

	.nav-variant-link {
		display: block;
		width: calc(100% - 1rem);
		padding: 0.5rem 1rem;
		margin: 0 0.5rem;
		color: #4b5563;
		text-decoration: none;
		font-size: 0.9rem;
		font-weight: 500;
		border-radius: 6px;
		transition: all 0.2s;
		border: none;
		background: none;
		cursor: pointer;
		text-align: left;
	}

	.nav-variant-link:hover {
		background: #e5e7eb;
		color: #1a1a1a;
	}

	.nav-variant-link.active {
		background: #dbeafe;
		color: #1e40af;
	}

	/* Main Content */
	.main-content {
		flex: 1;
		margin-left: 280px;
		transition: margin-left 0.3s ease;
		background: #ffffff;
		min-height: 100vh;
		display: flex;
		flex-direction: column;
	}

	.sidebar.collapsed + .main-content {
		margin-left: 0;
	}

	.canvas-header {
		padding: 1.5rem 2rem;
		border-bottom: 1px solid #e5e7eb;
		background: #fafbfc;
	}

	.canvas-breadcrumb {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		font-size: 0.875rem;
	}

	.breadcrumb-section {
		color: #6b7280;
		font-weight: 500;
	}

	.breadcrumb-separator {
		color: #d1d5db;
	}

	.breadcrumb-variant {
		color: #1a1a1a;
		font-weight: 600;
		font-size: 1.25rem;
	}

	.canvas {
		flex: 1;
		padding: 3rem 2rem;
		display: flex;
		align-items: center;
		justify-content: center;
		min-height: 400px;
	}

	.canvas-content {
		width: 100%;
	}

	.loading-state {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		color: #6b7280;
		gap: 1rem;
	}

	.spinner {
		width: 40px;
		height: 40px;
		border: 3px solid #e5e7eb;
		border-top-color: #3b82f6;
		border-radius: 50%;
		animation: spin 0.8s linear infinite;
	}

	@keyframes spin {
		to {
			transform: rotate(360deg);
		}
	}

	.empty-state {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		color: #9ca3af;
		padding: 3rem;
	}

	.empty-state svg {
		margin-bottom: 1rem;
	}

	.empty-state h2 {
		margin: 0 0 0.5rem 0;
		color: #6b7280;
		font-size: 1.25rem;
	}

	.empty-state p {
		margin: 0;
		color: #9ca3af;
	}

	/* Mobile Toggle */
	.mobile-toggle {
		position: fixed;
		top: 1rem;
		left: 1rem;
		z-index: 99;
		background: #ffffff;
		border: 1px solid #e3e8ef;
		border-radius: 6px;
		padding: 0.5rem;
		cursor: pointer;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
		color: #1a1a1a;
		transition: all 0.2s;
		display: none;
	}

	.sidebar.collapsed ~ .mobile-toggle {
		display: block;
	}

	.mobile-toggle:hover {
		background: #f9fafb;
	}

	/* Responsive */
	@media (max-width: 768px) {
		.sidebar {
			transform: translateX(-280px);
		}

		.sidebar:not(.collapsed) {
			transform: translateX(0);
		}

		.main-content {
			margin-left: 0;
		}

		.mobile-toggle {
			display: block;
		}

		.sidebar-toggle {
			display: none;
		}

		.sidebar:not(.collapsed) ~ .mobile-toggle {
			left: 300px;
		}

		.canvas {
			padding: 2rem 1rem;
		}

		.canvas-header {
			padding: 1rem 1.5rem;
		}
	}

	/* Scrollbar styling */
	.sidebar-nav::-webkit-scrollbar {
		width: 8px;
	}

	.sidebar-nav::-webkit-scrollbar-track {
		background: transparent;
	}

	.sidebar-nav::-webkit-scrollbar-thumb {
		background: #d1d5db;
		border-radius: 4px;
	}

	.sidebar-nav::-webkit-scrollbar-thumb:hover {
		background: #9ca3af;
	}
</style>
