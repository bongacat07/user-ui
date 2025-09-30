<script lang="ts">
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '$lib/components/ui/card';
	import { Button } from '$lib/components/ui/button';
	import { Badge } from '$lib/components/ui/badge';
	import { Separator } from '$lib/components/ui/separator';

	// Travel groups state
	let showGroupModal = false;
	let newGroupName = '';
	let newMemberEmail = '';
	let newMemberName = '';
	let showAddMemberModal = false;
	let selectedGroup = null;

	// Mock travel groups data
	let travelGroups = [
		{
			id: 1,
			name: "Europe Adventure",
			members: [
				{ name: "John Doe", email: "john@example.com", role: "Admin" },
				{ name: "Jane Smith", email: "jane@example.com", role: "Member" },
				{ name: "Mike Johnson", email: "mike@example.com", role: "Member" }
			],
			destination: "Paris, France",
			status: "Planning"
		},
		{
			id: 2,
			name: "Beach Getaway",
			members: [
				{ name: "John Doe", email: "john@example.com", role: "Admin" },
				{ name: "Sarah Wilson", email: "sarah@example.com", role: "Member" }
			],
			destination: "Bali, Indonesia",
			status: "Confirmed"
		}
	];

	function createGroup() {
		if (newGroupName.trim()) {
			const newGroup = {
				id: travelGroups.length + 1,
				name: newGroupName,
				members: [
					{ name: "John Doe", email: "john@example.com", role: "Admin" }
				],
				destination: "TBD",
				status: "Planning"
			};
			travelGroups = [...travelGroups, newGroup];
			newGroupName = '';
			showGroupModal = false;
		}
	}

	function addMemberToGroup(groupId) {
		if (newMemberName.trim() && newMemberEmail.trim()) {
			const group = travelGroups.find(g => g.id === groupId);
			if (group) {
				group.members.push({
					name: newMemberName,
					email: newMemberEmail,
					role: "Member"
				});
				travelGroups = [...travelGroups];
				newMemberName = '';
				newMemberEmail = '';
				showAddMemberModal = false;
				selectedGroup = null;
			}
		}
	}

	function openAddMemberModal(group) {
		selectedGroup = group;
		showAddMemberModal = true;
	}
</script>

<svelte:head>
	<title>Trip Planner Dashboard</title>
	<meta name="description" content="Plan your perfect trip with our travel planner" />
</svelte:head>

<div class="dashboard">
	<!-- Top Section -->
	<div class="top-section">
		<div class="welcome-header">
			<h1 class="welcome-title">Welcome back, John!</h1>
			<p class="welcome-subtitle">Ready to plan your next adventure?</p>
		</div>
		
		<div class="quick-actions">
			<Card class="action-card">
				<CardHeader class="pb-3">
					<CardTitle class="text-lg">Quick Start</CardTitle>
					<CardDescription>Get started with your trip planning</CardDescription>
				</CardHeader>
				<CardContent>
					<Button class="w-full" onclick={() => window.location.href = '/locations'}>Plan New Trip</Button>
				</CardContent>
			</Card>
			
			<Card class="action-card">
				<CardHeader class="pb-3">
					<CardTitle class="text-lg">Travel Groups</CardTitle>
					<CardDescription>Create and manage travel groups</CardDescription>
				</CardHeader>
				<CardContent>
					<Button class="w-full" variant="outline" onclick={() => showGroupModal = true}>Create Group</Button>
				</CardContent>
			</Card>
		</div>
	</div>

	<Separator class="my-6" />

	<!-- Bottom Section -->
	<div class="bottom-section">
		<div class="section-header">
			<h2 class="section-title">Your Travel Dashboard</h2>
			<p class="section-subtitle">Manage your trips and discover new destinations</p>
		</div>
		
		<div class="dashboard-grid">
			<Card class="dashboard-card">
				<CardHeader>
					<CardTitle class="flex items-center gap-2">
						<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"></path>
						</svg>
						Travel Groups
					</CardTitle>
					<CardDescription>Manage your travel groups and members</CardDescription>
				</CardHeader>
				<CardContent>
					<div class="space-y-3">
						{#each travelGroups as group}
							<div class="group-item">
								<div class="group-header">
									<div>
										<p class="font-medium">{group.name}</p>
										<p class="text-sm text-muted-foreground">{group.destination}</p>
									</div>
									<Badge variant={group.status === 'Confirmed' ? 'default' : 'secondary'}>{group.status}</Badge>
								</div>
								<div class="group-members">
									<div class="members-count">
										<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
											<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197m13.5-9a2.5 2.5 0 11-5 0 2.5 2.5 0 015 0z"></path>
										</svg>
										<span>{group.members.length} members</span>
									</div>
									<Button variant="outline" size="sm" onclick={() => openAddMemberModal(group)}>
										Add Member
									</Button>
								</div>
							</div>
						{/each}
						<Button variant="outline" class="w-full" onclick={() => showGroupModal = true}>
							Create New Group
						</Button>
					</div>
				</CardContent>
			</Card>

			<Card class="dashboard-card">
				<CardHeader>
					<CardTitle class="flex items-center gap-2">
						<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path>
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path>
						</svg>
						My Trips
					</CardTitle>
					<CardDescription>View and manage your planned trips</CardDescription>
				</CardHeader>
				<CardContent>
					<div class="space-y-3">
						<div class="flex items-center justify-between p-3 bg-muted rounded-lg">
							<div>
								<p class="font-medium">Summer Europe Tour</p>
								<p class="text-sm text-muted-foreground">July 15 - July 30, 2024</p>
							</div>
							<Badge>Active</Badge>
						</div>
						<Button variant="outline" class="w-full">View All Trips</Button>
					</div>
				</CardContent>
			</Card>

			<Card class="dashboard-card">
				<CardHeader>
					<CardTitle class="flex items-center gap-2">
						<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
							<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
						</svg>
						Discover
					</CardTitle>
					<CardDescription>Find your next destination</CardDescription>
				</CardHeader>
				<CardContent>
					<div class="space-y-3">
						<div class="grid grid-cols-2 gap-2">
							<Button variant="outline" size="sm">Beaches</Button>
							<Button variant="outline" size="sm">Mountains</Button>
							<Button variant="outline" size="sm">Cities</Button>
							<Button variant="outline" size="sm">Culture</Button>
						</div>
						<Button variant="outline" class="w-full">Explore More</Button>
					</div>
				</CardContent>
			</Card>
		</div>
	</div>
</div>

<!-- Create Group Modal -->
{#if showGroupModal}
	<div class="modal-overlay" onclick={() => showGroupModal = false}>
		<div class="modal-content" onclick={(e) => e.stopPropagation()}>
			<Card class="modal-card">
				<CardHeader>
					<CardTitle>Create New Travel Group</CardTitle>
					<CardDescription>Start planning your group adventure</CardDescription>
				</CardHeader>
				<CardContent>
					<div class="space-y-4">
						<div>
							<label class="block text-sm font-medium mb-2">Group Name</label>
							<input 
								bind:value={newGroupName}
								placeholder="Enter group name..."
								class="w-full p-3 border border-input rounded-md bg-background"
							/>
						</div>
						<div class="flex gap-2 justify-end">
							<Button variant="outline" onclick={() => showGroupModal = false}>Cancel</Button>
							<Button onclick={createGroup}>Create Group</Button>
						</div>
					</div>
				</CardContent>
			</Card>
		</div>
	</div>
{/if}

<!-- Add Member Modal -->
{#if showAddMemberModal && selectedGroup}
	<div class="modal-overlay" onclick={() => showAddMemberModal = false}>
		<div class="modal-content" onclick={(e) => e.stopPropagation()}>
			<Card class="modal-card">
				<CardHeader>
					<CardTitle>Add Member to {selectedGroup.name}</CardTitle>
					<CardDescription>Invite someone to join your travel group</CardDescription>
				</CardHeader>
				<CardContent>
					<div class="space-y-4">
						<div>
							<label class="block text-sm font-medium mb-2">Member Name</label>
							<input 
								bind:value={newMemberName}
								placeholder="Enter member name..."
								class="w-full p-3 border border-input rounded-md bg-background"
							/>
						</div>
						<div>
							<label class="block text-sm font-medium mb-2">Email Address</label>
							<input 
								bind:value={newMemberEmail}
								placeholder="Enter email address..."
								class="w-full p-3 border border-input rounded-md bg-background"
								type="email"
							/>
						</div>
						<div class="flex gap-2 justify-end">
							<Button variant="outline" onclick={() => showAddMemberModal = false}>Cancel</Button>
							<Button onclick={() => addMemberToGroup(selectedGroup.id)}>Add Member</Button>
						</div>
					</div>
				</CardContent>
			</Card>
		</div>
	</div>
{/if}

<style>
	.dashboard {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
		max-width: 1200px;
		margin: 0 auto;
		background: linear-gradient(135deg, 
			hsl(var(--background) / 0.8) 0%, 
			hsl(var(--muted) / 0.3) 50%, 
			hsl(var(--background) / 0.8) 100%);
		backdrop-filter: blur(20px);
		-webkit-backdrop-filter: blur(20px);
		border-radius: 24px;
		padding: 2rem;
		box-shadow: 
			0 8px 32px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.2);
		border: 1px solid hsl(var(--border) / 0.3);
	}

	.top-section {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.welcome-header {
		text-align: center;
		padding: 2rem 0;
	}

	.welcome-title {
		font-size: 2.5rem;
		font-weight: 700;
		font-family: 'Mulish', sans-serif;
		margin-bottom: 0.5rem;
		background: linear-gradient(135deg, hsl(var(--primary)), hsl(var(--primary)) 40%, hsl(var(--secondary)));
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.welcome-subtitle {
		font-size: 1.125rem;
		font-weight: 400;
		font-family: 'Mulish', sans-serif;
		color: hsl(var(--muted-foreground));
		margin: 0;
	}

	.quick-actions {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
		gap: 1.5rem;
	}

	.action-card {
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
		background: linear-gradient(135deg, 
			hsl(var(--card) / 0.8) 0%, 
			hsl(var(--muted) / 0.3) 100%);
		backdrop-filter: blur(10px);
		-webkit-backdrop-filter: blur(10px);
		border: 1px solid hsl(var(--border) / 0.3);
		box-shadow: 
			0 4px 6px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.1);
	}

	.action-card:hover {
		transform: translateY(-4px) scale(1.02);
		background: linear-gradient(135deg, 
			hsl(var(--card) / 0.9) 0%, 
			hsl(var(--accent) / 0.2) 100%);
		box-shadow: 
			0 20px 40px rgba(0, 0, 0, 0.15),
			0 8px 16px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.2);
	}

	.bottom-section {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.section-header {
		text-align: center;
		margin-bottom: 1rem;
	}

	.section-title {
		font-size: 1.875rem;
		font-weight: 600;
		font-family: 'Mulish', sans-serif;
		margin-bottom: 0.5rem;
		color: hsl(var(--foreground));
	}

	.section-subtitle {
		font-size: 1rem;
		font-weight: 400;
		font-family: 'Mulish', sans-serif;
		color: hsl(var(--muted-foreground));
		margin: 0;
	}

	.dashboard-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
		gap: 1.5rem;
	}

	.dashboard-card {
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
		background: linear-gradient(135deg, 
			hsl(var(--card) / 0.9) 0%, 
			hsl(var(--muted) / 0.2) 100%);
		backdrop-filter: blur(15px);
		-webkit-backdrop-filter: blur(15px);
		border: 1px solid hsl(var(--border) / 0.3);
		box-shadow: 
			0 6px 12px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.1);
	}

	.dashboard-card:hover {
		transform: translateY(-6px) scale(1.02);
		background: linear-gradient(135deg, 
			hsl(var(--card) / 0.95) 0%, 
			hsl(var(--primary) / 0.1) 100%);
		box-shadow: 
			0 25px 50px rgba(0, 0, 0, 0.15),
			0 12px 24px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.2);
	}

	.space-y-2 > * + * {
		margin-top: 0.5rem;
	}

	.space-y-3 > * + * {
		margin-top: 0.75rem;
	}

	.grid {
		display: grid;
	}

	.grid-cols-2 {
		grid-template-columns: repeat(2, minmax(0, 1fr));
	}

	.gap-2 {
		gap: 0.5rem;
	}

	.flex {
		display: flex;
	}

	.items-center {
		align-items: center;
	}

	.justify-between {
		justify-content: space-between;
	}

	.gap-2 {
		gap: 0.5rem;
	}

	.w-full {
		width: 100%;
	}

	.p-3 {
		padding: 0.75rem;
	}

	.bg-muted {
		background-color: hsl(var(--muted));
	}

	.rounded-lg {
		border-radius: 0.5rem;
	}

	.font-medium {
		font-weight: 500;
	}

	.text-sm {
		font-size: 0.875rem;
		line-height: 1.25rem;
	}

	.text-muted-foreground {
		color: hsl(var(--muted-foreground));
	}

	.group-item {
		padding: 1rem;
		background: hsl(var(--muted) / 0.3);
		border-radius: 12px;
		border: 1px solid hsl(var(--border) / 0.3);
		transition: all 0.2s ease;
	}

	.group-item:hover {
		background: hsl(var(--muted) / 0.5);
		transform: translateY(-1px);
	}

	.group-header {
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
		margin-bottom: 0.75rem;
	}

	.group-members {
		display: flex;
		justify-content: space-between;
		align-items: center;
	}

	.members-count {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		font-size: 0.875rem;
		color: hsl(var(--muted-foreground));
	}

	.modal-overlay {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.5);
		backdrop-filter: blur(4px);
		-webkit-backdrop-filter: blur(4px);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 50;
		padding: 1rem;
	}

	.modal-content {
		width: 100%;
		max-width: 500px;
		animation: modal-in 0.2s ease-out;
	}

	.modal-card {
		background: linear-gradient(135deg, 
			hsl(var(--card) / 0.95) 0%, 
			hsl(var(--muted) / 0.3) 100%);
		backdrop-filter: blur(20px);
		-webkit-backdrop-filter: blur(20px);
		border: 1px solid hsl(var(--border) / 0.3);
		box-shadow: 
			0 20px 40px rgba(0, 0, 0, 0.15),
			0 8px 16px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.2);
	}

	@keyframes modal-in {
		from {
			opacity: 0;
			transform: scale(0.95) translateY(-10px);
		}
		to {
			opacity: 1;
			transform: scale(1) translateY(0);
		}
	}

	.space-y-4 > * + * {
		margin-top: 1rem;
	}

	.block {
		display: block;
	}

	.text-sm {
		font-size: 0.875rem;
		line-height: 1.25rem;
	}

	.font-medium {
		font-weight: 500;
	}

	.mb-2 {
		margin-bottom: 0.5rem;
	}

	.flex {
		display: flex;
	}

	.gap-2 {
		gap: 0.5rem;
	}

	.justify-end {
		justify-content: flex-end;
	}

	.w-full {
		width: 100%;
	}

	.p-3 {
		padding: 0.75rem;
	}

	.border {
		border-width: 1px;
	}

	.border-input {
		border-color: hsl(var(--input));
	}

	.rounded-md {
		border-radius: 0.375rem;
	}

	.bg-background {
		background-color: hsl(var(--background));
	}

	@media (max-width: 768px) {
		.welcome-title {
			font-size: 2rem;
		}
		
		.dashboard-grid {
			grid-template-columns: 1fr;
		}
		
		.quick-actions {
			grid-template-columns: 1fr;
		}
		
		.modal-content {
			margin: 1rem;
		}
	}
</style>
