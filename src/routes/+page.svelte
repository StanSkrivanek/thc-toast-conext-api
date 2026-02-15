<script lang="ts">
	import { getToastContext } from '$lib/components/toast';

	const toast = getToastContext();

	// Simulated async operation
	async function saveDocument() {
		return new Promise((resolve) => setTimeout(resolve, 500));
	}

	async function handleSave() {
		try {
			await saveDocument();
			toast.success('Document saved successfully!');
		} catch (err) {
			toast.error('Failed to save document. Please try again.');
		}
	}

	function showExamples() {
		toast.info('This is an informational message');
		toast.success('Operation completed!');
		toast.warning('Your session expires in 5 minutes', 10000);
		toast.error('Something went wrong');
	}

	function showCustom() {
		// Using the full options API
		const id = toast.show({
			message: 'This toast stays until dismissed',
			type: 'info',
			duration: 0 // 0 = no auto-dismiss
		});

		// You can dismiss programmatically later
		// setTimeout(() => toast.dismiss(id), 8000);
	}
</script>

<div class="demo">
	<h1>Toast Demo</h1>

	<div class="buttons">
		<button onclick={handleSave}>Save Document</button>
		<button onclick={showExamples}>Show All Types</button>
		<button onclick={showCustom}>Custom Duration</button>
		<button onclick={() => toast.dismissAll()}>Dismiss All</button>
	</div>
</div>
