<script lang="ts">
	import { page } from '$app/state';
	import { Button } from '$lib/components/ui/button';
	import { Card, CardContent, CardHeader, CardTitle } from '$lib/components/ui/card';
	import { Avatar, AvatarFallback, AvatarImage } from '$lib/components/ui/avatar';
	import { Badge } from '$lib/components/ui/badge';
	import { Separator } from '$lib/components/ui/separator';

	export let isOpen = true;
</script>

<aside class="sidebar" class:collapsed={!isOpen}>
	{#if isOpen}
		<div class="sidebar-header">
			<Card>
				<CardHeader class="pb-3">
					<div class="flex items-center space-x-3">
						<Avatar>
							<AvatarImage src="/api/placeholder/40/40" alt="User" />
							<AvatarFallback>U</AvatarFallback>
						</Avatar>
						<div>
							<CardTitle class="text-sm">Pavitr Prabakar</CardTitle>
							<Badge variant="secondary" class="text-xs">Premium</Badge>
						</div>
					</div>
				</CardHeader>
			</Card>
		</div>
	{/if}

	<nav class="sidebar-nav">
		<ul class="nav-list">
			<li>
				<a href="/" class="nav-item" class:active={page.url.pathname === '/'}>
					<svg class="nav-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 7v10a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2H5a2 2 0 00-2-2z"></path>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 5a2 2 0 012-2h4a2 2 0 012 2v2H8V5z"></path>
					</svg>
					{#if isOpen}<span>Dashboard</span>{/if}
				</a>
			</li>
			<li>
				<a href="/trips" class="nav-item" class:active={page.url.pathname.startsWith('/trips')}>
					<svg class="nav-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
					</svg>
					{#if isOpen}<span>My Trips</span>{/if}
				</a>
			</li>
			<li>
				<a href="/plan" class="nav-item" class:active={page.url.pathname.startsWith('/plan')}>
					<svg class="nav-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.746 0 3.332.477 4.5 1.253v13C19.832 18.477 18.246 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path>
					</svg>
					{#if isOpen}<span>Plan Trip</span>{/if}
				</a>
			</li>
			<li>
				<a href="/destinations" class="nav-item" class:active={page.url.pathname.startsWith('/destinations')}>
					<svg class="nav-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
					</svg>
					{#if isOpen}<span>Discover</span>{/if}
				</a>
			</li>
		</ul>

		{#if isOpen}<Separator class="my-4" />{/if}

		<ul class="nav-list">
			<li>
				<a href="/favorites" class="nav-item" class:active={page.url.pathname.startsWith('/favorites')}>
					<svg class="nav-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
					</svg>
					{#if isOpen}<span>Favorites</span>{/if}
				</a>
			</li>
			<li>
				<a href="/history" class="nav-item" class:active={page.url.pathname.startsWith('/history')}>
					<svg class="nav-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path>
					</svg>
					{#if isOpen}<span>History</span>{/if}
				</a>
			</li>
		</ul>

		{#if isOpen}<Separator class="my-4" />{/if}

		<ul class="nav-list">
			<li>
				<a href="/settings" class="nav-item" class:active={page.url.pathname.startsWith('/settings')}>
					<svg class="nav-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
					</svg>
					{#if isOpen}<span>Settings</span>{/if}
				</a>
			</li>
			<li>
				<a href="/help" class="nav-item" class:active={page.url.pathname.startsWith('/help')}>
					<svg class="nav-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.228 9c.549-1.165 2.03-2 3.772-2 2.21 0 4 1.343 4 3 0 1.4-1.278 2.575-3.006 2.907-.542.104-.994.54-.994 1.093m0 3h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path>
					</svg>
					{#if isOpen}<span>Help & Support</span>{/if}
				</a>
			</li>
		</ul>
	</nav>
</aside>

<style>
	.sidebar {
		width: 220px;
		height: calc(100vh - 70px);
		background: linear-gradient(180deg, 
			hsl(var(--background)) 0%, 
			hsl(var(--muted) / 0.3) 50%, 
			hsl(var(--background)) 100%);
		backdrop-filter: blur(20px);
		-webkit-backdrop-filter: blur(20px);
		border-right: 1px solid hsl(var(--border) / 0.3);
		box-shadow: 
			4px 0 6px -1px rgba(0, 0, 0, 0.1),
			2px 0 4px -1px rgba(0, 0, 0, 0.06),
			inset 1px 0 0 rgba(255, 255, 255, 0.1);
		display: flex;
		flex-direction: column;
		position: fixed;
		left: 0;
		top: 70px;
		z-index: 5;
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
	}

	.sidebar.collapsed {
		width: 60px;
	}

	.sidebar-header {
		padding: 1rem;
		border-bottom: 1px solid hsl(var(--border) / 0.3);
		background: linear-gradient(135deg, 
			hsl(var(--muted) / 0.2) 0%, 
			hsl(var(--accent) / 0.1) 100%);
		backdrop-filter: blur(10px);
		-webkit-backdrop-filter: blur(10px);
	}

	.sidebar-nav {
		flex: 1;
		padding: 1rem 0;
		overflow-y: auto;
	}

	.nav-list {
		list-style: none;
		padding: 0;
		margin: 0;
	}

	.nav-item {
		display: flex;
		align-items: center;
		padding: 0.75rem 1rem;
		margin: 0.25rem 0.5rem;
		color: hsl(var(--foreground));
		text-decoration: none;
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
		border-radius: 12px;
		position: relative;
		justify-content: flex-start;
		background: transparent;
		backdrop-filter: blur(5px);
		-webkit-backdrop-filter: blur(5px);
	}

	.nav-item:hover {
		background: linear-gradient(135deg, 
			hsl(var(--accent) / 0.3) 0%, 
			hsl(var(--primary) / 0.1) 100%);
		color: hsl(var(--accent-foreground));
		transform: translateX(4px);
		box-shadow: 
			0 2px 4px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.1);
	}

	.nav-item.active {
		background: linear-gradient(135deg, 
			hsl(var(--primary) / 0.2) 0%, 
			hsl(var(--secondary) / 0.1) 100%);
		color: hsl(var(--primary-foreground));
		border-right: 3px solid hsl(var(--primary));
		box-shadow: 
			0 4px 8px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.2);
		transform: translateX(2px);
	}

	.nav-icon {
		width: 1.25rem;
		height: 1.25rem;
		margin-right: 0.75rem;
		flex-shrink: 0;
	}

	.nav-item span {
		font-size: 0.875rem;
		font-weight: 500;
		font-family: 'Mulish', sans-serif;
	}
</style>
