<script lang="ts">
	import { getToastContext, type ToastPosition } from '$lib/components/toast';
	import {
		Accessibility,
		ArrowDownLeft,
		ArrowDownRight,
		ArrowUpLeft,
		ArrowUpRight,
		FileCode,
		MapPin,
		Palette,
		Target,
		Zap,
		type Icon
	} from 'lucide-svelte';
	import { getContext } from 'svelte';

	const toast = getToastContext();

	// Get position control from layout context
	const positionControl = getContext<{
		position: ToastPosition;
		setPosition: (pos: ToastPosition) => void;
	}>('toast-position-control');

	// Position options for the demo
	const positions: { label: string; value: ToastPosition; icon: typeof Icon }[] = [
		{ label: 'Top Left', value: 'top-left', icon: ArrowUpLeft },
		{ label: 'Top Right', value: 'top-right', icon: ArrowUpRight },
		{ label: 'Bottom Left', value: 'bottom-left', icon: ArrowDownLeft },
		{ label: 'Bottom Right', value: 'bottom-right', icon: ArrowDownRight }
	];

	function setPosition(pos: ToastPosition) {
		positionControl.setPosition(pos);
		toast.info(`Position changed to ${pos}`);
	}

	function showAllTypes() {
		toast.info('This is an info message');
		setTimeout(() => toast.success('Success! Operation completed'), 200);
		setTimeout(() => toast.warning('Warning: Check your settings'), 400);
		setTimeout(() => toast.error('Error: Something went wrong'), 600);
	}

	function showPersistent() {
		toast.show({
			message: 'This toast stays until you dismiss it manually',
			type: 'info',
			duration: 0 // 0 = no auto-dismiss
		});
	}
</script>

<div class="landing">
	<!-- Hero Section -->
	<header class="hero">
		<span class="badge">Svelte 5 Ready</span>
		<h1 class="title">Toast with Context API</h1>
		<p class="subtitle">
			A lightweight, accessible toast notification system built for Svelte 5 using the powerful
			Context API pattern
		</p>
		<p class="hero-desc">
			Display beautiful, non-intrusive notifications to your users. Built with TypeScript, fully
			accessible, and designed to integrate seamlessly with your Svelte application.
		</p>
	</header>

	<!-- Interactive Demo -->
	<section class="demo-intro">
		<h2>Interactive Demo</h2>
		<p>
			Try it yourself! Click the buttons below to see toasts in action. Change the position to see
			how they adapt.
		</p>
	</section>

	<!-- Position Selector -->
	<section class="section">
		<h2 class="section-title">Display Position</h2>
		<p class="section-desc">Click to change where toasts appear</p>

		<div class="position-grid">
			{#each positions as pos (pos.value)}
				<button
					class="position-btn"
					class:active={positionControl.position === pos.value}
					onclick={() => setPosition(pos.value)}
				>
					<pos.icon size={20} />
					<span class="position-label">{pos.label}</span>
				</button>
			{/each}
		</div>
	</section>

	<!-- Toast Actions -->
	<section class="section">
		<h2 class="section-title">Toast Types</h2>
		<p class="section-desc">Trigger different toast variations</p>

		<div class="actions">
			<button class="action-btn info" onclick={() => toast.info('This is an info toast')}>
				Info
			</button>
			<button class="action-btn success" onclick={() => toast.success('Operation successful!')}>
				Success
			</button>
			<button class="action-btn warning" onclick={() => toast.warning('Please check your input')}>
				Warning
			</button>
			<button class="action-btn error" onclick={() => toast.error('An error occurred')}>
				Error
			</button>
		</div>

		<div class="actions-secondary">
			<button class="secondary-btn" onclick={showAllTypes}> Show All Types </button>
			<button class="secondary-btn" onclick={showPersistent}> Persistent Toast </button>
			<button class="secondary-btn" onclick={() => toast.dismissAll()}> Dismiss All </button>
		</div>
	</section>

	<!-- Features -->
	<section class="features">
		<div class="feature">
			<div class="feature-icon">
				<Target size={32} strokeWidth={1.5} />
			</div>
			<h3>Context API</h3>
			<p>Access toast functions anywhere in your component tree without prop drilling</p>
		</div>
		<div class="feature">
			<div class="feature-icon">
				<MapPin size={32} strokeWidth={1.5} />
			</div>
			<h3>Flexible Positioning</h3>
			<p>
				6 position options: top-left, top-center, top-right, bottom-left, bottom-center,
				bottom-right
			</p>
		</div>
		<div class="feature">
			<div class="feature-icon">
				<Accessibility size={32} strokeWidth={1.5} />
			</div>
			<h3>Accessible</h3>
			<p>Built with ARIA live regions and proper focus management</p>
		</div>
		<div class="feature">
			<div class="feature-icon">
				<Zap size={32} strokeWidth={1.5} />
			</div>
			<h3>Lightweight</h3>
			<p>Zero dependencies, minimal bundle size, maximum performance</p>
		</div>
		<div class="feature">
			<div class="feature-icon">
				<Palette size={32} strokeWidth={1.5} />
			</div>
			<h3>Customizable</h3>
			<p>CSS variables for easy theming and style overrides</p>
		</div>
		<div class="feature">
			<div class="feature-icon">
				<FileCode size={32} strokeWidth={1.5} />
			</div>
			<h3>TypeScript</h3>
			<p>Full type safety with exported types for your IDE</p>
		</div>
	</section>

	<!-- Quick Start -->
	<section class="section code-section">
		<h2 class="section-title">Quick Start</h2>
		<p class="section-desc">Get up and running in minutes with just a few lines of code</p>

		<div class="step">
			<span class="step-number">1</span>
			<div class="step-content">
				<h4>Wrap your app with ToastProvider</h4>
				<pre class="code-block"><code
						>&lt;script&gt;
  import &#123; ToastProvider, ToastViewport &#125; from '$lib/components/toast';
&lt;/script&gt;

&lt;ToastProvider maxToasts=&#123;5&#125;&gt;
  &#123; @render children() &#125;
  &lt;ToastViewport position=&#123currentPosition&#125 /&gt;
&lt;/ToastProvider&gt;</code
					></pre>
			</div>
		</div>

		<div class="step">
			<span class="step-number">2</span>
			<div class="step-content">
				<h4>Use toasts anywhere in your app</h4>
				<pre class="code-block"><code
						>&lt;script&gt;
  import &#123; getToastContext &#125; from '$lib/components/toast';
  
  const toast = getToastContext();
  
  function handleSave() &#123;
    toast.success('Document saved!');
  &#125;
&lt;/script&gt;

&lt;button onclick=&#123;handleSave&#125;&gt;Save&lt;/button&gt;</code
					></pre>
			</div>
		</div>
	</section>

	<!-- API Reference -->
	<section class="section">
		<h2 class="section-title">API Reference</h2>
		<p class="section-desc">Complete API documentation for the toast context</p>

		<div class="api-table">
			<div class="api-row header">
				<span class="api-method">Method</span>
				<span class="api-desc">Description</span>
			</div>
			<div class="api-row">
				<code class="api-method">toast.info(message, duration?)</code>
				<span class="api-desc">Show an informational toast</span>
			</div>
			<div class="api-row">
				<code class="api-method">toast.success(message, duration?)</code>
				<span class="api-desc">Show a success toast</span>
			</div>
			<div class="api-row">
				<code class="api-method">toast.warning(message, duration?)</code>
				<span class="api-desc">Show a warning toast</span>
			</div>
			<div class="api-row">
				<code class="api-method">toast.error(message, duration?)</code>
				<span class="api-desc">Show an error toast</span>
			</div>
			<div class="api-row">
				<code class="api-method">toast.show(options)</code>
				<span class="api-desc">Show toast with full options control</span>
			</div>
			<div class="api-row">
				<code class="api-method">toast.dismiss(id)</code>
				<span class="api-desc">Dismiss a specific toast by ID</span>
			</div>
			<div class="api-row">
				<code class="api-method">toast.dismissAll()</code>
				<span class="api-desc">Dismiss all visible toasts</span>
			</div>
		</div>
	</section>

	<!-- Provider Props -->
	<section class="section">
		<h2 class="section-title">Provider Configuration</h2>
		<p class="section-desc">Customize the ToastProvider behavior with these props</p>

		<div class="api-table">
			<div class="api-row header">
				<span class="api-method">Prop</span>
				<span class="api-desc">Default</span>
				<span class="api-type">Description</span>
			</div>
			<div class="api-row">
				<code class="api-method">position</code>
				<span class="api-desc">'bottom-right'</span>
				<span class="api-type">Where toasts appear on screen</span>
			</div>
			<div class="api-row">
				<code class="api-method">defaultDuration</code>
				<span class="api-desc">5000</span>
				<span class="api-type">Auto-dismiss time in milliseconds</span>
			</div>
			<div class="api-row">
				<code class="api-method">maxToasts</code>
				<span class="api-desc">5</span>
				<span class="api-type">Maximum visible toasts at once</span>
			</div>
		</div>
	</section>

	<!-- Footer -->
	<footer class="footer">
		<p>Built with Svelte 5 and the Context API pattern</p>
		<p class="footer-sub">Accessible, type-safe, and ready for production</p>
	</footer>
</div>

<style>
	.landing {
		max-width: 900px;
		margin: 0 auto;
		padding: 2rem 1rem;
	}

	/* Hero */
	.hero {
		text-align: center;
		margin-bottom: 2rem;
	}

	.badge {
		display: inline-block;
		background: #ff6347;
		color: white;
		font-size: 0.75rem;
		font-weight: 600;
		padding: 0.35rem 0.75rem;
		border-radius: 999px;
		margin-bottom: 1rem;
		text-transform: uppercase;
		letter-spacing: 0.05em;
	}

	.title {
		font-size: 2.75rem;
		font-weight: 800;
		color: var(--color-foreground);
		margin: 0 0 0.75rem;
		line-height: 1.1;
	}

	.subtitle {
		font-size: 1.25rem;
		color: var(--color-foreground);
		margin: 0 0 1rem;
		font-weight: 500;
	}

	.hero-desc {
		font-size: 1rem;
		color: var(--color-muted-foreground);
		margin: 0;
		max-width: 600px;
		margin-inline: auto;
		line-height: 1.6;
	}

	/* Demo Intro */
	.demo-intro {
		text-align: center;
		margin-bottom: 1.5rem;
		padding: 1.5rem;
		background: var(--color-muted);
		border-radius: var(--radius-lg);
		border: 1px solid var(--color-border);
	}

	.demo-intro h2 {
		font-size: 1.5rem;
		margin: 0 0 0.5rem;
		color: var(--color-foreground);
	}

	.demo-intro p {
		margin: 0;
		color: var(--color-muted-foreground);
	}

	/* Sections */
	.section {
		background: var(--color-card);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-lg);
		padding: 1.5rem;
		margin-bottom: 1.5rem;
	}

	.section-title {
		font-size: 1.25rem;
		font-weight: 600;
		margin: 0 0 0.25rem;
		color: var(--color-foreground);
	}

	.section-desc {
		color: var(--color-muted-foreground);
		margin: 0 0 1.25rem;
		font-size: 0.875rem;
	}

	/* Position Grid */
	.position-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 0.75rem;
	}

	.position-btn {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
		padding: 1rem;
		border: 2px solid var(--color-border);
		border-radius: var(--radius-md);
		background: var(--color-background);
		cursor: pointer;
		transition: all 0.2s ease;
		font-size: 0.9rem;
	}

	.position-btn:hover {
		border-color: orangered;
		background: var(--color-muted);
	}

	.position-btn.active {
		border-color: orangered;
		background: orangered;
		color: white;
	}

	.position-label {
		font-weight: 500;
	}

	/* Action Buttons */
	.actions {
		display: flex;
		flex-wrap: wrap;
		gap: 0.75rem;
		margin-bottom: 1rem;
	}

	.action-btn {
		flex: 1;
		min-width: 100px;
		padding: 0.75rem 1rem;
		border: none;
		border-radius: var(--radius-md);
		font-size: 0.9rem;
		font-weight: 500;
		cursor: pointer;
		transition:
			opacity 0.2s,
			transform 0.1s;
	}

	.action-btn:hover {
		opacity: 0.9;
	}

	.action-btn:active {
		transform: scale(0.98);
	}

	.action-btn.info {
		background: var(--color-info);
		color: var(--color-info-foreground);
	}

	.action-btn.success {
		background: var(--color-success);
		color: var(--color-success-foreground);
	}

	.action-btn.warning {
		background: var(--color-warning);
		color: var(--color-warning-foreground);
	}

	.action-btn.error {
		background: var(--color-error);
		color: var(--color-error-foreground);
	}

	.actions-secondary {
		display: flex;
		gap: 0.75rem;
	}

	.secondary-btn {
		flex: 1;
		padding: 0.75rem 1rem;
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		background: var(--color-background);
		font-size: 0.9rem;
		cursor: pointer;
		transition: background 0.2s;
	}

	.secondary-btn:hover {
		background: var(--color-muted);
	}

	/* Features */
	.features {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 1rem;
		margin: 2rem 0;
	}

	.feature {
		text-align: center;
		padding: 1.5rem 1rem;
		background: var(--color-card);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-lg);
		transition:
			transform 0.2s,
			box-shadow 0.2s;
	}

	.feature:hover {
		transform: translateY(-2px);
		box-shadow: var(--shadow-md);
	}

	.feature-icon {
		display: flex;
		align-items: center;
		justify-content: center;
		margin-bottom: 0.75rem;
		color: orangered;
	}

	.feature h3 {
		font-size: 1rem;
		font-weight: 600;
		margin: 0 0 0.5rem;
		color: var(--color-foreground);
	}

	.feature p {
		font-size: 0.8rem;
		color: var(--color-muted-foreground);
		margin: 0;
		line-height: 1.4;
	}

	/* Code Section */
	.code-section {
		background: var(--color-card);
	}

	.step {
		display: flex;
		gap: 1rem;
		margin-bottom: 1.5rem;
	}

	.step:last-child {
		margin-bottom: 0;
	}

	.step-number {
		display: flex;
		align-items: center;
		justify-content: center;
		width: 2rem;
		height: 2rem;
		background: orangered;
		color: white;
		border-radius: 50%;
		font-weight: 600;
		font-size: 0.875rem;
		flex-shrink: 0;
	}

	.step-content {
		flex: 1;
		min-width: 0;
	}

	.step-content h4 {
		margin: 0 0 0.75rem;
		font-size: 1rem;
		font-weight: 600;
		color: var(--color-foreground);
	}

	.code-block {
		background: var(--color-foreground);
		color: var(--color-background);
		padding: 1rem;
		border-radius: var(--radius-md);
		overflow-x: auto;
		font-size: 0.8rem;
		line-height: 1.5;
		margin: 0;
	}

	.code-block code {
		font-family: 'Fira Code', 'Monaco', 'Consolas', monospace;
		white-space: pre;
	}

	/* API Table */
	.api-table {
		border: 1px solid var(--color-border);
		border-radius: var(--radius-md);
		overflow: hidden;
	}

	.api-row {
		display: grid;
		grid-template-columns: 1fr 1fr;
		padding: 0.75rem 1rem;
		gap: 1rem;
		border-bottom: 1px solid var(--color-border);
		align-items: center;
	}

	.api-row:last-child {
		border-bottom: none;
	}

	.api-row.header {
		background: var(--color-muted);
		font-weight: 600;
		font-size: 0.8rem;
		text-transform: uppercase;
		letter-spacing: 0.05em;
		color: var(--color-muted-foreground);
	}

	.api-row:not(.header):hover {
		background: var(--color-muted);
	}

	.api-method {
		font-family: 'Fira Code', monospace;
		font-size: 0.85rem;
		color: orangered;
	}

	.api-desc {
		font-size: 0.875rem;
		color: var(--color-muted-foreground);
	}

	.api-type {
		font-size: 0.875rem;
		color: var(--color-muted-foreground);
	}

	/* 3-column API table for config */
	.section:has(.api-row .api-type) .api-row {
		grid-template-columns: 1fr 0.75fr 1.5fr;
	}

	/* Footer */
	.footer {
		text-align: center;
		padding: 2rem 1rem;
		margin-top: 2rem;
		border-top: 1px solid var(--color-border);
	}

	.footer p {
		margin: 0;
		color: var(--color-foreground);
		font-weight: 500;
	}

	.footer-sub {
		margin-top: 0.25rem !important;
		font-size: 0.875rem;
		color: var(--color-muted-foreground) !important;
		font-weight: 400 !important;
	}

	/* Responsive */
	@media (max-width: 600px) {
		.title {
			font-size: 2rem;
		}

		.subtitle {
			font-size: 1.1rem;
		}

		.features {
			grid-template-columns: repeat(2, 1fr);
		}

		.actions {
			flex-direction: column;
		}

		.action-btn {
			min-width: auto;
		}

		.step {
			flex-direction: column;
		}

		.api-row {
			grid-template-columns: 1fr !important;
			gap: 0.25rem;
		}

		.api-row.header {
			display: none;
		}

		.api-method {
			font-size: 0.8rem;
		}
	}
</style>
