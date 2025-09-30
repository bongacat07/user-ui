<script lang="ts">
	import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '$lib/components/ui/card';
	import { Button } from '$lib/components/ui/button';
	import { Badge } from '$lib/components/ui/badge';

	// Mock location data
	const locations = [
  {
    id: 1,
    name: "Malpe Beach",
    location: "Udupi, Karnataka, India",
    description: "Golden sandy beach, calm waters, boat rides to St. Mary’s Island, sea walks and fishing harbour nearby",
    rating: 4.5,
    price: "$",
    tags: ["Beach", "Nature", "Adventure"]
  },
  {
    id: 2,
    name: "Kapu Beach & Lighthouse",
    location: "Kapu, near Udupi, Karnataka",
    description: "Quiet beach with a British‑era lighthouse; climb the lighthouse for panoramic views of the sea",
    rating: 4.3,
    price: "$",
    tags: ["Beach", "Nature", "Adventure"]
  },
  {
    id: 3,
    name: "Udupi Sri Krishna Temple",
    location: "Udupi, Karnataka, India",
    description: "Historic Krishna Matha founded by Madhvacharya, famous for its rituals, Navagraha Kindi and temple festivals",
    rating: 4.8,
    price: "$",
    tags: ["Culture", "History"]
  },
  {
    id: 4,
    name: "Ambalpady Temple (Janardana / Mahakali Temple)",
    location: "Ambalpady, Udupi",
    description: "Ancient temple complex dedicated to Janardana and Mahakali, located a short distance from Udupi city",
    rating: 4.2,
    price: "$",
    tags: ["Culture", "History"]
  },
  {
    id: 5,
    name: "Kodachadri Hills (Trek)",
    location: "Udupi district, Karnataka",
    description: "Scenic trek through Western Ghats to a high peak; forest, waterfalls and panoramic views",
    rating: 4.7,
    price: "$$",
    tags: ["Adventure", "Nature"]
  },
  {
    id: 6,
    name: "Kudlu Waterfalls",
    location: "Near Udupi, Karnataka",
    description: "A hidden waterfall in dense forest, good for a day‑trek and nature walk",
    rating: 4.4,
    price: "$",
    tags: ["Adventure", "Nature"]
  },
  {
    id: 7,
    name: "Pai Tiffins (Manipal)",
    location: "Manipal Commercial Complex, Manipal",
    description: "Popular breakfast / snack joint known for dosas, idlis and south Indian tiffin menu",
    rating: 4.2,
    price: "$",
    tags: ["Food"]
  },
  {
    id: 8,
    name: "Woodlands Restaurant (Udupi)",
    location: "Thenkpete, Udupi",
    description: "Well‑known vegetarian restaurant serving classic Udupi and South Indian meals",
    rating: 4.9,
    price: "$$",
    tags: ["Food"]
  },
  {
    id: 9,
    name: "Machali (Udupi)",
    location: "Udupi, Karnataka",
    description: "Seafood specialty restaurant, known for fresh fish dishes and coastal cuisine",
    rating: 4.8,
    price: "$$",
    tags: ["Food"]
  },
  {
    id: 10,
    name: "St. Mary’s Island",
    location: "Off Malpe Beach, Udupi",
    description: "Island known for unique basalt rock formations, clear waters, accessible by boat ride",
    rating: 4.6,
    price: "$$",
    tags: ["Nature", "Adventure", "Beach"]
  },
  {
    id: 11,
    name: "Pajaka Kshetra & Kunjarugiri Hill",
    location: "Near Udupi, Karnataka",
    description: "Birthplace of Madhvacharya (Pajaka), small hill temple at Kunjarugiri with scenic views",
    rating: 4.3,
    price: "$",
    tags: ["Culture", "History", "Nature"]
  },
  {
    id: 12,
    name: "Udyavara / Mattu Beach & Ocean Drive",
    location: "Near Udupi, coastal route",
    description: "Coastal drive, river and sea channels, Mattu Beach is quiet and less crowded",
    rating: 4.1,
    price: "$",
    tags: ["Beach", "Nature", "Adventure"]
  },
  {
    id: 13,
    name: "Indrani Panchadurga Parameshwari Temple",
    location: "Gundibail‑Manipal Road (east of Udupi)",
    description: "Hilltop 11th‑century Durga temple (one of the four ‘Durga temples’ around Udupi)",
    rating: 4.0,
    price: "$",
    tags: ["Culture", "History"]
  },
  {
    id: 14,
    name: "Vadabhandeshwara Balarama Temple, Malpe",
    location: "Malpe, Udupi",
    description: "Temple dedicated to Lord Balarama, very close to Malpe Beach – blends beach visit & darshan",
    rating: 4.2,
    price: "$",
    tags: ["Culture", "Beach"]
  },
  {
    id: 15,
    name: "Shopping at Manipal Commercial Complex",
    location: "Manipal, Karnataka",
    description: "Main shopping hub in Manipal – bookstores, boutiques, cafes, student crowd hangout",
    rating: 4.0,
    price: "$",
    tags: ["Shopping", "Culture"]
  }
];


	let searchQuery = '';
	let selectedCategory = 'All';
	
	const categories = ['All', 'Culture', 'Beach', 'Nature', 'Adventure', 'Food', 'Shopping', 'History'];
	
	$: filteredLocations = (() => {
		let filtered = locations;
		
		// Apply search filter
		if (searchQuery && searchQuery.trim() !== '') {
			filtered = filtered.filter(location => 
				location.name.toLowerCase().includes(searchQuery.toLowerCase()) ||
				location.country.toLowerCase().includes(searchQuery.toLowerCase()) ||
				location.description.toLowerCase().includes(searchQuery.toLowerCase())
			);
		}
		
		// Apply category filter
		if (selectedCategory && selectedCategory !== 'All') {
			filtered = filtered.filter(location => 
				location.tags.includes(selectedCategory)
			);
		}
		
		return filtered;
	})();

	function selectLocation(location) {
		console.log('Selected location:', location);
		alert(`Selected: ${location.name}`);
	}
</script>

<svelte:head>
	<title>Choose Your Destination</title>
	<meta name="description" content="Select your dream destination for your next trip" />
</svelte:head>


<div class="locations-page">
	<div class="page-header">
		<h1 class="page-title">Choose Your Destination</h1>
		<p class="page-subtitle">Select from our curated list of amazing destinations</p>
	</div>

	<div class="search-filters">
		<div class="search-bar">
			<input 
				bind:value={searchQuery}
				placeholder="Search destinations..."
				class="search-input"
			/>
		</div>
		
		<div class="category-filters">
			{#each categories as category}
				<Button 
					variant={selectedCategory === category ? "default" : "outline"}
					size="sm"
					onclick={() => selectedCategory = category}
					class="category-btn"
				>
					{category}
				</Button>
			{/each}
		</div>
		
		<!-- Debug info -->
		<div class="debug-info">
			<p>Search: "{searchQuery}" | Category: "{selectedCategory}" | Results: {filteredLocations.length}</p>
		</div>
	</div>

	<div class="locations-grid">
		{#each filteredLocations as location}
			<Card class="location-card" onclick={() => selectLocation(location)}>
				<CardHeader>
					<CardTitle class="location-name">{location.name}</CardTitle>
					<CardDescription class="location-country">{location.country}</CardDescription>
				</CardHeader>
				
				<CardContent>
					<p class="location-description">{location.description}</p>
					
					<div class="location-tags">
						{#each location.tags as tag}
							<Badge variant="outline" class="tag">{tag}</Badge>
						{/each}
					</div>
					
					<div class="location-info">
						<div class="rating">
							⭐ {location.rating}
						</div>
						<div class="price">
							{location.price}
						</div>
					</div>
					
					<Button class="w-full mt-4 select-btn">
						Select Destination
					</Button>
				</CardContent>
			</Card>
		{/each}
	</div>

	{#if filteredLocations.length === 0}
		<div class="no-results">
			<h3>No destinations found</h3>
			<p>Try adjusting your search or filter criteria</p>
		</div>
	{/if}
</div>

<style>
	.locations-page {
		display: flex;
		flex-direction: column;
		gap: 2rem;
		max-width: 1400px;
		margin: 0 auto;
		padding: 2rem;
	}

	.page-header {
		text-align: center;
		padding: 2rem 0;
	}

	.page-title {
		font-size: 2.5rem;
		font-weight: 700;
		font-family: 'Mulish', sans-serif;
		margin-bottom: 0.5rem;
		background: linear-gradient(135deg, hsl(var(--primary)), hsl(var(--secondary)));
		-webkit-background-clip: text;
		-webkit-text-fill-color: transparent;
		background-clip: text;
	}

	.page-subtitle {
		font-size: 1.125rem;
		font-weight: 400;
		font-family: 'Mulish', sans-serif;
		color: hsl(var(--muted-foreground));
		margin: 0;
	}

	.search-filters {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
		background: linear-gradient(135deg, 
			hsl(var(--card) / 0.8) 0%, 
			hsl(var(--muted) / 0.3) 100%);
		backdrop-filter: blur(10px);
		-webkit-backdrop-filter: blur(10px);
		border-radius: 16px;
		padding: 1.5rem;
		border: 1px solid hsl(var(--border) / 0.3);
		box-shadow: 
			0 4px 6px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.1);
	}

	.search-bar {
		display: flex;
		justify-content: center;
	}

	.search-input {
		max-width: 400px;
		width: 100%;
		padding: 0.75rem 1rem;
		border-radius: 8px;
		border: 1px solid hsl(var(--border));
		background: hsl(var(--background));
		color: hsl(var(--foreground));
		font-size: 0.875rem;
		transition: all 0.2s ease;
	}

	.search-input:focus {
		outline: none;
		border-color: hsl(var(--primary));
		box-shadow: 0 0 0 2px hsl(var(--primary) / 0.2);
	}

	.category-filters {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
		justify-content: center;
	}

	.category-btn {
		transition: all 0.2s ease;
	}

	.category-btn:hover {
		transform: translateY(-1px);
	}

	.debug-info {
		text-align: center;
		padding: 0.5rem;
		background: hsl(var(--muted) / 0.5);
		border-radius: 8px;
		font-size: 0.875rem;
		color: hsl(var(--muted-foreground));
	}

	.locations-grid {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
		gap: 1.5rem;
	}

	.location-card {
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
		cursor: pointer;
		overflow: hidden;
	}

	.location-card:hover {
		transform: translateY(-8px) scale(1.02);
		background: linear-gradient(135deg, 
			hsl(var(--card) / 0.95) 0%, 
			hsl(var(--primary) / 0.1) 100%);
		box-shadow: 
			0 25px 50px rgba(0, 0, 0, 0.15),
			0 12px 24px rgba(0, 0, 0, 0.1),
			inset 0 1px 0 rgba(255, 255, 255, 0.2);
	}

	.location-name {
		font-size: 1.25rem;
		font-weight: 600;
		font-family: 'Mulish', sans-serif;
		margin-bottom: 0.25rem;
	}

	.location-country {
		font-size: 0.875rem;
		font-weight: 400;
		font-family: 'Mulish', sans-serif;
		color: hsl(var(--muted-foreground));
	}

	.location-description {
		font-size: 0.875rem;
		line-height: 1.5;
		color: hsl(var(--muted-foreground));
		margin-bottom: 1rem;
	}

	.location-tags {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
		margin-bottom: 1rem;
	}

	.tag {
		font-size: 0.75rem;
		padding: 0.25rem 0.5rem;
	}

	.location-info {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 1rem;
		padding: 0.5rem;
		background: hsl(var(--muted) / 0.3);
		border-radius: 8px;
	}

	.rating {
		font-size: 0.875rem;
		font-weight: 500;
		color: hsl(var(--foreground));
	}

	.price {
		font-size: 0.875rem;
		font-weight: 600;
		color: hsl(var(--primary));
	}

	.select-btn {
		background: linear-gradient(135deg, 
			hsl(var(--primary)) 0%, 
			hsl(var(--secondary)) 100%);
		border: none;
		transition: all 0.2s ease;
	}

	.select-btn:hover {
		transform: translateY(-1px);
		box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
	}

	.no-results {
		text-align: center;
		padding: 3rem;
		background: linear-gradient(135deg, 
			hsl(var(--muted) / 0.3) 0%, 
			hsl(var(--accent) / 0.1) 100%);
		backdrop-filter: blur(10px);
		-webkit-backdrop-filter: blur(10px);
		border-radius: 16px;
		border: 1px solid hsl(var(--border) / 0.3);
	}

	.no-results h3 {
		font-size: 1.5rem;
		font-weight: 600;
		font-family: 'Mulish', sans-serif;
		margin-bottom: 0.5rem;
		color: hsl(var(--foreground));
	}

	.no-results p {
		color: hsl(var(--muted-foreground));
		font-family: 'Mulish', sans-serif;
	}

	@media (max-width: 768px) {
		.locations-page {
			padding: 1rem;
		}
		
		.page-title {
			font-size: 2rem;
		}
		
		.locations-grid {
			grid-template-columns: 1fr;
		}
		
		.category-filters {
			justify-content: flex-start;
		}
	}
</style>