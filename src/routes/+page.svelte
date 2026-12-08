<script lang="ts">
	import { onMount } from 'svelte';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import type { Topology } from 'topojson-specification';
	import AnimatedLogo from '#lib/components/AnimatedLogo.svelte';
	import TacticalBackground from '#lib/components/TacticalBackground.svelte';
	import TacticalCursorHud from '#lib/components/TacticalCursorHud.svelte';
	import GlobeViz from '#lib/components/GlobeViz.svelte';
	import ScreenshotModal from '#lib/components/ScreenshotModal.svelte';
	import {
		CLIENTS,
		PROJECTS,
		EXPERTISE,
		SOCIAL_CHANNELS,
		PRELOAD_IMAGE_URLS,
		HOME_BASE,
		getInitialTheme,
		toggleThemeMode,
		type ThemeMode,
		type ProjectClientId,
		type ProjectItem
	} from '#lib';
	import {
		Sun,
		Moon,
		ExternalLink,
		ArrowUpRight,
		ArrowUp,
		Layers,
		Blocks,
		Globe,
		Brain,
		Mail,
		Briefcase,
		MessageSquare,
		Play,
		Terminal,
		Copy,
		Check,
		FileUser,
		Download,
		CircleHelp
	} from '@lucide/svelte';

	// --- Loading & Preload State ---
	let loaderPhase = $state<'loading' | 'docking' | 'done'>('loading');
	let preloadProgress = $state(12);
	let loaderLogoWrapEl: HTMLDivElement | undefined = $state();
	let navLogoSlotEl: HTMLButtonElement | undefined = $state();
	let dockTransform = $state('');
	let worldTopology = $state<Topology | null>(null);

	// --- Theme State ---
	let theme = $state<ThemeMode>('dark');

	// --- Scroll & Logo Progress State ---
	let scrollProgress = $state(0);
	let isScrolled = $state(false);
	let activeSection = $state<'intro' | 'projects' | 'expertise' | 'connect'>('intro');
	let introHeadingEl: HTMLHeadingElement | undefined = $state();

	// --- Timezone Conversion State ---
	let myTimeText = $state('8:51 pm');
	let myIsDay = $state(false);
	let visitorTimeText = $state('8:51 pm');
	let visitorIsDay = $state(false);
	let visitorGmtLabel = $state('GMT+6');

	// --- Projects Filtering, Drag/Swipe Carousel, Slider Line & Modal State ---
	let selectedClient = $state<ProjectClientId | null>(null);
	let activeModalProject = $state<ProjectItem | null>(null);
	let carouselTrackEl: HTMLDivElement | undefined = $state();
	let sliderTrackEl: HTMLDivElement | undefined = $state();
	let isCarouselPaused = $state(false);
	let isDraggingCarousel = $state(false);
	let isDraggingSlider = $state(false);
	let cardsPerPage = $state(3);
	let carouselScrollRatio = $state(0);
	let lastCarouselInteractionTime = 0;

	const filteredProjects = $derived(
		selectedClient ? PROJECTS.filter((p) => p.clientId === selectedClient) : PROJECTS
	);

	const hasCarouselOverflow = $derived(filteredProjects.length > cardsPerPage);
	const sliderThumbWidthPct = $derived(
		Math.max(14, Math.min(100, (cardsPerPage / Math.max(1, filteredProjects.length)) * 100))
	);
	const sliderThumbLeftPct = $derived(carouselScrollRatio * (100 - sliderThumbWidthPct));

	// --- Connect Section Discord Copy & Reveal State ---
	let isDiscordHovered = $state(false);
	let isDiscordClicked = $state(false);
	let isDiscordCopied = $state(false);
	let discordCopyTimeout: number | undefined;

	async function handleCopyDiscord(username: string) {
		isDiscordClicked = true;
		try {
			await navigator.clipboard.writeText(username);
		} catch {
			// Ignore clipboard write errors
		}
		isDiscordCopied = true;
		if (discordCopyTimeout !== undefined) {
			window.clearTimeout(discordCopyTimeout);
		}
		discordCopyTimeout = window.setTimeout(() => {
			isDiscordCopied = false;
		}, 2200);
	}

	const currentYear = new Date().getFullYear();

	function isDayTime(hour24: number): boolean {
		return hour24 >= 6 && hour24 < 18;
	}

	function formatTimeAndHour(date: Date, timeZone?: string): { formatted: string; hour24: number } {
		const parts = new Intl.DateTimeFormat('en-US', {
			hour: 'numeric',
			minute: '2-digit',
			hour12: true,
			...(timeZone ? { timeZone } : {})
		}).formatToParts(date);

		const hourStr = parts.find((p) => p.type === 'hour')?.value ?? '12';
		const minStr = parts.find((p) => p.type === 'minute')?.value ?? '00';
		const dayPeriod = (parts.find((p) => p.type === 'dayPeriod')?.value ?? 'AM').toLowerCase();

		const hour24Parts = new Intl.DateTimeFormat('en-GB', {
			hour: '2-digit',
			hour12: false,
			...(timeZone ? { timeZone } : {})
		}).formatToParts(date);
		const rawH = parseInt(hour24Parts.find((p) => p.type === 'hour')?.value ?? '12', 10);
		const hour24 = Number.isNaN(rawH) ? 12 : rawH % 24;

		return {
			formatted: `${hourStr}:${minStr} ${dayPeriod}`,
			hour24
		};
	}

	function formatVisitorGmtOffset(date: Date): string {
		const totalMinutes = -date.getTimezoneOffset();
		const sign = totalMinutes >= 0 ? '+' : '-';
		const absMinutes = Math.abs(totalMinutes);
		const hours = Math.floor(absMinutes / 60);
		const mins = absMinutes % 60;
		if (mins === 0) {
			return `GMT${sign}${hours}`;
		}
		return `GMT${sign}${hours}:${String(mins).padStart(2, '0')}`;
	}

	function updateClocks() {
		const now = new Date();
		const ash = formatTimeAndHour(now, HOME_BASE.timeZone);
		myTimeText = ash.formatted;
		myIsDay = isDayTime(ash.hour24);

		const visitor = formatTimeAndHour(now);
		visitorTimeText = visitor.formatted;
		visitorIsDay = isDayTime(visitor.hour24);
		visitorGmtLabel = formatVisitorGmtOffset(now);
	}

	function handleToggleTheme() {
		theme = toggleThemeMode(theme);
	}

	function scrollToTop() {
		window.scrollTo({ top: 0, behavior: 'smooth' });
		if (window.location.hash) {
			void goto(resolve('/'), { replace: true, shallow: true });
		}
		introHeadingEl?.focus({ preventScroll: true });
	}

	function syncCarouselScrollRatio() {
		if (!carouselTrackEl) return;
		const maxScroll = carouselTrackEl.scrollWidth - carouselTrackEl.clientWidth;
		carouselScrollRatio =
			maxScroll > 1 ? Math.min(1, Math.max(0, carouselTrackEl.scrollLeft / maxScroll)) : 0;
	}

	function getClosestCardSnapLeft(
		trackEl: HTMLElement,
		cardSelector: string,
		targetLeft: number
	): number {
		const maxScroll = Math.max(0, trackEl.scrollWidth - trackEl.clientWidth);
		if (maxScroll <= 2) return 0;
		const cards = Array.from(trackEl.querySelectorAll<HTMLElement>(cardSelector));
		if (cards.length === 0) return Math.min(maxScroll, Math.max(0, targetLeft));

		const baseOffset = cards[0].offsetLeft;
		const clampedTarget = Math.min(maxScroll, Math.max(0, targetLeft));
		let bestOffset = 0;
		let minDiff = Infinity;

		for (const card of cards) {
			const offset = Math.min(maxScroll, Math.max(0, card.offsetLeft - baseOffset));
			const diff = Math.abs(offset - clampedTarget);
			if (diff < minDiff) {
				minDiff = diff;
				bestOffset = offset;
			}
		}
		return bestOffset;
	}

	function handleSelectClient(clientId: ProjectClientId | null) {
		selectedClient = clientId;
		carouselScrollRatio = 0;
		lastCarouselInteractionTime = performance.now();
		if (carouselTrackEl) {
			carouselTrackEl.scrollTo({ left: 0, behavior: 'smooth' });
		}
	}

	function getProjectCountForClient(clientId: ProjectClientId): number {
		return PROJECTS.filter((p) => p.clientId === clientId).length;
	}

	// --- Pointer Drag / Swipe Gesture Handlers for Projects Carousel ---
	let dragStartX = 0;
	let dragLastX = 0;
	let dragLastTime = 0;
	let dragVelocityX = 0;
	let dragStartScrollLeft = 0;
	let hasDraggedCarousel = false;
	let suppressCardClick = false;
	let lastModalCloseTime = 0;
	let scrollSyncRaf = 0;

	function handleCloseModal() {
		lastModalCloseTime = performance.now();
		suppressCardClick = true;
		window.setTimeout(() => {
			suppressCardClick = false;
		}, 400);
		activeModalProject = null;
	}

	function onCarouselPointerDown(e: PointerEvent) {
		if (e.button !== 0 || !carouselTrackEl) return;
		isDraggingCarousel = true;
		hasDraggedCarousel = false;
		lastCarouselInteractionTime = performance.now();
		dragStartX = e.clientX;
		dragLastX = e.clientX;
		dragLastTime = performance.now();
		dragVelocityX = 0;
		dragStartScrollLeft = carouselTrackEl.scrollLeft;
	}

	function onCarouselPointerMove(e: PointerEvent) {
		if (!isDraggingCarousel || !carouselTrackEl) return;
		const dx = e.clientX - dragStartX;

		if (!hasDraggedCarousel && Math.abs(dx) > 6) {
			hasDraggedCarousel = true;
			suppressCardClick = true;
			try {
				carouselTrackEl.setPointerCapture(e.pointerId);
			} catch {
				// Ignore capture errors
			}
		}

		if (hasDraggedCarousel) {
			const now = performance.now();
			const dt = Math.max(1, now - dragLastTime);
			dragVelocityX = (e.clientX - dragLastX) / dt;
			dragLastX = e.clientX;
			dragLastTime = now;
			lastCarouselInteractionTime = now;

			carouselTrackEl.scrollLeft = dragStartScrollLeft - dx;
			syncCarouselScrollRatio();
		}
	}

	function onCarouselPointerUp(e: PointerEvent) {
		if (!isDraggingCarousel) return;
		isDraggingCarousel = false;
		lastCarouselInteractionTime = performance.now();

		if (carouselTrackEl) {
			try {
				if (carouselTrackEl.hasPointerCapture(e.pointerId)) {
					carouselTrackEl.releasePointerCapture(e.pointerId);
				}
			} catch {
				// Ignore release errors
			}
		}

		if (hasDraggedCarousel && carouselTrackEl) {
			const projectedLeft = carouselTrackEl.scrollLeft - dragVelocityX * 220;
			const snappedLeft = getClosestCardSnapLeft(carouselTrackEl, '.project-card', projectedLeft);
			carouselTrackEl.scrollTo({
				left: snappedLeft,
				behavior: 'smooth'
			});

			window.setTimeout(() => {
				suppressCardClick = false;
			}, 60);
		} else {
			suppressCardClick = false;
		}

		hasDraggedCarousel = false;
	}

	function onCarouselClickCapture(e: MouseEvent) {
		if (suppressCardClick || performance.now() - lastModalCloseTime < 400) {
			e.preventDefault();
			e.stopPropagation();
			suppressCardClick = false;
		}
	}

	function onCarouselScroll() {
		if (isDraggingCarousel || isDraggingSlider || isKeyboardScrolling || scrollSyncRaf) return;
		scrollSyncRaf = requestAnimationFrame(() => {
			scrollSyncRaf = 0;
			if (!isDraggingCarousel && !isDraggingSlider && !isKeyboardScrolling) {
				syncCarouselScrollRatio();
			}
		});
	}

	// --- Draggable Slider Line Handlers (Projects) ---
	let sliderGrabOffsetPx = 0;

	function applySliderPointerPosition(clientX: number) {
		if (!sliderTrackEl || !carouselTrackEl) return;
		const rect = sliderTrackEl.getBoundingClientRect();
		const trackW = Math.max(1, rect.width);
		const thumbW = (sliderThumbWidthPct / 100) * trackW;
		const usableW = Math.max(1, trackW - thumbW);
		const pointerX = clientX - rect.left;
		const nextRatio = Math.min(1, Math.max(0, (pointerX - sliderGrabOffsetPx) / usableW));
		carouselScrollRatio = nextRatio;
		const maxScroll = Math.max(0, carouselTrackEl.scrollWidth - carouselTrackEl.clientWidth);
		carouselTrackEl.scrollLeft = nextRatio * maxScroll;
	}

	function onSliderPointerDown(e: PointerEvent) {
		if (e.button !== 0 || !sliderTrackEl || !carouselTrackEl) return;
		isDraggingSlider = true;
		lastCarouselInteractionTime = performance.now();

		const rect = sliderTrackEl.getBoundingClientRect();
		const trackW = Math.max(1, rect.width);
		const thumbW = (sliderThumbWidthPct / 100) * trackW;
		const usableW = Math.max(1, trackW - thumbW);
		const pointerX = e.clientX - rect.left;
		const currentThumbLeft = carouselScrollRatio * usableW;

		if (pointerX >= currentThumbLeft && pointerX <= currentThumbLeft + thumbW) {
			sliderGrabOffsetPx = pointerX - currentThumbLeft;
		} else {
			sliderGrabOffsetPx = thumbW / 2;
			applySliderPointerPosition(e.clientX);
		}

		try {
			sliderTrackEl.setPointerCapture(e.pointerId);
		} catch {
			// Ignore capture errors
		}
	}

	function onSliderPointerMove(e: PointerEvent) {
		if (!isDraggingSlider) return;
		lastCarouselInteractionTime = performance.now();
		applySliderPointerPosition(e.clientX);
	}

	function onSliderPointerUp(e: PointerEvent) {
		if (!isDraggingSlider) return;
		isDraggingSlider = false;
		lastCarouselInteractionTime = performance.now();
		if (sliderTrackEl) {
			try {
				if (sliderTrackEl.hasPointerCapture(e.pointerId)) {
					sliderTrackEl.releasePointerCapture(e.pointerId);
				}
			} catch {
				// Ignore release errors
			}
		}
	}

	let sliderHeldDir = 0;
	let sliderKeyRaf = 0;
	let sliderKeyLastTime = 0;
	let sliderKeyVelocity = 0;
	let isKeyboardScrolling = false;
	let keyboardTargetLeft: number | null = null;
	let keyboardTargetTimer: number | undefined;

	function stopSliderKeyGlide() {
		sliderHeldDir = 0;
		if (sliderKeyRaf) {
			cancelAnimationFrame(sliderKeyRaf);
			sliderKeyRaf = 0;
		}
		sliderKeyVelocity = 0;
		isKeyboardScrolling = false;
	}

	function stepSliderKeyLoop(now: number) {
		if (!carouselTrackEl) {
			stopSliderKeyGlide();
			return;
		}

		const dt = Math.min(0.05, Math.max(0.001, (now - sliderKeyLastTime) / 1000));
		sliderKeyLastTime = now;

		const maxScroll = Math.max(0, carouselTrackEl.scrollWidth - carouselTrackEl.clientWidth);
		if (maxScroll <= 1) {
			stopSliderKeyGlide();
			return;
		}

		const maxSpeedPxPerSec = 1050;
		if (sliderHeldDir !== 0) {
			const targetVelocity = sliderHeldDir * maxSpeedPxPerSec;
			const accelFactor = 1 - Math.exp(-dt * 11);
			sliderKeyVelocity += (targetVelocity - sliderKeyVelocity) * accelFactor;
		} else {
			sliderKeyVelocity *= Math.exp(-dt * 14);
			if (Math.abs(sliderKeyVelocity) < 16) {
				stopSliderKeyGlide();
				return;
			}
		}

		const nextLeft = Math.min(
			maxScroll,
			Math.max(0, carouselTrackEl.scrollLeft + sliderKeyVelocity * dt)
		);
		carouselTrackEl.scrollLeft = nextLeft;
		carouselScrollRatio = nextLeft / maxScroll;
		lastCarouselInteractionTime = now;

		if (
			(nextLeft <= 0 && sliderKeyVelocity < 0) ||
			(nextLeft >= maxScroll && sliderKeyVelocity > 0)
		) {
			sliderKeyVelocity = 0;
			if (sliderHeldDir === 0) {
				stopSliderKeyGlide();
				return;
			}
		}

		sliderKeyRaf = requestAnimationFrame(stepSliderKeyLoop);
	}

	function getKeyboardStepPx(): number {
		if (!carouselTrackEl) return 360;
		const firstCard = carouselTrackEl.querySelector<HTMLElement>('.project-card');
		if (firstCard) {
			return firstCard.offsetWidth + 20;
		}
		const maxScroll = Math.max(1, carouselTrackEl.scrollWidth - carouselTrackEl.clientWidth);
		return maxScroll * 0.14;
	}

	function onSliderKeyDown(e: KeyboardEvent) {
		if (!carouselTrackEl) return;
		const maxScroll = Math.max(0, carouselTrackEl.scrollWidth - carouselTrackEl.clientWidth);
		if (maxScroll <= 1) return;

		if (e.key === 'ArrowRight' || e.key === 'ArrowLeft') {
			e.preventDefault();
			const dir = e.key === 'ArrowRight' ? 1 : -1;
			lastCarouselInteractionTime = performance.now();

			if (e.repeat) {
				// Switch smoothly into continuous rAF gliding while key is held
				keyboardTargetLeft = null;
				if (keyboardTargetTimer !== undefined) {
					window.clearTimeout(keyboardTargetTimer);
					keyboardTargetTimer = undefined;
				}
				sliderHeldDir = dir;
				isKeyboardScrolling = true;
				if (!sliderKeyRaf) {
					sliderKeyLastTime = performance.now();
					sliderKeyVelocity = dir * 420;
					sliderKeyRaf = requestAnimationFrame(stepSliderKeyLoop);
				}
				return;
			}

			// Single tap: advance smoothly by one card, accumulating rapid taps cleanly
			stopSliderKeyGlide();
			const baseLeft = keyboardTargetLeft ?? carouselTrackEl.scrollLeft;
			const nextLeft = Math.min(maxScroll, Math.max(0, baseLeft + dir * getKeyboardStepPx()));
			keyboardTargetLeft = nextLeft;
			carouselScrollRatio = nextLeft / maxScroll;
			isKeyboardScrolling = true;
			carouselTrackEl.scrollTo({ left: nextLeft, behavior: 'smooth' });

			if (keyboardTargetTimer !== undefined) {
				window.clearTimeout(keyboardTargetTimer);
			}
			keyboardTargetTimer = window.setTimeout(() => {
				keyboardTargetLeft = null;
				isKeyboardScrolling = false;
				syncCarouselScrollRatio();
			}, 360);
		} else if (e.key === 'Home' || e.key === 'End') {
			e.preventDefault();
			stopSliderKeyGlide();
			const nextLeft = e.key === 'Home' ? 0 : maxScroll;
			keyboardTargetLeft = nextLeft;
			carouselScrollRatio = e.key === 'Home' ? 0 : 1;
			lastCarouselInteractionTime = performance.now();
			isKeyboardScrolling = true;
			carouselTrackEl.scrollTo({ left: nextLeft, behavior: 'smooth' });
			if (keyboardTargetTimer !== undefined) {
				window.clearTimeout(keyboardTargetTimer);
			}
			keyboardTargetTimer = window.setTimeout(() => {
				keyboardTargetLeft = null;
				isKeyboardScrolling = false;
				syncCarouselScrollRatio();
			}, 420);
		}
	}

	function onSliderKeyUp(e: KeyboardEvent) {
		if (
			(e.key === 'ArrowRight' && sliderHeldDir === 1) ||
			(e.key === 'ArrowLeft' && sliderHeldDir === -1)
		) {
			sliderHeldDir = 0;
		}
	}

	function onSliderBlur() {
		if (sliderHeldDir !== 0) {
			sliderHeldDir = 0;
		}
	}

	onMount(() => {
		const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
		theme = getInitialTheme();
		lastCarouselInteractionTime = performance.now();

		updateClocks();
		const clockTimer = window.setInterval(updateClocks, 15000);

		// --- Background Preloader during Centered Logo Animation ---
		const startTime = performance.now();
		const minDisplayMs = prefersReducedMotion ? 180 : 1250;

		async function runPreloadSequence() {
			const totalTasks = PRELOAD_IMAGE_URLS.length + 1;
			let completed = 0;

			const bump = () => {
				completed += 1;
				preloadProgress = Math.min(100, Math.round((completed / totalTasks) * 100));
			};

			const geoPromise = fetch('/geo/countries-110m.json')
				.then((r) => (r.ok ? r.json() : null))
				.then((topo: Topology | null) => {
					if (topo) worldTopology = topo;
					bump();
				})
				.catch(() => bump());

			const imagePromises = PRELOAD_IMAGE_URLS.map(
				(src) =>
					new Promise<void>((resolve) => {
						const img = new Image();
						img.onload = () => {
							bump();
							resolve();
						};
						img.onerror = () => {
							bump();
							resolve();
						};
						img.src = src;
					})
			);

			await Promise.all([
				Promise.race([
					Promise.all([geoPromise, ...imagePromises]),
					new Promise<void>((r) => setTimeout(r, 2400))
				]),
				new Promise<void>((r) => {
					const elapsed = performance.now() - startTime;
					setTimeout(r, Math.max(0, minDisplayMs - elapsed));
				})
			]);

			preloadProgress = 100;

			if (prefersReducedMotion) {
				loaderPhase = 'done';
				return;
			}

			// Compute exact FLIP transform from center loader logo to top-left navbar logo
			if (loaderLogoWrapEl && navLogoSlotEl) {
				const logoSlot = navLogoSlotEl.querySelector('.logo-wrapper') ?? navLogoSlotEl;
				const fromRect = loaderLogoWrapEl.getBoundingClientRect();
				const toRect = logoSlot.getBoundingClientRect();

				const fromCenterX = fromRect.left + fromRect.width / 2;
				const fromCenterY = fromRect.top + fromRect.height / 2;
				const toCenterX = toRect.left + toRect.width / 2;
				const toCenterY = toRect.top + toRect.height / 2;

				const dx = toCenterX - fromCenterX;
				const dy = toCenterY - fromCenterY;
				const scale = toRect.width / Math.max(1, fromRect.width);

				dockTransform = `translate3d(${dx.toFixed(1)}px, ${dy.toFixed(1)}px, 0) scale(${scale.toFixed(4)})`;
			}

			loaderPhase = 'docking';
			window.setTimeout(() => {
				loaderPhase = 'done';
			}, 620);
		}

		runPreloadSequence();

		// --- On-Demand Smooth Scroll Progress & Responsive Cards Per Page ---
		let targetScrollP = 0;
		let currentScrollP = 0;
		let scrollRafId = 0;

		function stepScrollProgress() {
			const diff = targetScrollP - currentScrollP;
			if (Math.abs(diff) > 0.0005) {
				currentScrollP += diff * 0.22;
				scrollProgress = currentScrollP;
				scrollRafId = requestAnimationFrame(stepScrollProgress);
			} else {
				currentScrollP = targetScrollP;
				scrollProgress = targetScrollP;
				scrollRafId = 0;
			}
		}

		function updateResponsiveCardsPerPage() {
			const w = window.innerWidth;
			const next = w <= 640 ? 1 : w <= 960 ? 2 : 3;
			if (next !== cardsPerPage) {
				cardsPerPage = next;
			}
		}

		function handleScrollOrResize() {
			isScrolled = window.scrollY > 18;
			updateResponsiveCardsPerPage();
			syncCarouselScrollRatio();
			const maxScroll = Math.max(
				1,
				document.documentElement.scrollHeight - document.documentElement.clientHeight - 2
			);
			targetScrollP = Math.min(1, Math.max(0, window.scrollY / maxScroll));
			if (!scrollRafId) {
				scrollRafId = requestAnimationFrame(stepScrollProgress);
			}
		}

		handleScrollOrResize();
		window.addEventListener('scroll', handleScrollOrResize, { passive: true });
		window.addEventListener('resize', handleScrollOrResize, { passive: true });

		// --- Delayed Auto-Scroll Timer for Projects Gallery (9.5s idle delay) ---
		const AUTO_SCROLL_IDLE_MS = 9500;
		let isCarouselVisible = false;

		const autoAdvanceTimer = window.setInterval(() => {
			const now = performance.now();
			if (
				prefersReducedMotion ||
				!isCarouselVisible ||
				isCarouselPaused ||
				isDraggingCarousel ||
				isDraggingSlider ||
				activeModalProject ||
				!hasCarouselOverflow ||
				!carouselTrackEl ||
				now - lastCarouselInteractionTime < AUTO_SCROLL_IDLE_MS
			) {
				return;
			}

			const maxScroll = carouselTrackEl.scrollWidth - carouselTrackEl.clientWidth;
			if (maxScroll <= 4) return;

			const cards = Array.from(carouselTrackEl.querySelectorAll<HTMLElement>('.project-card'));
			if (cards.length === 0) return;
			const baseOffset = cards[0].offsetLeft;
			const currentLeft = carouselTrackEl.scrollLeft;

			let nextLeft = 0;
			if (currentLeft < maxScroll - 8) {
				let currentCardIdx = 0;
				let minDiff = Infinity;
				for (let i = 0; i < cards.length; i++) {
					const offset = cards[i].offsetLeft - baseOffset;
					const diff = Math.abs(offset - currentLeft);
					if (diff < minDiff) {
						minDiff = diff;
						currentCardIdx = i;
					}
				}
				const targetIdx = Math.min(
					Math.max(0, cards.length - cardsPerPage),
					currentCardIdx + cardsPerPage
				);
				nextLeft =
					targetIdx > currentCardIdx
						? Math.min(maxScroll, cards[targetIdx].offsetLeft - baseOffset)
						: maxScroll;
			}

			lastCarouselInteractionTime = now;
			carouselTrackEl.scrollTo({ left: nextLeft, behavior: 'smooth' });
		}, 1200);

		const carouselObserver = new IntersectionObserver(
			(entries) => {
				for (const entry of entries) {
					isCarouselVisible = entry.isIntersecting;
					if (entry.isIntersecting) {
						lastCarouselInteractionTime = performance.now();
					}
				}
			},
			{ threshold: 0.1 }
		);

		if (carouselTrackEl) {
			carouselObserver.observe(carouselTrackEl);
		}

		// Scrollspy synchronization
		const sections = Array.from(document.querySelectorAll<HTMLElement>('main section[id]'));
		const navObserver = new IntersectionObserver(
			(entries) => {
				for (const entry of entries) {
					if (entry.isIntersecting) {
						const id = entry.target.getAttribute('id') as
							'intro' | 'projects' | 'expertise' | 'connect' | null;
						if (id) {
							activeSection = id;
						}
					}
				}
			},
			{ rootMargin: '-32% 0px -52% 0px', threshold: 0 }
		);

		sections.forEach((sec) => navObserver.observe(sec));

		return () => {
			window.clearInterval(clockTimer);
			window.clearInterval(autoAdvanceTimer);
			if (discordCopyTimeout !== undefined) window.clearTimeout(discordCopyTimeout);
			window.removeEventListener('scroll', handleScrollOrResize);
			window.removeEventListener('resize', handleScrollOrResize);
			if (scrollRafId) cancelAnimationFrame(scrollRafId);
			if (scrollSyncRaf) cancelAnimationFrame(scrollSyncRaf);
			if (sliderKeyRaf) cancelAnimationFrame(sliderKeyRaf);
			if (keyboardTargetTimer !== undefined) window.clearTimeout(keyboardTargetTimer);
			carouselObserver.disconnect();
			navObserver.disconnect();
		};
	});
</script>

<!-- 1. Centered Fast-Paint Loading Screen with FLIP Animation to Top-Left Navbar -->
{#if loaderPhase !== 'done'}
	<div
		class="initial-loader-screen {loaderPhase === 'docking' ? 'is-docking' : ''}"
		aria-label="Loading portfolio"
		aria-busy={loaderPhase === 'loading'}
	>
		<div
			class="loader-logo-stage"
			bind:this={loaderLogoWrapEl}
			style={loaderPhase === 'docking' && dockTransform
				? `transform: ${dockTransform};`
				: undefined}
		>
			<AnimatedLogo mode="loader" isDocking={loaderPhase === 'docking'} size={136} />
		</div>

		<div class="loader-telemetry {loaderPhase === 'docking' ? 'is-fading' : ''}">
			<div class="loader-bar-track">
				<div class="loader-bar-fill" style="width: {preloadProgress}%;"></div>
			</div>
			<div class="loader-status-row">
				<span>Loading</span>
				<span>{preloadProgress}%</span>
			</div>
		</div>
	</div>
{/if}

<!-- 2. Deep Tactical Wireframe & Optical Focus-Hunting Background -->
<TacticalBackground />

<!-- 3. Sci-Fi HUD Lock-On Layer & Custom Inverse Cursor Dot -->
<TacticalCursorHud />

<!-- 4. Edge-to-Edge Architectural Top Navbar (bleeds cleanly at y = 0, frosted surface on scroll) -->
<header class="site-header {isScrolled ? 'is-scrolled' : ''}">
	<div class="header-inner">
		<!-- Top-Left Scroll-Driven Animated Logo & Brand Mark -->
		<button
			type="button"
			class="brand-logo-btn {loaderPhase !== 'done' ? 'is-awaiting-dock' : ''}"
			bind:this={navLogoSlotEl}
			onclick={scrollToTop}
			aria-label="Scroll to top of page"
			title="Back to top ({Math.round(scrollProgress * 100)}%)"
		>
			<AnimatedLogo mode="scroll" progress={scrollProgress} size={36} />
			<span class="brand-name">Ash</span>
			<span class="logo-scroll-readout" aria-hidden="true">
				{String(Math.round(scrollProgress * 100)).padStart(3, '0')}%
			</span>
		</button>

		<!-- Single-Line Anchor Navigation -->
		<nav class="navbar-links" aria-label="Primary sections">
			<a
				href="#intro"
				class="nav-link {activeSection === 'intro' ? 'is-active' : ''}"
				aria-current={activeSection === 'intro' ? 'true' : undefined}
				onclick={() => (activeSection = 'intro')}
			>
				Intro
			</a>
			<a
				href="#projects"
				class="nav-link {activeSection === 'projects' ? 'is-active' : ''}"
				aria-current={activeSection === 'projects' ? 'true' : undefined}
				onclick={() => (activeSection = 'projects')}
			>
				Projects
			</a>
			<a
				href="#expertise"
				class="nav-link {activeSection === 'expertise' ? 'is-active' : ''}"
				aria-current={activeSection === 'expertise' ? 'true' : undefined}
				onclick={() => (activeSection = 'expertise')}
			>
				Expertise
			</a>
			<a
				href="#connect"
				class="nav-link {activeSection === 'connect' ? 'is-active' : ''}"
				aria-current={activeSection === 'connect' ? 'true' : undefined}
				onclick={() => (activeSection = 'connect')}
			>
				Connect
			</a>
		</nav>

		<!-- Top-Right Dark / Light Theme Toggle -->
		<button
			type="button"
			class="theme-toggle-btn"
			onclick={handleToggleTheme}
			aria-pressed={theme === 'dark'}
			aria-label={theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'}
			title={theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'}
		>
			{#if theme === 'dark'}
				<Sun size={16} />
				<span class="theme-label">Light</span>
			{:else}
				<Moon size={16} />
				<span class="theme-label">Dark</span>
			{/if}
		</button>
	</div>
</header>

<!-- 5. Foreground Architectural Content Plane -->
<main class="page-foreground-plane {loaderPhase === 'loading' ? 'is-preload-hidden' : ''}">
	<!-- ==================== SECTION 1: #intro ==================== -->
	<section id="intro" class="portfolio-section intro-section">
		<div class="intro-stage">
			<h1 id="intro-heading" bind:this={introHeadingEl} tabindex="-1" class="hero-title">
				Hi, I'm <span class="hero-name">Ash</span>
			</h1>

			<p class="hero-subtitle">
				Minecraft Bedrock Add-on Developer and Full Stack Engineer building custom game mechanics,
				web platforms, and AI systems for global studios.
			</p>

			<!-- Clean Single-Line Timezone Sync Strip -->
			<div class="timezone-strip glass-surface" aria-live="polite">
				<span class="tz-segment">
					<span class="tz-label">My</span>
					<span class="tz-clock">
						<span class="tz-celestial" aria-hidden="true">
							{#if myIsDay}
								<Sun size={15} />
							{:else}
								<Moon size={15} />
							{/if}
						</span>
						<strong class="tz-time">{myTimeText}</strong>
					</span>
					<span class="tz-label">in {HOME_BASE.city}</span>
				</span>

				<span class="tz-separator" aria-hidden="true">is</span>

				<span class="tz-segment">
					<span class="tz-label">your</span>
					<span class="tz-clock">
						<span class="tz-celestial" aria-hidden="true">
							{#if visitorIsDay}
								<Sun size={15} />
							{:else}
								<Moon size={15} />
							{/if}
						</span>
						<strong class="tz-time">{visitorTimeText}</strong>
					</span>
					<span class="tz-offset">{visitorGmtLabel}</span>
				</span>
			</div>

			<div class="intro-cta-row">
				<a href="#projects" class="btn-primary glass-surface">
					<span>Explore projects</span>
					<ArrowUpRight size={17} />
				</a>
			</div>
		</div>
	</section>

	<!-- ==================== SECTION 2: #projects ==================== -->
	<section id="projects" class="portfolio-section">
		<div class="section-header-row">
			<h2 class="section-title">Clients &amp; Projects</h2>
			<p class="section-summary">
				<span>{CLIENTS.length} global clients</span>
				<span class="summary-dot" aria-hidden="true">·</span>
				<span>{PROJECTS.length} shipped projects</span>
				<span class="summary-dot" aria-hidden="true">·</span>
				<span>2020 - Present</span>
			</p>
		</div>

		<!-- 3D Interactive Wireframe Globe (D3.js) -->
		<GlobeViz
			selectedClient={selectedClient === 'confidential' ? null : selectedClient}
			onSelectClient={handleSelectClient}
			{worldTopology}
		/>

		<!-- Connected Square Segmented Client Filter Strip -->
		<div
			class="client-filter-strip glass-surface"
			role="toolbar"
			aria-label="Filter projects by client"
		>
			<button
				type="button"
				class="filter-segment {selectedClient === null ? 'is-active' : ''}"
				onclick={() => handleSelectClient(null)}
				aria-pressed={selectedClient === null}
				aria-label="All clients ({PROJECTS.length} projects)"
				title="All clients"
			>
				<span class="segment-label-desktop">All clients</span>
				<span class="segment-label-mobile" aria-hidden="true">All</span>
				<span class="segment-count">{PROJECTS.length}</span>
			</button>

			{#each CLIENTS as client (client.id)}
				{@const isSelected = selectedClient === client.id}
				{@const count = getProjectCountForClient(client.id)}
				<button
					type="button"
					class="filter-segment {isSelected ? 'is-active' : ''}"
					onclick={() => handleSelectClient(isSelected ? null : client.id)}
					aria-pressed={isSelected}
					aria-label="{client.name} ({count} projects)"
					title={client.name}
				>
					<span class="segment-logo" aria-hidden="true">
						{#if client.logoType === 'svg-mask'}
							<span
								class="masked-logo"
								style="-webkit-mask-image: url('{client.logo}'); mask-image: url('{client.logo}');"
							></span>
						{:else}
							<img src={client.logo} alt="" />
						{/if}
					</span>
					<span class="segment-label-text">{client.name}</span>
					<span class="segment-count">{count}</span>
				</button>
			{/each}

			<button
				type="button"
				class="filter-segment {selectedClient === 'confidential' ? 'is-active' : ''}"
				onclick={() =>
					handleSelectClient(selectedClient === 'confidential' ? null : 'confidential')}
				aria-pressed={selectedClient === 'confidential'}
				aria-label="Confidential ({getProjectCountForClient('confidential')} projects)"
				title="Confidential"
			>
				<CircleHelp size={15} class="segment-icon" />
				<span class="segment-label-text">Confidential</span>
				<span class="segment-count">{getProjectCountForClient('confidential')}</span>
			</button>
		</div>

		<!-- Interactive Drag/Swipe Carousel Gallery -->
		<div
			class="projects-gallery-shell"
			onmouseenter={() => (isCarouselPaused = true)}
			onmouseleave={() => (isCarouselPaused = false)}
			onfocusin={() => (isCarouselPaused = true)}
			onfocusout={() => (isCarouselPaused = false)}
			role="group"
			aria-label="Projects carousel gallery"
		>
			<div
				class="projects-carousel-viewport {isDraggingCarousel ? 'is-dragging' : ''}"
				bind:this={carouselTrackEl}
				onpointerdown={onCarouselPointerDown}
				onpointermove={onCarouselPointerMove}
				onpointerup={onCarouselPointerUp}
				onpointercancel={onCarouselPointerUp}
				onclickcapture={onCarouselClickCapture}
				ondragstart={(e) => e.preventDefault()}
				onscroll={onCarouselScroll}
				role="region"
				aria-label="Draggable project cards track"
			>
				{#each filteredProjects as project (project.id)}
					{@const clientObj = CLIENTS.find((c) => c.id === project.clientId)}
					{#if project.externalUrl}
						<a
							href={project.externalUrl}
							target="_blank"
							rel="noreferrer noopener nofollow"
							draggable="false"
							class="project-card glass-surface tactical-frame"
							aria-label="{project.title}, open external link in new tab"
						>
							<div class="card-thumb-wrap">
								<img
									src={project.thumbnail}
									alt={project.title}
									loading="lazy"
									draggable="false"
									class="card-thumb"
								/>
								<div class="card-thumb-overlay" aria-hidden="true">
									<span class="card-hover-action">
										<ExternalLink size={16} />
										<span>Open link</span>
									</span>
								</div>
							</div>

							<div class="card-body">
								<div class="card-top-meta">
									<span class="card-client">
										{#if clientObj}
											<span class="mini-client-logo" aria-hidden="true">
												{#if clientObj.logoType === 'svg-mask'}
													<span
														class="masked-logo"
														style="-webkit-mask-image: url('{clientObj.logo}'); mask-image: url('{clientObj.logo}');"
													></span>
												{:else}
													<img src={clientObj.logo} alt="" draggable="false" />
												{/if}
											</span>
										{/if}
										<span>{project.clientName}</span>
									</span>
									{#if project.dateLabel}
										<span class="card-date">{project.dateLabel}</span>
									{/if}
								</div>

								<h3 class="card-title">{project.title}</h3>

								<p class="card-submeta">
									Publisher: {project.publisher}{#if project.statusNote}
										· {project.statusNote}{/if}
								</p>

								{#if project.stack && project.stack.length > 0}
									<p class="card-stack-line">{project.stack.join(' · ')}</p>
								{/if}
							</div>
						</a>
					{:else if project.screenshots && project.screenshots.length > 0}
						<button
							type="button"
							class="project-card glass-surface tactical-frame"
							onclick={() => {
								if (performance.now() - lastModalCloseTime < 400) return;
								activeModalProject = project;
							}}
							aria-label="Open {project.title} screenshot gallery ({project.screenshots
								.length} screenshots)"
						>
							<div class="card-thumb-wrap">
								<img
									src={project.thumbnail}
									alt={project.title}
									loading="lazy"
									draggable="false"
									class="card-thumb"
								/>
								<div class="card-thumb-overlay" aria-hidden="true">
									<span class="card-hover-action">
										<Layers size={16} />
										<span>View {project.screenshots.length} screenshots</span>
									</span>
								</div>
							</div>

							<div class="card-body">
								<div class="card-top-meta">
									<span class="card-client">
										{#if clientObj}
											<span class="mini-client-logo" aria-hidden="true">
												<span
													class="masked-logo"
													style="-webkit-mask-image: url('{clientObj.logo}'); mask-image: url('{clientObj.logo}');"
												></span>
											</span>
										{/if}
										<span>{project.clientName}</span>
									</span>
									{#if project.dateLabel}
										<span class="card-date">{project.dateLabel}</span>
									{/if}
								</div>

								<h3 class="card-title">{project.title}</h3>

								{#if project.description}
									<p class="card-desc">{project.description}</p>
								{/if}

								{#if project.stack && project.stack.length > 0}
									<p class="card-stack-line">{project.stack.join(' · ')}</p>
								{/if}
							</div>
						</button>
					{:else}
						<article class="project-card glass-surface tactical-frame">
							<div class="card-thumb-wrap">
								{#if project.clientId === 'confidential'}
									<div class="confidential-thumb">
										<span>Confidential</span>
									</div>
								{:else}
									<img
										src={project.thumbnail}
										alt="{project.title} system preview"
										loading="lazy"
										draggable="false"
										class="card-thumb"
									/>
								{/if}
							</div>

							<div class="card-body">
								<div class="card-top-meta">
									<span class="card-client">{project.clientName}</span>
									{#if project.role}
										<span class="card-date">{project.role}</span>
									{/if}
								</div>

								<h3 class="card-title">{project.title}</h3>

								{#if project.description}
									<p class="card-desc">{project.description}</p>
								{/if}

								{#if project.stack && project.stack.length > 0}
									<p class="card-stack-line">{project.stack.join(' · ')}</p>
								{/if}
							</div>
						</article>
					{/if}
				{/each}
			</div>

			{#if hasCarouselOverflow}
				<div
					class="carousel-slider-track {isDraggingSlider ? 'is-dragging' : ''}"
					bind:this={sliderTrackEl}
					role="slider"
					tabindex="0"
					aria-label="Scroll projects gallery"
					aria-valuemin={0}
					aria-valuemax={100}
					aria-valuenow={Math.round(carouselScrollRatio * 100)}
					onpointerdown={onSliderPointerDown}
					onpointermove={onSliderPointerMove}
					onpointerup={onSliderPointerUp}
					onpointercancel={onSliderPointerUp}
					onkeydown={onSliderKeyDown}
					onkeyup={onSliderKeyUp}
					onblur={onSliderBlur}
				>
					<div class="slider-rail">
						<div
							class="slider-thumb"
							style="width: {sliderThumbWidthPct}%; left: {sliderThumbLeftPct}%;"
						></div>
					</div>
				</div>
			{/if}
		</div>
	</section>

	<!-- ==================== SECTION 3: #expertise ==================== -->
	<section id="expertise" class="portfolio-section">
		<div class="section-header-row">
			<h2 class="section-title">Technical Expertise</h2>
		</div>

		<div class="expertise-matrix glass-surface tactical-frame">
			{#each EXPERTISE as domain (domain.id)}
				<article class="expertise-column" style="--domain-accent: {domain.accentColor};">
					<div class="expertise-col-head">
						<span class="domain-icon" aria-hidden="true">
							{#if domain.id === 'minecraft-bedrock'}
								<Blocks size={20} />
							{:else if domain.id === 'web'}
								<Globe size={20} />
							{:else}
								<Brain size={20} />
							{/if}
						</span>
						<h3 class="domain-title">{domain.title}</h3>
					</div>

					<ul class="domain-skill-list">
						{#each domain.items as skill (skill.name)}
							<li
								class="skill-row"
								style="--skill-accent: {skill.hoverColor ?? domain.accentColor};"
							>
								<span class="skill-name">{skill.name}</span>
								<span class="skill-detail {skill.isCode ? 'is-code' : ''}">{skill.detail}</span>
							</li>
						{/each}
					</ul>
				</article>
			{/each}
		</div>
	</section>

	<!-- ==================== SECTION 4: #connect ==================== -->
	<section id="connect" class="portfolio-section connect-section">
		<div class="connect-header">
			<h2 class="section-title">Let's talk</h2>
			<p class="connect-subtitle">
				Open for Minecraft Bedrock systems, full-stack web engineering, and AI integrations.
			</p>
		</div>

		<div class="connect-grid glass-surface tactical-frame">
			{#each SOCIAL_CHANNELS as ch (ch.id)}
				{#if ch.copyValue}
					{@const showDiscordUser = isDiscordHovered || isDiscordClicked || isDiscordCopied}
					<button
						type="button"
						class="channel-cell {isDiscordCopied ? 'is-copied' : ''}"
						aria-label="Copy {ch.label} username {ch.copyValue} to clipboard"
						onmouseenter={() => (isDiscordHovered = true)}
						onmouseleave={() => {
							isDiscordHovered = false;
							isDiscordClicked = false;
						}}
						onfocus={() => (isDiscordHovered = true)}
						onblur={() => {
							isDiscordHovered = false;
							isDiscordClicked = false;
						}}
						onclick={() => handleCopyDiscord(ch.copyValue!)}
					>
						<div class="channel-head">
							<span class="channel-title-group">
								<MessageSquare size={18} class="channel-icon" />
								<span class="channel-name">{ch.label}</span>
							</span>
							{#if isDiscordCopied}
								<Check size={16} class="channel-action-icon" />
							{:else}
								<Copy size={16} class="channel-action-icon" />
							{/if}
						</div>

						<span class="channel-handle {showDiscordUser ? 'is-username-visible' : ''}">
							{#if isDiscordCopied}
								Copied: {ch.copyValue}
							{:else if showDiscordUser}
								{ch.copyValue}
							{:else}
								{ch.handle}
							{/if}
						</span>
					</button>
				{:else}
					<a
						href={ch.href || undefined}
						download={ch.download ? '' : undefined}
						target={ch.href.startsWith('http') ? '_blank' : undefined}
						rel="external noreferrer noopener nofollow"
						class="channel-cell"
						aria-label={ch.label}
						onclick={(e) => {
							if (!ch.href) e.preventDefault();
						}}
					>
						<div class="channel-head">
							<span class="channel-title-group">
								{#if ch.id === 'email'}
									<Mail size={18} class="channel-icon" />
								{:else if ch.id === 'linkedin'}
									<Briefcase size={18} class="channel-icon" />
								{:else if ch.id === 'github'}
									<Terminal size={18} class="channel-icon" />
								{:else if ch.id === 'x'}
									<Globe size={18} class="channel-icon" />
								{:else if ch.id === 'resume'}
									<FileUser size={18} class="channel-icon" />
								{:else}
									<Play size={18} class="channel-icon" />
								{/if}
								<span class="channel-name">{ch.label}</span>
							</span>
							{#if ch.download}
								<Download size={16} class="channel-action-icon" />
							{:else}
								<ArrowUpRight size={16} class="channel-action-icon" />
							{/if}
						</div>

						<span class="channel-handle">{ch.handle}</span>
					</a>
				{/if}
			{/each}
		</div>
	</section>

	<!-- ==================== FOOTER ==================== -->
	<footer class="site-footer">
		<span class="footer-copy">
			{currentYear} Ashfaqur Rahman Chowdhury. All rights reserved.
		</span>
		<button type="button" class="footer-top-link" onclick={scrollToTop}>
			<span>Back to top</span>
			<ArrowUp size={15} />
		</button>
	</footer>
</main>

<!-- Multi-Screenshot Lightbox Modal -->
<ScreenshotModal project={activeModalProject} onClose={handleCloseModal} />

<style>
	/* --- 1. Fast-Paint Centered Loader & FLIP Docking --- */
	.initial-loader-screen {
		position: fixed;
		inset: 0;
		z-index: 500;
		background-color: var(--bg-base);
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 2rem;
		transition: background-color 0.54s var(--ease-out-expo);
	}

	.initial-loader-screen.is-docking {
		background-color: transparent;
		pointer-events: none;
	}

	.loader-logo-stage {
		transform: translate3d(0px, 0px, 0) scale(1);
		transform-origin: center center;
		will-change: transform;
		transition: transform 0.6s var(--ease-out-expo);
	}

	.loader-telemetry {
		width: 220px;
		display: flex;
		flex-direction: column;
		gap: 0.55rem;
		transition: opacity 0.22s ease;
	}

	.loader-telemetry.is-fading {
		opacity: 0;
	}

	.loader-bar-track {
		width: 100%;
		height: 2px;
		background: var(--border-subtle);
		border-radius: 0;
		overflow: hidden;
	}

	.loader-bar-fill {
		height: 100%;
		background: var(--accent);
		transition: width 0.2s ease-out;
	}

	.loader-status-row {
		display: flex;
		justify-content: space-between;
		font-family: var(--font-mono);
		font-size: var(--text-sm);
		font-variant-numeric: tabular-nums;
		color: var(--fg-muted);
	}

	/* --- 2. Edge-to-Edge Architectural Header --- */
	.site-header {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		z-index: 50;
		border-bottom: 1px solid transparent;
		background: transparent;
		transition:
			background-color 0.22s ease,
			border-color 0.22s ease,
			backdrop-filter 0.22s ease;
	}

	.site-header.is-scrolled {
		background: var(--bg-header-scrolled);
		backdrop-filter: blur(20px) saturate(140%);
		-webkit-backdrop-filter: blur(20px) saturate(140%);
		border-bottom-color: var(--border-subtle);
	}

	.header-inner {
		max-width: 1180px;
		margin: 0 auto;
		padding: 0.9rem 1.5rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1.5rem;
	}

	.brand-logo-btn {
		display: inline-flex;
		align-items: center;
		gap: 0.65rem;
		padding: 0.25rem 0.4rem 0.25rem 0.15rem;
		border: 1px solid transparent;
		border-radius: 0;
		background: transparent;
		color: var(--fg-primary);
		flex-shrink: 0;
		transition:
			opacity 0.18s ease,
			border-color 0.2s ease,
			background-color 0.2s ease;
	}

	.brand-logo-btn.is-awaiting-dock {
		opacity: 0;
	}

	.brand-logo-btn:hover {
		border-color: var(--border-subtle);
		background: var(--bg-chip);
	}

	.brand-name {
		font-family: var(--font-display);
		font-size: 1.2rem;
		font-weight: 700;
		letter-spacing: -0.02em;
		color: var(--fg-primary);
	}

	.logo-scroll-readout {
		font-family: var(--font-mono);
		font-size: var(--text-sm);
		font-weight: 500;
		color: var(--fg-muted);
		font-variant-numeric: tabular-nums;
		padding-left: 0.55rem;
		border-left: 1px solid var(--border-subtle);
	}

	.navbar-links {
		display: flex;
		align-items: center;
		gap: 0.25rem;
		min-width: 0;
	}

	.nav-link {
		position: relative;
		display: inline-flex;
		align-items: center;
		padding: 0.45rem 0.85rem;
		font-family: var(--font-sans);
		font-size: var(--text-sm);
		font-weight: 500;
		text-decoration: none;
		color: var(--fg-secondary);
		white-space: nowrap;
		border-radius: 0;
		transition:
			color 0.18s ease,
			background-color 0.18s ease;
	}

	.nav-link::after {
		content: '';
		position: absolute;
		left: 0.85rem;
		right: 0.85rem;
		bottom: 0;
		height: 2px;
		background: var(--accent);
		transform: scaleX(0);
		transform-origin: left center;
		transition: transform 0.22s var(--ease-out-expo);
	}

	.nav-link:hover {
		color: var(--fg-primary);
		background: var(--bg-chip);
	}

	.nav-link.is-active {
		color: var(--fg-primary);
		font-weight: 600;
	}

	.nav-link.is-active::after {
		transform: scaleX(1);
	}

	.theme-toggle-btn {
		display: inline-flex;
		align-items: center;
		gap: 0.48rem;
		padding: 0.45rem 0.85rem;
		border-radius: 0;
		border: 1px solid var(--border-subtle);
		background: var(--bg-chip);
		color: var(--fg-primary);
		font-family: var(--font-sans);
		font-size: var(--text-sm);
		font-weight: 500;
		flex-shrink: 0;
		transition:
			border-color 0.18s ease,
			background-color 0.18s ease,
			color 0.18s ease;
	}

	.theme-toggle-btn:hover {
		border-color: var(--accent);
		background: var(--accent-soft);
	}

	/* --- 3. Foreground Content Plane --- */
	.page-foreground-plane {
		position: relative;
		z-index: 10;
		max-width: 1180px;
		margin: 0 auto;
		padding: 0 1.5rem 2.5rem;
		display: flex;
		flex-direction: column;
		gap: 6.5rem;
		transition: opacity 0.36s ease;
	}

	.page-foreground-plane.is-preload-hidden {
		opacity: 0;
	}

	.portfolio-section {
		scroll-margin-top: 5.5rem;
	}

	/* --- Section 1: #intro (Open Monumental Hero) --- */
	.intro-section {
		min-height: clamp(540px, 78dvh, 760px);
		padding-top: clamp(6.5rem, 12vh, 9rem);
		padding-bottom: 1.5rem;
		display: flex;
		align-items: center;
	}

	.intro-stage {
		width: 100%;
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: 1.85rem;
	}

	.hero-title {
		font-size: clamp(3.25rem, 1.8rem + 5.2vw, 5.75rem);
		font-weight: 700;
		letter-spacing: -0.038em;
		line-height: 0.98;
		color: var(--fg-primary);
	}

	.hero-title:focus {
		outline: none;
	}

	.hero-name {
		color: var(--accent-text);
		border-bottom: 2px solid var(--accent-border);
		padding-bottom: 0.03em;
	}

	.hero-subtitle {
		font-size: var(--text-body);
		line-height: 1.65;
		color: var(--fg-secondary);
		max-width: 56ch;
	}

	/* Calm, Single-Line Architectural Timezone Strip */
	.timezone-strip {
		display: inline-flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.65rem 0.9rem;
		padding: 0.78rem 1.2rem;
		border-left: 2px solid var(--accent);
		font-size: var(--text-sm);
		line-height: 1.4;
		color: var(--fg-secondary);
	}

	.tz-segment {
		display: inline-flex;
		align-items: center;
		gap: 0.42rem;
		white-space: nowrap;
	}

	.tz-label {
		color: var(--fg-secondary);
	}

	.tz-clock {
		display: inline-flex;
		align-items: center;
		gap: 0.35rem;
	}

	.tz-celestial {
		display: inline-flex;
		align-items: center;
		color: var(--accent-text);
	}

	.tz-time {
		font-family: var(--font-mono);
		font-weight: 600;
		color: var(--fg-primary);
		font-variant-numeric: tabular-nums;
	}

	.tz-separator {
		color: var(--fg-muted);
	}

	.tz-offset {
		font-family: var(--font-mono);
		font-weight: 500;
		color: var(--fg-muted);
		font-variant-numeric: tabular-nums;
	}

	.intro-cta-row {
		padding-top: 0.35rem;
	}

	.btn-primary {
		display: inline-flex;
		align-items: center;
		gap: 0.55rem;
		padding: 0.82rem 1.4rem;
		border-radius: 0;
		background: var(--bg-glass);
		border: 1px solid var(--border-strong);
		color: var(--fg-primary);
		font-family: var(--font-display);
		font-size: var(--text-body);
		font-weight: 600;
		text-decoration: none;
		transition:
			transform 0.18s var(--ease-out-expo),
			background-color 0.18s ease,
			border-color 0.18s ease,
			color 0.18s ease;
	}

	.btn-primary:hover {
		transform: translateY(-2px);
		background: var(--accent-soft);
		border-color: var(--accent);
		color: var(--fg-primary);
	}

	/* --- Section Headers --- */
	.section-header-row {
		margin-bottom: 1.75rem;
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		justify-content: space-between;
		gap: 0.75rem 1.5rem;
	}

	.section-title {
		font-size: var(--text-heading);
		font-weight: 700;
		letter-spacing: -0.028em;
		line-height: 1.1;
		color: var(--fg-primary);
	}

	.section-summary {
		display: inline-flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 0.55rem;
		font-size: var(--text-sm);
		font-variant-numeric: tabular-nums;
		color: var(--fg-secondary);
	}

	.summary-dot {
		color: var(--fg-muted);
	}

	/* --- Connected Square Segmented Client Filter Strip --- */
	.client-filter-strip {
		display: flex;
		flex-wrap: wrap;
		align-items: stretch;
		margin-bottom: 1.5rem;
		padding: 0;
		gap: 0;
		overflow: hidden;
	}

	.filter-segment {
		position: relative;
		flex: 1 1 auto;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
		padding: 0.74rem 1rem;
		border: none;
		border-right: 1px solid var(--border-hairline);
		border-bottom: 1px solid var(--border-hairline);
		margin-right: -1px;
		margin-bottom: -1px;
		border-radius: 0;
		background: transparent;
		color: var(--fg-secondary);
		font-family: var(--font-sans);
		font-size: var(--text-sm);
		font-weight: 500;
		text-align: left;
		transition:
			background-color 0.18s ease,
			color 0.18s ease;
	}

	.filter-segment::after {
		content: '';
		position: absolute;
		left: 0;
		right: 0;
		bottom: 0;
		height: 2px;
		background: var(--accent);
		transform: scaleX(0);
		transform-origin: left center;
		transition: transform 0.2s var(--ease-out-expo);
	}

	.filter-segment:hover {
		background: var(--bg-chip-hover);
		color: var(--fg-primary);
	}

	.filter-segment.is-active {
		background: var(--accent-soft);
		color: var(--fg-primary);
		font-weight: 600;
	}

	.filter-segment.is-active::after {
		transform: scaleX(1);
	}

	.segment-logo {
		width: 16px;
		height: 16px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.segment-logo img {
		width: 100%;
		height: 100%;
		object-fit: contain;
	}

	:global(.segment-icon) {
		flex-shrink: 0;
		color: var(--fg-muted);
	}

	.filter-segment.is-active :global(.segment-icon) {
		color: var(--accent-text);
	}

	.masked-logo {
		display: inline-block;
		width: 100%;
		height: 100%;
		background-color: currentColor;
		-webkit-mask-size: contain;
		mask-size: contain;
		-webkit-mask-repeat: no-repeat;
		mask-repeat: no-repeat;
		-webkit-mask-position: center;
		mask-position: center;
	}

	.segment-count {
		font-family: var(--font-mono);
		font-size: var(--text-sm);
		font-variant-numeric: tabular-nums;
		color: var(--fg-muted);
	}

	.segment-label-mobile {
		display: none;
	}

	.filter-segment.is-active .segment-count {
		color: var(--accent-text);
	}

	/* --- Projects Carousel Gallery & Square Slider --- */
	.projects-gallery-shell {
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
	}

	.projects-carousel-viewport {
		position: relative;
		display: flex;
		align-items: stretch;
		gap: 1.25rem;
		overflow-x: auto;
		padding: 0.25rem 0 0.4rem;
		user-select: none;
		touch-action: pan-y;
		scrollbar-width: none;
		-ms-overflow-style: none;
	}

	.projects-carousel-viewport::-webkit-scrollbar {
		display: none;
	}

	.project-card {
		flex: 0 0 calc((100% - 2.5rem) / 3);
		min-width: 0;
		display: flex;
		flex-direction: column;
		border-radius: 0;
		overflow: hidden;
		text-decoration: none;
		color: var(--fg-primary);
		text-align: left;
		padding: 0;
		font: inherit;
		transition:
			transform 0.22s var(--ease-out-expo),
			border-color 0.2s ease,
			background-color 0.2s ease;
	}

	@media (max-width: 960px) {
		.project-card {
			flex: 0 0 calc((100% - 1.25rem) / 2);
		}
	}

	@media (max-width: 640px) {
		.project-card {
			flex: 0 0 100%;
		}
	}

	.projects-carousel-viewport:not(.is-dragging) .project-card:hover {
		transform: translateY(-3px);
		border-color: var(--accent-border);
		background: var(--bg-glass-hover);
	}

	.carousel-slider-track {
		position: relative;
		width: 100%;
		padding: 0.65rem 0;
		user-select: none;
		touch-action: none;
		outline: none;
	}

	.slider-rail {
		position: relative;
		width: 100%;
		height: 2px;
		border-radius: 0;
		background: var(--border-subtle);
		overflow: visible;
		transition:
			height 0.18s ease,
			background-color 0.18s ease;
	}

	.carousel-slider-track:hover .slider-rail,
	.carousel-slider-track.is-dragging .slider-rail,
	.carousel-slider-track:focus-visible .slider-rail {
		height: 4px;
		background: var(--border-strong);
	}

	.slider-thumb {
		position: absolute;
		top: 50%;
		transform: translateY(-50%);
		height: 100%;
		border-radius: 0;
		background: var(--accent);
		transition: background-color 0.18s ease;
	}

	.card-thumb-wrap {
		position: relative;
		width: 100%;
		aspect-ratio: 16 / 9;
		background: var(--bg-surface);
		overflow: hidden;
		border-bottom: 1px solid var(--border-hairline);
	}

	.card-thumb {
		width: 100%;
		height: 100%;
		object-fit: cover;
		display: block;
		pointer-events: none;
		transition: transform 0.38s var(--ease-out-expo);
	}

	.projects-carousel-viewport:not(.is-dragging) .project-card:hover .card-thumb {
		transform: scale(1.035);
	}

	.card-thumb-overlay {
		position: absolute;
		inset: 0;
		background: oklch(10% 0.005 285.823 / 0.56);
		backdrop-filter: blur(2px);
		-webkit-backdrop-filter: blur(2px);
		display: flex;
		align-items: center;
		justify-content: center;
		opacity: 0;
		transition: opacity 0.2s ease;
	}

	.projects-carousel-viewport:not(.is-dragging) .project-card:hover .card-thumb-overlay,
	.project-card:focus-visible .card-thumb-overlay {
		opacity: 1;
	}

	.card-hover-action {
		display: inline-flex;
		align-items: center;
		gap: 0.45rem;
		padding: 0.52rem 0.95rem;
		border-radius: 0;
		background: var(--accent);
		color: var(--accent-ink);
		font-family: var(--font-display);
		font-size: var(--text-sm);
		font-weight: 700;
		transform: translateY(4px);
		transition: transform 0.2s var(--ease-out-expo);
	}

	.projects-carousel-viewport:not(.is-dragging) .project-card:hover .card-hover-action,
	.project-card:focus-visible .card-hover-action {
		transform: translateY(0);
	}

	.confidential-thumb {
		position: absolute;
		inset: 0;
		display: grid;
		place-items: center;
		background:
			linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
			linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px), var(--bg-surface);
		background-size: 28px 28px;
		color: var(--fg-secondary);
		font-family: var(--font-display);
		font-size: var(--text-body);
		font-weight: 600;
		letter-spacing: 0.02em;
	}

	.card-body {
		padding: 1.15rem 1.25rem 1.25rem;
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
		flex: 1;
	}

	.card-top-meta {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
		font-size: var(--text-sm);
		color: var(--fg-secondary);
	}

	.card-client {
		display: inline-flex;
		align-items: center;
		gap: 0.42rem;
		font-weight: 500;
		min-width: 0;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.mini-client-logo {
		width: 15px;
		height: 15px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		flex-shrink: 0;
	}

	.mini-client-logo img {
		width: 100%;
		height: 100%;
		object-fit: contain;
	}

	.card-date {
		font-family: var(--font-mono);
		font-size: var(--text-sm);
		font-variant-numeric: tabular-nums;
		color: var(--fg-muted);
		white-space: nowrap;
		flex-shrink: 0;
	}

	.card-title {
		font-size: var(--text-body);
		font-weight: 700;
		color: var(--fg-primary);
		line-height: 1.3;
	}

	.card-submeta,
	.card-desc {
		font-size: var(--text-sm);
		line-height: 1.5;
		color: var(--fg-secondary);
	}

	.card-stack-line {
		margin-top: auto;
		padding-top: 0.75rem;
		border-top: 1px solid var(--border-hairline);
		font-size: var(--text-sm);
		line-height: 1.45;
		color: var(--fg-muted);
	}

	/* --- Section 3: #expertise (Unified Architectural Hairline Matrix) --- */
	.expertise-matrix {
		display: grid;
		grid-template-columns: repeat(3, minmax(0, 1fr));
	}

	.expertise-column {
		padding: 1.65rem 1.75rem 1.75rem;
		display: flex;
		flex-direction: column;
		gap: 1.25rem;
		border-right: 1px solid var(--border-hairline);
	}

	.expertise-column:last-child {
		border-right: none;
	}

	.expertise-col-head {
		display: flex;
		align-items: center;
		gap: 0.65rem;
	}

	.domain-icon {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		color: var(--domain-accent, var(--accent-text));
		flex-shrink: 0;
	}

	.domain-title {
		font-size: var(--text-body);
		font-weight: 700;
		letter-spacing: -0.01em;
		color: var(--fg-primary);
	}

	.domain-skill-list {
		list-style: none;
		padding: 0;
		margin: 0;
		display: flex;
		flex-direction: column;
	}

	.skill-row {
		position: relative;
		display: flex;
		flex-wrap: wrap;
		align-items: baseline;
		justify-content: space-between;
		gap: 0.25rem 0.75rem;
		padding: 0.72rem 0;
		border-top: 1px solid var(--border-hairline);
		transition: padding-left 0.18s var(--ease-out-expo);
	}

	.skill-row::before {
		content: '';
		position: absolute;
		left: 0;
		top: 0.65rem;
		bottom: 0.65rem;
		width: 2px;
		background: var(--skill-accent, var(--accent-text));
		opacity: 0;
		transform: scaleY(0.4);
		transition:
			opacity 0.18s ease,
			transform 0.18s var(--ease-out-expo);
	}

	.skill-row:hover {
		padding-left: 0.65rem;
	}

	.skill-row:hover::before {
		opacity: 1;
		transform: scaleY(1);
	}

	.skill-name {
		font-size: var(--text-body);
		font-weight: 500;
		color: var(--fg-primary);
		transition: color 0.18s ease;
	}

	.skill-row:hover .skill-name {
		color: var(--skill-accent, var(--accent-text));
	}

	.skill-detail {
		font-size: var(--text-sm);
		color: var(--fg-muted);
	}

	.skill-detail.is-code {
		font-family: var(--font-mono);
	}

	/* --- Section 4: #connect (Open Header + Architectural Channel Grid) --- */
	.connect-section {
		display: flex;
		flex-direction: column;
		gap: 1.75rem;
	}

	.connect-header {
		display: flex;
		flex-direction: column;
		gap: 0.6rem;
	}

	.connect-subtitle {
		font-size: var(--text-body);
		color: var(--fg-secondary);
		max-width: 56ch;
	}

	.connect-grid {
		display: grid;
		grid-template-columns: repeat(4, minmax(0, 1fr));
		gap: 1px;
		background: var(--border-subtle);
		border: 1px solid var(--border-subtle);
		box-shadow: var(--shadow-glass);
	}

	.channel-cell:first-child {
		grid-column: span 2;
	}

	.channel-cell {
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		gap: 0.65rem;
		padding: 1.25rem 1.35rem;
		border: none;
		border-radius: 0;
		background: var(--bg-glass);
		text-decoration: none;
		text-align: left;
		font: inherit;
		color: var(--fg-primary);
		transition:
			background-color 0.18s ease,
			color 0.18s ease;
	}

	.channel-cell:hover,
	.channel-cell.is-copied {
		background: var(--bg-glass-hover);
	}

	.channel-head {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.75rem;
	}

	.channel-title-group {
		display: inline-flex;
		align-items: center;
		gap: 0.6rem;
	}

	:global(.channel-icon) {
		color: var(--fg-secondary);
		flex-shrink: 0;
		transition: color 0.18s ease;
	}

	.channel-cell:hover :global(.channel-icon),
	.channel-cell.is-copied :global(.channel-icon) {
		color: var(--accent-text);
	}

	.channel-name {
		font-family: var(--font-display);
		font-size: var(--text-body);
		font-weight: 600;
		color: var(--fg-primary);
	}

	:global(.channel-action-icon) {
		color: var(--fg-muted);
		flex-shrink: 0;
		transition:
			color 0.18s ease,
			transform 0.18s var(--ease-out-expo);
	}

	.channel-cell:hover :global(.channel-action-icon),
	.channel-cell.is-copied :global(.channel-action-icon) {
		color: var(--accent-text);
		transform: translate(2px, -2px);
	}

	.channel-handle {
		font-size: var(--text-sm);
		color: var(--fg-muted);
		transition: color 0.18s ease;
	}

	.channel-handle.is-username-visible {
		font-family: var(--font-mono);
		color: var(--accent-text);
		font-weight: 500;
	}

	/* --- Footer --- */
	.site-footer {
		padding-top: 1.75rem;
		border-top: 1px solid var(--border-subtle);
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
		font-size: var(--text-sm);
		color: var(--fg-muted);
	}

	.footer-top-link {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		padding: 0.45rem 0.8rem;
		border-radius: 0;
		border: 1px solid var(--border-subtle);
		background: transparent;
		color: var(--fg-primary);
		font-family: var(--font-sans);
		font-size: var(--text-sm);
		font-weight: 500;
		transition:
			border-color 0.18s ease,
			background-color 0.18s ease;
	}

	.footer-top-link:hover {
		border-color: var(--accent);
		background: var(--accent-soft);
	}

	/* --- Responsive Layout --- */
	@media (max-width: 960px) {
		.expertise-matrix {
			grid-template-columns: 1fr;
		}

		.expertise-column {
			border-right: none;
			border-bottom: 1px solid var(--border-hairline);
		}

		.expertise-column:last-child {
			border-bottom: none;
		}

		.connect-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
		}

		.channel-cell:first-child {
			grid-column: span 2;
		}
	}

	@media (max-width: 640px) {
		.header-inner {
			padding: 0.65rem 0.9rem;
			gap: 0.5rem;
		}

		.brand-name,
		.logo-scroll-readout {
			display: none;
		}

		.brand-logo-btn {
			padding: 0.15rem;
		}

		.brand-logo-btn :global(.logo-wrapper) {
			width: 30px !important;
			height: 30px !important;
		}

		.navbar-links {
			gap: 0.1rem;
		}

		.nav-link {
			padding: 0.35rem 0.48rem;
			font-size: 0.8125rem;
		}

		.nav-link::after {
			left: 0.48rem;
			right: 0.48rem;
		}

		.theme-toggle-btn {
			padding: 0.42rem;
		}

		.theme-label {
			display: none;
		}

		.page-foreground-plane {
			padding: 0 1rem 2rem;
			gap: 4.5rem;
		}

		.intro-section {
			min-height: auto;
			padding-top: 6rem;
			padding-bottom: 0.5rem;
		}

		.intro-stage {
			gap: 1.35rem;
		}

		.timezone-strip {
			width: 100%;
			padding: 0.75rem 0.95rem;
			gap: 0.4rem 0.65rem;
		}

		.client-filter-strip {
			display: grid;
			grid-template-columns: auto repeat(5, minmax(0, 1fr));
		}

		.filter-segment {
			padding: 0.68rem 0.45rem;
			justify-content: center;
			gap: 0.35rem;
		}

		.segment-label-desktop,
		.segment-label-text {
			display: none;
		}

		.segment-label-mobile {
			display: inline;
		}

		.segment-count {
			margin-left: 0;
		}

		.expertise-column {
			padding: 1.25rem 1.15rem;
		}

		.connect-grid {
			grid-template-columns: 1fr;
		}

		.channel-cell:first-child {
			grid-column: span 1;
		}

		.site-footer {
			padding-top: 1.35rem;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.btn-primary,
		.project-card,
		.card-thumb,
		.card-hover-action,
		.skill-row,
		.nav-link::after,
		.filter-segment::after {
			transition: none;
		}
	}
</style>
