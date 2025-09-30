<script lang="ts">
	import { Button } from '$lib/components/ui/button';
	import { Avatar, AvatarFallback, AvatarImage } from '$lib/components/ui/avatar';
	import { Badge } from '$lib/components/ui/badge';
	import { Separator } from '$lib/components/ui/separator';
	import ThemeToggle from './ThemeToggle.svelte';

	export let sidebarOpen = false;
	export let toggleSidebar = () => {};

	// Mock user data - in a real app this would come from a store or API
	const user = {
		name: "John Doe",
		avatar: "/api/placeholder/32/32",
		badge: "Premium"
	};
</script>

<header class="app-header">
	<div class="header-left">
		<Button 
			variant="ghost" 
			size="icon" 
			class="sidebar-toggle"
			onclick={toggleSidebar}
			aria-label="Toggle sidebar"
		>
			<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
			</svg>
		</Button>
		
		<div class="header-title">
			<h1 class="title">Trip Planner</h1>
			<p class="subtitle">Plan your perfect adventure</p>
		</div>
	</div>

	<div class="header-right">
		<ThemeToggle />
		
		
	</div>
</header>

<style>
	.app-header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 1rem 2rem;
		background: linear-gradient(135deg, 
			hsl(var(--background)) 0%, 
			hsl(var(--muted)) 50%, 
			hsl(var(--background)) 100%);
		backdrop-filter: blur(20px);
		-webkit-backdrop-filter: blur(20px);
		border-bottom: 1px solid hsl(var(--border) / 0.3);
		box-shadow: 
			0 4px 6px -1px rgba(0, 0, 0, 0.1),
			0 2px 4px -1px rgba(0, 0, 0, 0.06),
			inset 0 1px 0 rgba(255, 255, 255, 0.1);
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		z-index: 20;
		height: 70px;
	}

	.header-left {
		display: flex;
		align-items: center;
		gap: 1rem;
	}

	.sidebar-toggle {
		display: flex;
		align-items: center;
		justify-content: center;
		width: 40px;
		height: 40px;
		border-radius: 12px;
		background: linear-gradient(135deg, 
			hsl(var(--primary) / 0.1) 0%, 
			hsl(var(--secondary) / 0.1) 100%);
		backdrop-filter: blur(10px);
		-webkit-backdrop-filter: blur(10px);
		border: 1px solid hsl(var(--border) / 0.3);
		box-shadow: 
			0 2px 4px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.2);
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
	}

	.sidebar-toggle:hover {
		background: linear-gradient(135deg, 
			hsl(var(--primary) / 0.2) 0%, 
			hsl(var(--secondary) / 0.2) 100%);
		transform: translateY(-1px);
		box-shadow: 
			0 4px 8px rgba(0, 0, 0, 0.15),
			inset 0 1px 0 rgba(255, 255, 255, 0.3);
	}

	.header-title {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.title {
		font-size: 1.25rem;
		font-weight: 600;
		font-family: 'Mulish', sans-serif;
		margin: 0;
		color: hsl(var(--foreground));
	}

	.subtitle {
		font-size: 0.875rem;
		font-weight: 400;
		font-family: 'Mulish', sans-serif;
		margin: 0;
		color: hsl(var(--muted-foreground));
	}

	.header-right {
		display: flex;
		align-items: center;
		gap: 0.75rem;
	}

	.user-info {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.5rem 1rem;
		border-radius: 16px;
		background: linear-gradient(135deg, 
			hsl(var(--muted) / 0.3) 0%, 
			hsl(var(--accent) / 0.1) 100%);
		backdrop-filter: blur(10px);
		-webkit-backdrop-filter: blur(10px);
		border: 1px solid hsl(var(--border) / 0.3);
		box-shadow: 
			0 2px 4px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.1);
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
	}

	.user-info:hover {
		background: linear-gradient(135deg, 
			hsl(var(--accent) / 0.2) 0%, 
			hsl(var(--primary) / 0.1) 100%);
		transform: translateY(-1px);
		box-shadow: 
			0 4px 8px rgba(0, 0, 0, 0.15),
			inset 0 1px 0 rgba(255, 255, 255, 0.2);
	}

	.user-details {
		display: flex;
		flex-direction: column;
		align-items: flex-end;
		gap: 0.25rem;
	}

	.user-name {
		font-size: 0.875rem;
		font-weight: 500;
		font-family: 'Mulish', sans-serif;
		color: hsl(var(--foreground));
	}

	.user-badge {
		font-size: 0.75rem;
		padding: 0.125rem 0.5rem;
	}

	.user-avatar {
		width: 32px;
		height: 32px;
	}

	@media (max-width: 768px) {
		.app-header {
			padding: 1rem;
		}
		
		.header-title .subtitle {
			display: none;
		}
		
		.user-details {
			display: none;
		}
	}
</style>
