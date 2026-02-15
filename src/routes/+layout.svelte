<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import { ToastProvider, ToastViewport, type ToastPosition } from '$lib/components/toast';
	import type { Snippet } from 'svelte';
	import { setContext } from 'svelte';
	import '../app.css';

	interface Props {
		children: Snippet;
	}

	const { children }: Props = $props();

	// Reactive position state that can be updated by child components
	let currentPosition = $state<ToastPosition>('top-right');

	// Expose position setter via context for child components
	setContext('toast-position-control', {
		get position() {
			return currentPosition;
		},
		setPosition: (pos: ToastPosition) => {
			currentPosition = pos;
		}
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<ToastProvider position={currentPosition} defaultDuration={5000} maxToasts={5}>
	<div class="app-layout">
		<div class="app-body">
			<div class="app-container">
				<main class="main-content">
					{@render children()}
				</main>
			</div>
		</div>
	</div>

	<!-- Viewport renders all toasts with dynamic position -->
	<ToastViewport position={currentPosition} />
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
