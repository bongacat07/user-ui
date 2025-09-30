<script lang="ts">
	import Sidebar from './Sidebar.svelte';
	import AppHeader from './AppHeader.svelte';
	import '../app.css';

	let { children } = $props();
	
	let sidebarOpen = $state(true);
	
	function toggleSidebar() {
		sidebarOpen = !sidebarOpen;
	}
</script>

<div class="app">
	<AppHeader {sidebarOpen} {toggleSidebar} />
	<Sidebar bind:isOpen={sidebarOpen} />
	
	<div class="main-container" class:sidebar-collapsed={!sidebarOpen}>
		<main class="main-content">
			{@render children()}
		</main>
	</div>
</div>

<style>
	.app {
		display: flex;
		flex-direction: column;
		min-height: 100vh;
		background: hsl(var(--background));
	}

	.main-container {
		flex: 1;
		margin-left: 220px;
		margin-top: 70px;
		display: flex;
		flex-direction: column;
		min-height: calc(100vh - 70px);
		transition: margin-left 0.3s ease;
	}

	.main-container.sidebar-collapsed {
		margin-left: 60px;
	}

	.main-content {
		flex: 1;
		padding: 2rem;
		overflow-y: auto;
		background: linear-gradient(135deg, 
			hsl(var(--background)) 0%, 
			hsl(var(--muted) / 0.1) 50%, 
			hsl(var(--background)) 100%);
		position: relative;
	}

	.main-content::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: 
			radial-gradient(circle at 20% 80%, hsl(var(--primary) / 0.1) 0%, transparent 50%),
			radial-gradient(circle at 80% 20%, hsl(var(--secondary) / 0.1) 0%, transparent 50%),
			radial-gradient(circle at 40% 40%, hsl(var(--accent) / 0.05) 0%, transparent 50%);
		pointer-events: none;
		z-index: -1;
	}

	@media (max-width: 768px) {
		.main-container {
			margin-left: 0;
			margin-top: 70px;
		}
		
		.main-container.sidebar-collapsed {
			margin-left: 0;
		}
		
		.main-content {
			padding: 1rem;
		}
	}
</style>
