<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import { ToastProvider, ToastViewport } from '$lib/components/toast';
	import type { Snippet } from 'svelte';
	import { setContext } from 'svelte';
	import '../app.css';

	interface Props {
		children: Snippet;
	}

	const { children }: Props = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<ToastProvider position="top-center" defaultDuration={5000} maxToasts={5}>
	<div class="app-layout">
		<div class="app-body">
			<div class="app-container">
				<main class="main-content">
					{@render children()}
				</main>
			</div>
		</div>
	</div>

	<!-- Viewport renders all toasts -->
	<ToastViewport />
</ToastProvider>

<style>
	.app-layout {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
	}

	.app-body {
		display: flex;
		flex: 1;
	}

	.main-content {
		flex: 1;
		padding: 2rem;
	}
</style>
