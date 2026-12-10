<script lang="ts">
	import { onMount } from 'svelte';
	import * as d3 from 'd3';
	import { feature } from 'topojson-client';
	import type { Topology, GeometryCollection } from 'topojson-specification';
	import type { FeatureCollection, Geometry } from 'geojson';
	import { CLIENTS, PROJECTS, HOME_BASE, type ClientId, type ClientInfo } from '#lib';
	import { Globe, List, RotateCcw, MapPin, X } from '@lucide/svelte';

	type ExperienceViewMode = 'globe' | 'list';

	const VIEW_STORAGE_KEY = 'experience-view-preference';

	interface Props {
		selectedClient: ClientId | null;
		onSelectClient: (clientId: ClientId | null) => void;
		worldTopology?: Topology | null;
	}

	let { selectedClient, onSelectClient, worldTopology = null }: Props = $props();

	const DEFAULT_PHI = -22; // Tilt northern hemisphere toward viewer
	const DEFAULT_GAMMA = -13; // Signature orbital axial tilt

	let viewMode = $state<ExperienceViewMode>('globe');

	let shellEl: HTMLDivElement | undefined = $state();
	let viewportEl: HTMLDivElement | undefined = $state();
	let canvasEl: HTMLCanvasElement | undefined = $state();

	let viewW = $state(1120);
	let viewH = $state(520);
	const isCompactViewport = $derived(viewW < 640);

	// Dynamically compute radius and center from actual viewport dimensions so the globe is always a true circle
	const globeRadius = $derived(Math.min(viewW * 0.42, viewH * 0.644));
	const globeCenter = $derived<[number, number]>([viewW * 0.5, viewH * 0.5 + globeRadius * 0.283]);

	let rotation = $state<[number, number, number]>([-18, DEFAULT_PHI, DEFAULT_GAMMA]);
	let isDragging = $state(false);
	let hoveredClient = $state<ClientId | null>(null);
	let landFeatures: FeatureCollection<Geometry> | null = null;
	let countryFeatures: FeatureCollection<Geometry> | null = null;

	let targetRotation = $state<[number, number, number] | null>(null);
	let lastInteractionTime = 0;

	// Chronologically sorted (latest first) client experience entries for LinkedIn-style list view
	const chronologicalClients = $derived(
		[...CLIENTS].sort((a, b) => {
			const endA = a.endDate ?? '9999-12';
			const endB = b.endDate ?? '9999-12';
			const endDiff = endB.localeCompare(endA);
			if (endDiff !== 0) return endDiff;
			return b.startDate.localeCompare(a.startDate);
		})
	);

	function setViewMode(mode: ExperienceViewMode) {
		viewMode = mode;
		try {
			localStorage.setItem(VIEW_STORAGE_KEY, mode);
		} catch {
			// Ignore storage restrictions
		}
	}

	function toggleViewMode() {
		setViewMode(viewMode === 'globe' ? 'list' : 'globe');
	}

	function getProjectCount(clientId: ClientId): number {
		return PROJECTS.filter((p) => p.clientId === clientId).length;
	}

	// Pre-build static GeoJSON geometries once
	const sphereGeometry: d3.GeoSphere = { type: 'Sphere' };
	const graticuleGeometry = d3.geoGraticule().step([15, 15])();
	const clientArcGeometries: Record<ClientId, GeoJSON.LineString> = {
		'honeyfrost-mt': {
			type: 'LineString',
			coordinates: [HOME_BASE.coordinates, CLIENTS[0].coordinates]
		},
		'honeyfrost-fr': {
			type: 'LineString',
			coordinates: [HOME_BASE.coordinates, CLIENTS[1].coordinates]
		},
		yeggs: {
			type: 'LineString',
			coordinates: [HOME_BASE.coordinates, CLIENTS[2].coordinates]
		},
		leadpro: {
			type: 'LineString',
			coordinates: [HOME_BASE.coordinates, CLIENTS[3].coordinates]
		}
	};

	const projection = d3.geoOrthographic().clipAngle(90);

	function isPointVisible(coords: [number, number], rot: [number, number, number]): boolean {
		const viewCenter: [number, number] = [-rot[0], -rot[1]];
		return d3.geoDistance(coords, viewCenter) < Math.PI / 2 - 0.02;
	}

	const projectedClients = $derived.by(() => {
		const proj = d3
			.geoOrthographic()
			.scale(globeRadius)
			.translate(globeCenter)
			.clipAngle(90)
			.rotate(rotation);

		const isMobile = isCompactViewport;
		const offsetScale = Math.max(0.52, Math.min(1, globeRadius / 335));
		const edgePadX = isMobile ? 74 : 112;
		const edgePadY = isMobile ? 28 : 38;
		const expandedHalfW = isMobile ? Math.min(viewW * 0.5, 144) : Math.min(viewW * 0.5, 189);
		const expandedMinBottomY = isMobile ? 132 : 162;
		const expandedMaxBottomY = Math.max(expandedMinBottomY, viewH - 12);
		const expandedGapAbovePin = isMobile ? 22 : 34;

		return CLIENTS.map((client) => {
			const visible = isPointVisible(client.coordinates, rotation);
			const pos = proj(client.coordinates);
			const x = pos ? pos[0] : 0;
			const y = pos ? pos[1] : 0;
			const isSelected = selectedClient === client.id;

			if (isSelected) {
				return {
					client,
					visible,
					x,
					y,
					badgeX: Math.max(expandedHalfW, Math.min(viewW - expandedHalfW, x)),
					badgeY: Math.max(
						expandedMinBottomY,
						Math.min(expandedMaxBottomY, y - expandedGapAbovePin)
					)
				};
			}

			const [dx, dy] = client.labelOffset;
			const rawBadgeX = x + dx * offsetScale;
			const rawBadgeY = y + dy * offsetScale;

			return {
				client,
				visible,
				x,
				y,
				badgeX: Math.max(edgePadX, Math.min(viewW - edgePadX, rawBadgeX)),
				badgeY: Math.max(edgePadY, Math.min(viewH - edgePadY, rawBadgeY))
			};
		});
	});

	function parseTopology(topo: Topology) {
		const objects = topo.objects as Record<string, GeometryCollection>;
		if (objects.land) {
			landFeatures = feature(topo, objects.land) as FeatureCollection<Geometry>;
		}
		if (objects.countries) {
			countryFeatures = feature(topo, objects.countries) as FeatureCollection<Geometry>;
		}
	}

	$effect(() => {
		if (worldTopology && !landFeatures && !countryFeatures) {
			parseTopology(worldTopology);
		}
	});

	// Rotate globe smoothly toward selected client, tilting the pin slightly below dead-center
	// so the expanded inline callout card opens cleanly above it without obscuring the globe
	$effect(() => {
		if (selectedClient) {
			const client = CLIENTS.find((c) => c.id === selectedClient);
			if (client) {
				const [lon, lat] = client.coordinates;
				const verticalBias = isCompactViewport ? -3 : 3;
				targetRotation = [-lon, Math.max(-50, Math.min(-14, -lat + verticalBias)), DEFAULT_GAMMA];
				lastInteractionTime = performance.now();
			}
		} else {
			targetRotation = null;
		}
	});

	function handleClientClick(client: ClientInfo, e?: MouseEvent) {
		e?.stopPropagation();
		if (selectedClient === client.id) {
			onSelectClient(null);
		} else {
			onSelectClient(client.id);
		}
	}

	function resetGlobeView() {
		onSelectClient(null);
		targetRotation = [-18, DEFAULT_PHI, DEFAULT_GAMMA];
		lastInteractionTime = performance.now() - 2000;
	}

	let dragStartPos: [number, number] = [0, 0];
	let dragStartRot: [number, number, number] = [0, 0, 0];

	function onPointerDown(e: PointerEvent) {
		const target = e.target as HTMLElement | null;
		if (target?.closest('.globe-client-pin, .globe-hud-btn')) return;

		isDragging = true;
		targetRotation = null;
		dragStartPos = [e.clientX, e.clientY];
		dragStartRot = [...rotation] as [number, number, number];
		lastInteractionTime = performance.now();
		(e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
	}

	function onPointerMove(e: PointerEvent) {
		if (!isDragging) return;
		const dx = e.clientX - dragStartPos[0];
		const dy = e.clientY - dragStartPos[1];

		const sensitivity = 0.28;
		const nextLambda = dragStartRot[0] + dx * sensitivity;
		const nextPhi = Math.max(-55, Math.min(25, dragStartRot[1] - dy * sensitivity));
		rotation = [nextLambda, nextPhi, DEFAULT_GAMMA];
		lastInteractionTime = performance.now();
	}

	function onPointerUp(e: PointerEvent) {
		if (!isDragging) return;
		isDragging = false;
		lastInteractionTime = performance.now();
		try {
			(e.currentTarget as HTMLElement).releasePointerCapture(e.pointerId);
		} catch {
			// Ignore if not captured
		}
	}

	onMount(() => {
		try {
			const stored = localStorage.getItem(VIEW_STORAGE_KEY);
			if (stored === 'list' || stored === 'globe') {
				viewMode = stored;
			}
		} catch {
			// Ignore storage restrictions
		}

		if (!worldTopology) {
			fetch('/geo/countries-110m.json')
				.then((r) => r.json())
				.then((topo: Topology) => parseTopology(topo))
				.catch(() => {
					// Fallback if countries fails
				});
		}
	});

	// Run D3 canvas animation loop strictly while globe view is active
	$effect(() => {
		if (viewMode !== 'globe') return;
		const canvas = canvasEl;
		const viewport = viewportEl;
		if (!canvas || !viewport) return;

		const ctx = canvas.getContext('2d');
		if (!ctx) return;

		const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		const dpr = Math.min(window.devicePixelRatio || 1, 2);

		let lastW = 0;
		let lastH = 0;

		function syncCanvasSize() {
			if (!viewport || !canvas) return;
			const rect = viewport.getBoundingClientRect();
			const nextW = Math.max(260, Math.round(rect.width));
			const nextH = Math.max(240, Math.round(rect.height));
			if (nextW !== lastW || nextH !== lastH || canvas.width !== Math.round(nextW * dpr)) {
				lastW = nextW;
				lastH = nextH;
				viewW = nextW;
				viewH = nextH;
				canvas.width = Math.round(nextW * dpr);
				canvas.height = Math.round(nextH * dpr);
			}
		}

		syncCanvasSize();

		let palette = {
			bgBase: '#18181b',
			ocean: 'rgba(28, 28, 32, 0.78)',
			land: 'rgba(48, 48, 54, 0.85)',
			landStroke: 'rgba(170, 170, 175, 0.45)',
			graticule: 'rgba(255, 255, 255, 0.08)',
			rim: 'rgba(255, 255, 255, 0.28)',
			accent: '#9cf6e4',
			fgPrimary: '#f4f4f5',
			fgSecondary: '#d4d4d8',
			fgMuted: '#a1a1aa',
			borderSubtle: 'rgba(255, 255, 255, 0.18)'
		};
		let dotPattern: CanvasPattern | null = null;

		function refreshPalette() {
			const styles = getComputedStyle(document.documentElement);
			const read = (prop: string, fallback: string) =>
				styles.getPropertyValue(prop).trim() || fallback;

			palette = {
				bgBase: read('--bg-base', '#18181b'),
				ocean: read('--globe-ocean', 'rgba(28, 28, 32, 0.78)'),
				land: read('--globe-land', 'rgba(48, 48, 54, 0.85)'),
				landStroke: read('--globe-land-stroke', 'rgba(170, 170, 175, 0.45)'),
				graticule: read('--globe-graticule', 'rgba(255, 255, 255, 0.08)'),
				rim: read('--globe-rim', 'rgba(255, 255, 255, 0.28)'),
				accent: read('--accent', '#9cf6e4'),
				fgPrimary: read('--fg-primary', '#f4f4f5'),
				fgSecondary: read('--fg-secondary', '#d4d4d8'),
				fgMuted: read('--fg-muted', '#a1a1aa'),
				borderSubtle: read('--border-subtle', 'rgba(255, 255, 255, 0.18)')
			};

			const pCanvas = document.createElement('canvas');
			pCanvas.width = 6 * dpr;
			pCanvas.height = 6 * dpr;
			const pCtx = pCanvas.getContext('2d');
			if (pCtx) {
				pCtx.scale(dpr, dpr);
				pCtx.fillStyle = palette.fgPrimary;
				pCtx.globalAlpha = 0.22;
				pCtx.fillRect(1, 1, 1.5, 1.5);
				dotPattern = ctx ? ctx.createPattern(pCanvas, 'repeat') : null;
			}
		}

		refreshPalette();

		const themeObserver = new MutationObserver(() => {
			refreshPalette();
		});
		themeObserver.observe(document.documentElement, {
			attributes: true,
			attributeFilter: ['data-theme']
		});

		const canvasPath = d3.geoPath(projection, ctx);

		function drawFrame(now: number) {
			if (!ctx) return;
			ctx.save();
			ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
			ctx.clearRect(0, 0, viewW, viewH);

			const [cx, cy] = globeCenter;
			const r = globeRadius;
			const ringPad = Math.round(36 * (r / 335));
			const atmoPad = Math.round(20 * (r / 335));

			projection.scale(r).translate([cx, cy]).rotate(rotation);

			// 1. Tilted Orbital Ring Reference Behind Sphere
			ctx.save();
			ctx.translate(cx, cy);
			ctx.rotate((DEFAULT_GAMMA * Math.PI) / 180);
			ctx.beginPath();
			ctx.ellipse(0, 0, r + ringPad, (r + ringPad) * 0.34, 0, 0, Math.PI * 2);
			ctx.strokeStyle = palette.borderSubtle;
			ctx.lineWidth = 1;
			ctx.setLineDash([4, 8]);
			ctx.stroke();
			ctx.restore();

			// 2. Atmospheric Rim Halo
			const atmoGrad = ctx.createRadialGradient(cx, cy, r * 0.82, cx, cy, r + atmoPad);
			atmoGrad.addColorStop(0, 'transparent');
			atmoGrad.addColorStop(0.75, palette.borderSubtle);
			atmoGrad.addColorStop(1, 'transparent');
			ctx.beginPath();
			ctx.arc(cx, cy, r + atmoPad, 0, Math.PI * 2);
			ctx.fillStyle = atmoGrad;
			ctx.fill();

			// 3. Sphere Base
			const sphereGrad = ctx.createRadialGradient(
				cx - r * 0.18,
				cy - r * 0.35,
				r * 0.08,
				cx,
				cy,
				r
			);
			sphereGrad.addColorStop(0, palette.ocean);
			sphereGrad.addColorStop(0.74, palette.ocean);
			sphereGrad.addColorStop(1, palette.bgBase);

			ctx.beginPath();
			canvasPath(sphereGeometry);
			ctx.fillStyle = sphereGrad;
			ctx.fill();
			ctx.strokeStyle = palette.rim;
			ctx.lineWidth = 1.25;
			ctx.stroke();

			// 4. Wireframe Graticule Meridians & Parallels
			ctx.beginPath();
			canvasPath(graticuleGeometry);
			ctx.strokeStyle = palette.graticule;
			ctx.lineWidth = 0.75;
			ctx.stroke();

			// 5. World Continents & Country Wireframes
			const geoFeatures = countryFeatures ?? landFeatures;
			if (geoFeatures) {
				ctx.beginPath();
				canvasPath(geoFeatures);
				ctx.fillStyle = palette.land;
				ctx.fill();

				if (dotPattern) {
					ctx.fillStyle = dotPattern;
					ctx.fill();
				}

				ctx.strokeStyle = palette.landStroke;
				ctx.lineWidth = 0.7;
				ctx.lineJoin = 'round';
				ctx.stroke();
			}

			// 6. Geodesic Remote Connection Arcs from Dhaka to Clients
			for (const client of CLIENTS) {
				const isHighlighted = selectedClient === client.id || hoveredClient === client.id;
				const arcGeo = clientArcGeometries[client.id];
				ctx.save();
				ctx.beginPath();
				canvasPath(arcGeo);
				ctx.strokeStyle = isHighlighted ? palette.accent : palette.fgMuted;
				ctx.globalAlpha = isHighlighted ? 0.92 : 0.34;
				ctx.lineWidth = isHighlighted ? 1.85 : 1;
				if (isHighlighted) {
					ctx.setLineDash([5, 4]);
					ctx.lineDashOffset = -((now * 0.014) % 18);
				} else {
					ctx.setLineDash([2, 5]);
				}
				ctx.stroke();
				ctx.restore();
			}

			// 7. Home Base Marker (Dhaka, Bangladesh) — precision square reticle
			if (isPointVisible(HOME_BASE.coordinates, rotation)) {
				const homePos = projection(HOME_BASE.coordinates);
				if (homePos) {
					const [hx, hy] = homePos;
					ctx.save();
					ctx.translate(hx, hy);
					ctx.strokeStyle = palette.fgMuted;
					ctx.globalAlpha = 0.55;
					ctx.lineWidth = 1;
					ctx.strokeRect(-7, -7, 14, 14);

					ctx.globalAlpha = 1;
					ctx.fillStyle = palette.fgPrimary;
					ctx.fillRect(-2.5, -2.5, 5, 5);

					ctx.font = '500 12px "JetBrains Mono", monospace';
					ctx.fillStyle = palette.fgSecondary;
					ctx.fillText('Dhaka, BD', 13, 4);
					ctx.restore();
				}
			}

			// 8. Client Surface Pins & Leader Lines — precision square reticles
			const pulseScale = prefersReducedMotion ? 1 : 1 + 0.12 * Math.sin(now * 0.0024);
			for (const item of projectedClients) {
				if (!item.visible) continue;
				const active = selectedClient === item.client.id || hoveredClient === item.client.id;

				ctx.save();
				ctx.beginPath();
				ctx.moveTo(item.x, item.y);
				ctx.lineTo(item.badgeX, item.badgeY);
				ctx.strokeStyle = active ? palette.accent : palette.fgMuted;
				ctx.lineWidth = active ? 1.5 : 1.05;
				ctx.globalAlpha = active ? 0.95 : 0.62;
				ctx.stroke();

				const halfBox = (active ? 9.5 : 6.5) * pulseScale;
				ctx.strokeStyle = active ? palette.accent : palette.fgPrimary;
				ctx.globalAlpha = active ? 0.9 : 0.5;
				ctx.lineWidth = 1.25;
				ctx.strokeRect(item.x - halfBox, item.y - halfBox, halfBox * 2, halfBox * 2);

				const dotHalf = active ? 3.5 : 2.5;
				ctx.fillStyle = active ? palette.accent : palette.fgPrimary;
				ctx.globalAlpha = 1;
				ctx.fillRect(item.x - dotHalf, item.y - dotHalf, dotHalf * 2, dotHalf * 2);
				ctx.restore();
			}

			ctx.restore();
		}

		const resizeObserver = new ResizeObserver(() => {
			syncCanvasSize();
			drawFrame(performance.now());
		});
		resizeObserver.observe(viewport);

		let rafId = 0;
		let prevTime = performance.now();
		let isVisibleInViewport = true;

		function animate(now: number) {
			if (!isVisibleInViewport) {
				rafId = 0;
				return;
			}

			const dt = Math.min(64, now - prevTime);
			prevTime = now;

			if (!isDragging) {
				if (targetRotation) {
					const dLambda = ((((targetRotation[0] - rotation[0]) % 360) + 540) % 360) - 180;
					const dPhi = targetRotation[1] - rotation[1];
					const dGamma = targetRotation[2] - rotation[2];

					if (Math.abs(dLambda) < 0.15 && Math.abs(dPhi) < 0.15) {
						rotation = [targetRotation[0], targetRotation[1], targetRotation[2]];
						if (!selectedClient) {
							targetRotation = null;
						}
					} else {
						const factor = 1 - Math.pow(0.0015, dt / 1000);
						rotation = [
							rotation[0] + dLambda * factor,
							rotation[1] + dPhi * factor,
							rotation[2] + dGamma * factor
						];
					}
				} else if (!prefersReducedMotion && !selectedClient && now - lastInteractionTime > 1400) {
					const speed = 0.011;
					const nextLambda = (rotation[0] + dt * speed) % 360;
					const nextPhi = rotation[1] + (DEFAULT_PHI - rotation[1]) * 0.03;
					rotation = [nextLambda, nextPhi, DEFAULT_GAMMA];
				}
			}

			drawFrame(now);
			rafId = requestAnimationFrame(animate);
		}

		const visibilityObserver = new IntersectionObserver(
			(entries) => {
				for (const entry of entries) {
					isVisibleInViewport = entry.isIntersecting;
					if (isVisibleInViewport && !rafId) {
						prevTime = performance.now();
						rafId = requestAnimationFrame(animate);
					}
				}
			},
			{ threshold: 0.01 }
		);

		if (shellEl) {
			visibilityObserver.observe(shellEl);
		}

		rafId = requestAnimationFrame(animate);

		return () => {
			if (rafId) cancelAnimationFrame(rafId);
			resizeObserver.disconnect();
			themeObserver.disconnect();
			visibilityObserver.disconnect();
		};
	});
</script>

<div class="globe-experience-shell glass-surface tactical-frame" bind:this={shellEl}>
	<!-- Top View Toggle & Orientation Bar -->
	<div class="globe-telemetry-bar">
		<div class="telemetry-left">
			<div class="view-mode-switch" role="group" aria-label="Experience display mode">
				<button
					type="button"
					class="view-switch-btn {viewMode === 'globe' ? 'is-active' : ''}"
					onclick={() => setViewMode('globe')}
					aria-pressed={viewMode === 'globe'}
					aria-label="Interactive globe view"
					title="Globe view"
				>
					<Globe size={15} />
				</button>
				<button
					type="button"
					class="view-switch-btn {viewMode === 'list' ? 'is-active' : ''}"
					onclick={() => setViewMode('list')}
					aria-pressed={viewMode === 'list'}
					aria-label="Chronological list view"
					title="List view"
				>
					<List size={15} />
				</button>
			</div>

			<button type="button" class="view-toggle-hint" onclick={toggleViewMode}>
				{viewMode === 'globe' ? 'Switch to list view' : 'Switch to globe view'}
			</button>
		</div>

		<div class="telemetry-right">
			{#if viewMode === 'globe'}
				<span class="coord-readout">
					{rotation[0].toFixed(1)}° / {rotation[1].toFixed(1)}°
				</span>
				{#if selectedClient || targetRotation}
					<button
						type="button"
						class="globe-hud-btn"
						onclick={resetGlobeView}
						title="Reset globe orbit and clear filter"
					>
						<RotateCcw size={13} />
						<span>Reset orbit</span>
					</button>
				{/if}
			{:else}
				<span class="list-filter-hint">Select a client to filter projects</span>
				{#if selectedClient}
					<button
						type="button"
						class="globe-hud-btn"
						onclick={() => onSelectClient(null)}
						title="Clear client filter"
					>
						<X size={13} />
						<span>Clear filter</span>
					</button>
				{/if}
			{/if}
		</div>
	</div>

	{#if viewMode === 'globe'}
		<!-- Full-Width 3/4 Tilted D3 Wireframe Globe Viewport -->
		<div
			class="globe-viewport {isDragging ? 'is-dragging' : ''}"
			bind:this={viewportEl}
			onpointerdown={onPointerDown}
			onpointermove={onPointerMove}
			onpointerup={onPointerUp}
			onpointercancel={onPointerUp}
			role="region"
			aria-label="Interactive 3D globe showing remote client locations"
		>
			<canvas class="globe-canvas" bind:this={canvasEl}></canvas>

			<!-- HTML Overlay for Sharp Square Interactive Client Node Callouts -->
			<div class="globe-markers-overlay">
				{#each projectedClients as item (item.client.id)}
					{@const isSelected = selectedClient === item.client.id}
					{@const isHovered = hoveredClient === item.client.id}
					{#if item.visible}
						{#if isSelected}
							<aside
								class="globe-client-pin is-selected {item.client.isCurrent ? 'is-current' : ''}"
								style="left: {(item.badgeX / viewW) * 100}%; top: {(item.badgeY / viewH) * 100}%;"
								aria-label="Selected client details: {item.client.detailName}"
							>
								<div class="detail-card-main">
									<div class="detail-logo" aria-hidden="true">
										{#if item.client.logoType === 'svg-mask'}
											<span
												class="masked-svg-logo"
												style="-webkit-mask-image: url('{item.client.logo}'); mask-image: url('{item
													.client.logo}');"
											></span>
										{:else}
											<img src={item.client.logo} alt="" class="client-pin-img" />
										{/if}
									</div>

									<div class="detail-info">
										<div class="detail-top-line">
											<span class="detail-company">{item.client.detailName}</span>
											<button
												type="button"
												class="detail-close-btn"
												onclick={(e) => {
													e.stopPropagation();
													onSelectClient(null);
												}}
												aria-label="Close client details and clear filter"
												title="Close details"
											>
												<X size={14} />
											</button>
										</div>

										<div class="detail-roles">
											{item.client.roles.join(' · ')}
										</div>

										<div class="detail-meta-row">
											<span class="detail-loc">
												<MapPin size={13} />
												{item.client.location}
											</span>
											<span class="detail-period">{item.client.period}</span>
										</div>
									</div>
								</div>
							</aside>
						{:else}
							<button
								type="button"
								class="globe-client-pin {selectedClient ? 'is-dimmed' : ''} {isHovered
									? 'is-hovered'
									: ''} {item.client.isCurrent ? 'is-current' : ''}"
								style="left: {(item.badgeX / viewW) * 100}%; top: {(item.badgeY / viewH) * 100}%;"
								onclick={(e) => handleClientClick(item.client, e)}
								onmouseenter={() => (hoveredClient = item.client.id)}
								onmouseleave={() => (hoveredClient = null)}
								aria-pressed={false}
								title="Filter projects by {item.client.name} ({item.client.location})"
							>
								<span class="pin-logo" aria-hidden="true">
									{#if item.client.logoType === 'svg-mask'}
										<span
											class="masked-svg-logo"
											style="-webkit-mask-image: url('{item.client.logo}'); mask-image: url('{item
												.client.logo}');"
										></span>
									{:else}
										<img src={item.client.logo} alt="" class="client-pin-img" />
									{/if}
								</span>
								<span class="pin-meta">
									<span class="pin-name">{item.client.name}</span>
									<span class="pin-city">{item.client.location}</span>
								</span>
							</button>
						{/if}
					{/if}
				{/each}
			</div>

			<div class="globe-bottom-fade" aria-hidden="true"></div>
			<div class="globe-drag-hint">
				<span>Drag to orbit · Select a client to filter</span>
			</div>
		</div>
	{:else}
		<!-- Chronological LinkedIn-Style Client Experience List -->
		<div class="experience-list-view" role="region" aria-label="Chronological client experience">
			<ol class="experience-timeline">
				{#each chronologicalClients as client (client.id)}
					{@const isSelected = selectedClient === client.id}
					{@const projectCount = getProjectCount(client.id)}
					<li class="timeline-entry">
						<button
							type="button"
							class="timeline-row {isSelected ? 'is-selected' : ''} {client.isCurrent
								? 'is-current'
								: ''}"
							onclick={(e) => handleClientClick(client, e)}
							aria-pressed={isSelected}
							title="Filter projects by {client.name}"
						>
							<span class="timeline-rail" aria-hidden="true">
								<span class="timeline-node"></span>
							</span>

							<span class="timeline-logo" aria-hidden="true">
								{#if client.logoType === 'svg-mask'}
									<span
										class="masked-svg-logo"
										style="-webkit-mask-image: url('{client.logo}'); mask-image: url('{client.logo}');"
									></span>
								{:else}
									<img src={client.logo} alt="" class="client-pin-img" />
								{/if}
							</span>

							<span class="timeline-primary">
								<span class="timeline-company">{client.detailName}</span>
								<span class="timeline-roles">{client.roles.join(' · ')}</span>
							</span>

							<span class="timeline-meta">
								<span class="timeline-period">{client.period}</span>
								<span class="timeline-submeta">
									<span class="timeline-loc">
										<MapPin size={13} />
										{client.location}
									</span>
									<span class="timeline-dot" aria-hidden="true">·</span>
									<span>{projectCount} {projectCount === 1 ? 'project' : 'projects'}</span>
								</span>
							</span>
						</button>
					</li>
				{/each}
			</ol>
		</div>
	{/if}
</div>

<style>
	.globe-experience-shell {
		border-radius: 0;
		overflow: hidden;
		margin-bottom: 1.5rem;
	}

	.globe-telemetry-bar {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		padding: 0.65rem 1.25rem;
		border-bottom: 1px solid var(--border-hairline);
		background: var(--bg-chip);
		font-size: var(--text-sm);
		color: var(--fg-secondary);
	}

	.telemetry-left,
	.telemetry-right {
		display: flex;
		align-items: center;
		gap: 0.75rem;
	}

	/* Square Connected Globe / List View Toggle Switch */
	.view-mode-switch {
		display: inline-flex;
		align-items: stretch;
		border: 1px solid var(--border-strong);
		background: var(--bg-surface);
		flex-shrink: 0;
	}

	.view-switch-btn {
		position: relative;
		width: 34px;
		height: 30px;
		padding: 0;
		border: none;
		border-radius: 0;
		background: transparent;
		color: var(--fg-muted);
		display: inline-flex;
		align-items: center;
		justify-content: center;
		transition:
			background-color 0.18s ease,
			color 0.18s ease;
	}

	.view-switch-btn + .view-switch-btn {
		border-left: 1px solid var(--border-subtle);
	}

	.view-switch-btn:hover {
		background: var(--bg-chip-hover);
		color: var(--fg-primary);
	}

	.view-switch-btn.is-active {
		background: var(--accent-soft);
		color: var(--accent-text);
	}

	.view-switch-btn.is-active::after {
		content: '';
		position: absolute;
		left: 0;
		right: 0;
		bottom: 0;
		height: 2px;
		background: var(--accent);
	}

	.view-toggle-hint {
		padding: 0.15rem 0;
		border: none;
		background: transparent;
		color: var(--fg-secondary);
		font-family: var(--font-sans);
		font-size: var(--text-sm);
		font-weight: 500;
		transition: color 0.18s ease;
	}

	.view-toggle-hint:hover {
		color: var(--fg-primary);
	}

	.coord-readout {
		font-family: var(--font-mono);
		font-size: var(--text-sm);
		color: var(--fg-muted);
		font-variant-numeric: tabular-nums;
	}

	.list-filter-hint {
		font-size: var(--text-sm);
		color: var(--fg-muted);
	}

	.globe-hud-btn {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		padding: 0.3rem 0.65rem;
		border-radius: 0;
		border: 1px solid var(--border-strong);
		background: var(--bg-surface);
		color: var(--fg-primary);
		font-family: var(--font-sans);
		font-size: var(--text-sm);
		font-weight: 500;
		transition:
			border-color 0.18s ease,
			background-color 0.18s ease;
	}

	.globe-hud-btn:hover {
		border-color: var(--accent);
		background: var(--accent-soft);
	}

	/* --- Globe View --- */
	.globe-viewport {
		position: relative;
		width: 100%;
		aspect-ratio: 1120 / 520;
		min-height: 380px;
		overflow: hidden;
		user-select: none;
		touch-action: pan-y;
	}

	.globe-canvas {
		width: 100%;
		height: 100%;
		display: block;
	}

	.globe-markers-overlay {
		position: absolute;
		inset: 0;
		pointer-events: none;
	}

	.globe-client-pin {
		position: absolute;
		z-index: 2;
		transform: translate(-50%, -50%);
		pointer-events: auto;
		display: inline-flex;
		align-items: center;
		gap: 0.65rem;
		padding: 0.5rem 0.85rem 0.5rem 0.65rem;
		border-radius: 0;
		background: var(--bg-glass-strong);
		backdrop-filter: blur(12px);
		-webkit-backdrop-filter: blur(12px);
		border: 1px solid var(--border-strong);
		color: var(--fg-primary);
		box-shadow: 0 12px 28px -8px oklch(0% 0 0 / 0.52);
		text-align: left;
		transition:
			transform 0.18s var(--ease-out-expo),
			opacity 0.18s ease,
			border-color 0.18s ease,
			background-color 0.18s ease;
	}

	.globe-client-pin.is-current {
		border-left: 2px solid var(--accent);
	}

	.globe-client-pin.is-dimmed {
		opacity: 0.72;
	}

	.globe-client-pin:not(.is-selected):hover,
	.globe-client-pin:not(.is-selected).is-hovered {
		z-index: 4;
		opacity: 1;
		transform: translate(-50%, -50%) translateY(-2px);
		border-color: var(--accent);
	}

	.globe-client-pin.is-selected {
		z-index: 10;
		display: block;
		width: min(350px, calc(100% - 28px));
		padding: 0.85rem 1rem;
		transform: translate(-50%, -100%);
		transform-origin: bottom center;
		border-color: var(--accent);
		border-left: 2px solid var(--accent);
		background: var(--bg-glass-strong);
		backdrop-filter: blur(16px);
		-webkit-backdrop-filter: blur(16px);
		box-shadow:
			0 16px 38px -8px oklch(0% 0 0 / 0.55),
			0 0 0 1px var(--accent-soft);
		animation: pin-card-expand 0.22s var(--ease-out-expo);
	}

	@keyframes pin-card-expand {
		from {
			opacity: 0;
			transform: translate(-50%, -100%) scale(0.92);
		}
		to {
			opacity: 1;
			transform: translate(-50%, -100%) scale(1);
		}
	}

	.pin-logo {
		width: 24px;
		height: 24px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.masked-svg-logo {
		display: inline-block;
		width: 100%;
		height: 100%;
		background-color: var(--fg-primary);
		-webkit-mask-size: contain;
		mask-size: contain;
		-webkit-mask-repeat: no-repeat;
		mask-repeat: no-repeat;
		-webkit-mask-position: center;
		mask-position: center;
		transition: background-color 0.18s ease;
	}

	.globe-client-pin.is-selected .masked-svg-logo,
	.timeline-row.is-selected .masked-svg-logo {
		background-color: var(--accent-text);
	}

	.client-pin-img {
		width: 100%;
		height: 100%;
		object-fit: contain;
	}

	.pin-meta {
		display: flex;
		flex-direction: column;
		gap: 1px;
		line-height: 1.25;
	}

	.pin-name {
		font-family: var(--font-display);
		font-size: var(--text-sm);
		font-weight: 600;
		color: var(--fg-primary);
		white-space: nowrap;
	}

	.pin-city {
		font-size: 0.8125rem;
		color: var(--fg-secondary);
		white-space: nowrap;
	}

	/* Expanded Selected Client Callout Content */
	.detail-card-main {
		display: flex;
		align-items: flex-start;
		gap: 0.75rem;
	}

	.detail-logo {
		width: 26px;
		height: 26px;
		margin-top: 2px;
		display: flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.detail-info {
		flex: 1;
		min-width: 0;
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.detail-top-line {
		display: flex;
		align-items: flex-start;
		justify-content: space-between;
		gap: 0.5rem;
	}

	.detail-company {
		font-family: var(--font-display);
		font-size: 0.9375rem;
		font-weight: 700;
		line-height: 1.25;
		color: var(--fg-primary);
	}

	.detail-close-btn {
		width: 24px;
		height: 24px;
		border-radius: 0;
		border: 1px solid var(--border-subtle);
		background: transparent;
		color: var(--fg-secondary);
		display: inline-flex;
		align-items: center;
		justify-content: center;
		padding: 0;
		flex-shrink: 0;
		transition:
			border-color 0.18s ease,
			color 0.18s ease,
			background-color 0.18s ease;
	}

	.detail-close-btn:hover {
		border-color: var(--accent);
		color: var(--fg-primary);
		background: var(--accent-soft);
	}

	.detail-roles {
		font-size: 0.8125rem;
		line-height: 1.35;
		color: var(--fg-secondary);
	}

	.detail-meta-row {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 0.35rem 0.6rem;
		margin-top: 0.2rem;
		padding-top: 0.4rem;
		border-top: 1px solid var(--border-hairline);
		font-size: 0.8125rem;
		color: var(--fg-muted);
	}

	.detail-loc {
		display: inline-flex;
		align-items: center;
		gap: 0.28rem;
		color: var(--fg-secondary);
	}

	.detail-period {
		font-family: var(--font-mono);
		font-variant-numeric: tabular-nums;
	}

	.globe-bottom-fade {
		position: absolute;
		inset: auto 0 0 0;
		height: 54px;
		background: linear-gradient(to top, var(--bg-surface) 0%, transparent 100%);
		pointer-events: none;
		opacity: 0.65;
	}

	.globe-drag-hint {
		position: absolute;
		bottom: 14px;
		right: 18px;
		z-index: 3;
		font-size: var(--text-sm);
		color: var(--fg-muted);
		pointer-events: none;
	}

	/* --- LinkedIn-Style Chronological Experience List View --- */
	.experience-list-view {
		width: 100%;
	}

	.experience-timeline {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-direction: column;
	}

	.timeline-entry + .timeline-entry {
		border-top: 1px solid var(--border-hairline);
	}

	.timeline-row {
		position: relative;
		width: 100%;
		display: grid;
		grid-template-columns: 20px 34px minmax(0, 1fr) auto;
		align-items: center;
		gap: 0.5rem 1rem;
		padding: 1.2rem 1.4rem;
		border: none;
		border-left: 2px solid transparent;
		border-radius: 0;
		background: transparent;
		color: var(--fg-primary);
		text-align: left;
		font: inherit;
		transition:
			background-color 0.18s ease,
			border-color 0.18s ease;
	}

	.timeline-row:hover {
		background: var(--bg-chip-hover);
	}

	.timeline-row.is-selected {
		background: var(--accent-soft);
		border-left-color: var(--accent);
	}

	.timeline-rail {
		position: relative;
		align-self: stretch;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.timeline-rail::before {
		content: '';
		position: absolute;
		top: calc(-1.2rem - 1px);
		bottom: -1.2rem;
		left: 50%;
		width: 1px;
		background: var(--border-subtle);
		transform: translateX(-50%);
	}

	.timeline-entry:first-child .timeline-rail::before {
		top: 50%;
	}

	.timeline-entry:last-child .timeline-rail::before {
		bottom: 50%;
	}

	.timeline-node {
		position: relative;
		z-index: 1;
		width: 9px;
		height: 9px;
		background: var(--bg-surface);
		border: 1.5px solid var(--border-strong);
		transition:
			background-color 0.18s ease,
			border-color 0.18s ease;
	}

	.timeline-row.is-current .timeline-node {
		border-color: var(--accent);
		background: var(--accent);
	}

	.timeline-row.is-selected .timeline-node,
	.timeline-row:hover .timeline-node {
		border-color: var(--accent);
	}

	.timeline-logo {
		width: 32px;
		height: 32px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.timeline-primary {
		display: flex;
		flex-direction: column;
		gap: 0.2rem;
		min-width: 0;
	}

	.timeline-company {
		font-family: var(--font-display);
		font-size: var(--text-body);
		font-weight: 700;
		color: var(--fg-primary);
		line-height: 1.3;
	}

	.timeline-row.is-selected .timeline-company {
		color: var(--accent-text);
	}

	.timeline-roles {
		font-size: var(--text-sm);
		color: var(--fg-secondary);
		line-height: 1.4;
	}

	.timeline-meta {
		display: flex;
		flex-direction: column;
		align-items: flex-end;
		gap: 0.24rem;
		text-align: right;
		flex-shrink: 0;
	}

	.timeline-period {
		font-family: var(--font-mono);
		font-size: var(--text-sm);
		font-variant-numeric: tabular-nums;
		color: var(--fg-secondary);
		white-space: nowrap;
	}

	.timeline-submeta {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		font-size: var(--text-sm);
		color: var(--fg-muted);
		white-space: nowrap;
	}

	.timeline-loc {
		display: inline-flex;
		align-items: center;
		gap: 0.28rem;
	}

	.timeline-dot {
		color: var(--border-strong);
	}

	@media (max-width: 760px) {
		.timeline-row {
			grid-template-columns: 16px 28px minmax(0, 1fr);
			grid-template-rows: auto auto;
			align-items: start;
			padding: 1rem 1rem;
			gap: 0.35rem 0.75rem;
		}

		.timeline-rail {
			grid-row: 1 / -1;
			align-self: stretch;
			padding-top: 0.35rem;
			align-items: flex-start;
		}

		.timeline-rail::before {
			top: calc(-1rem - 1px);
			bottom: -1rem;
		}

		.timeline-entry:first-child .timeline-rail::before {
			top: calc(0.35rem + 4.5px);
		}

		.timeline-entry:last-child .timeline-rail::before {
			bottom: calc(100% - 0.35rem - 4.5px);
		}

		.timeline-logo {
			width: 26px;
			height: 26px;
			margin-top: 0.1rem;
		}

		.timeline-meta {
			grid-column: 3;
			align-items: flex-start;
			text-align: left;
			margin-top: 0.25rem;
		}

		.timeline-period,
		.timeline-submeta {
			white-space: normal;
			flex-wrap: wrap;
		}
	}

	@media (max-width: 640px) {
		.globe-telemetry-bar {
			padding: 0.55rem 0.9rem;
			gap: 0.5rem;
		}

		.coord-readout,
		.list-filter-hint {
			display: none;
		}

		.globe-viewport {
			aspect-ratio: 1 / 1;
			min-height: 310px;
			max-height: 390px;
		}

		.globe-client-pin {
			padding: 0.35rem 0.6rem 0.35rem 0.45rem;
			gap: 0.45rem;
		}

		.pin-logo {
			width: 20px;
			height: 20px;
		}

		.pin-name {
			font-size: 0.8125rem;
		}

		.pin-city {
			display: none;
		}

		.globe-client-pin.is-selected {
			width: min(268px, calc(100% - 20px));
			padding: 0.62rem 0.72rem;
		}

		.detail-card-main {
			gap: 0.55rem;
		}

		.detail-logo {
			width: 20px;
			height: 20px;
			margin-top: 1px;
		}

		.detail-info {
			gap: 0.2rem;
		}

		.detail-company {
			font-size: 0.84rem;
			line-height: 1.2;
		}

		.detail-roles {
			font-size: 0.75rem;
			line-height: 1.3;
		}

		.detail-meta-row {
			margin-top: 0.15rem;
			padding-top: 0.32rem;
			gap: 0.2rem 0.5rem;
			font-size: 0.72rem;
		}

		.globe-drag-hint {
			display: none;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.view-switch-btn,
		.timeline-row,
		.timeline-node,
		.globe-client-pin {
			transition: none;
			animation: none;
		}
	}
</style>
