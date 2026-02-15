<div class="demo">
	<h1>Toast Demo</h1>

	<div class="buttons">
		<button onclick={handleSave}>Save Document</button>
		<button onclick={showExamples}>Show All Types</button>
		<button onclick={showCustom}>Custom Duration</button>
		<button onclick={() => toast.dismissAll()}>Dismiss All</button>
	</div>
</div>
