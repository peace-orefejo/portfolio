<script lang="ts">
	type Variant = 'ribbon' | 'letters' | 'billboard' | 'logo' | 'stitched';

	type Props = {
		message?: string;
		linkText?: string;
		href: string;
		variant?: Variant;
		/** false = hover in place (used on the style preview page). */
		fly?: boolean;
	};

	let {
		message = 'I just wrote a new article about compliant crawling,',
		linkText = 'read it',
		href,
		variant = 'ribbon',
		fly = true
	}: Props = $props();

	// How far in from the banner's top/bottom edge the ropes attach.
	const inset = $derived(variant === 'letters' || variant === 'logo' ? 3 : variant === 'stitched' ? 5 : 2);

	const msgChars = $derived([...message.toUpperCase()]);
	const linkChars = $derived([...linkText.toUpperCase()]);

	const puffs = Array.from({ length: 14 }, (_, i) => i);
</script>

<!-- A little plane tows a banner across the top of the page, left to right, puffing smoke.
     Hovering or focusing the link pauses it so it can be clicked.
     Plane: "Small airplane" from Microsoft Fluent Emoji (MIT licence). -->
<div class="sky">
	<div class="flight" class:parked={!fly} style="--inset:{inset}px">
		<div class="banner">
			<!-- Ropes run from the banner's top and bottom edges to the plane's tail. -->
			<svg class="ropes" aria-hidden="true">
				<line x1="0" y1="0" x2="100%" y2="50%" />
				<line x1="0" y1="100%" x2="100%" y2="50%" />
			</svg>
			{#if variant === 'letters' || variant === 'logo'}
				<!-- Classic beach banner: one letter per panel, strung together. -->
				<span class="letters" class:with-logo={variant === 'logo'}>
					{#if variant === 'logo'}
						<span class="logo-board" aria-hidden="true"><em>new</em><b>post</b></span>
					{/if}
					<span class="sr">{message}</span>
					{#each msgChars as ch, i}
						<span class="cell" class:space={ch === ' '} style="--d:{i}" aria-hidden="true">{ch}</span>
					{/each}
					<span class="cell space" aria-hidden="true"></span>
					<a {href} class="cell-link">
						<span class="sr">{linkText}</span>
						{#each linkChars as ch, j}
							<span class="cell inv" class:space={ch === ' '} style="--d:{msgChars.length + 1 + j}" aria-hidden="true">{ch}</span>
						{/each}
					</a>
				</span>
			{:else if variant === 'billboard'}
				<span class="board">{message} <a {href}>{linkText}</a></span>
			{:else if variant === 'stitched'}
				<span class="stitched">{message} <a {href}>{linkText} →</a></span>
			{:else}
				<span class="cloth">{message} <a {href}>{linkText} →</a></span>
			{/if}
		</div>

		<div class="craft" aria-hidden="true">
			<div class="smoke">
				{#each puffs as i (i)}
					<span style="--i:{i}"></span>
				{/each}
			</div>
			<img class="plane" src="/plane.png" alt="" width="60" height="60" draggable="false" />
		</div>
	</div>
</div>

<style>
	.sky {
		position: absolute;
		top: 0;
		left: 0;
		width: 100%;
		height: 108px;
		overflow: hidden;
		pointer-events: none;
		z-index: 10;
	}

	.flight {
		/* gap between banner and plane, and where the tail sits inside the plane box */
		--gap: 44px;
		--tail-x: 5px;
		position: absolute;
		top: 34px;
		left: 0;
		display: flex;
		align-items: center;
		white-space: nowrap;
		pointer-events: auto;
		animation:
			fly 28s linear infinite,
			bob 3.6s ease-in-out infinite;
		will-change: translate, transform;
	}

	.flight:hover,
	.flight:focus-within,
	.flight:hover *,
	.flight:focus-within * {
		animation-play-state: paused;
	}

	/* ---------- banner ---------- */

	.banner {
		position: relative;
		z-index: 2; /* smoke drifts behind the banner */
		transform-origin: right center;
		animation: flutter 1.6s ease-in-out infinite;
		filter: drop-shadow(0 3px 6px rgba(0, 0, 0, 0.08));
	}

	.cloth {
		display: block;
		padding: 9px 22px 9px 30px;
		/* Notched tail on the trailing edge, like a real tow banner. */
		clip-path: polygon(0 0, 100% 0, 100% 100%, 0 100%, 12px 50%);
		background:
			/* soft fabric folds */
			repeating-linear-gradient(
				90deg,
				rgba(0, 0, 0, 0.035) 0 1px,
				transparent 1px 38px
			),
			/* moving sheen */
			linear-gradient(
				100deg,
				transparent 30%,
				rgba(255, 255, 255, 0.55) 45%,
				transparent 60%
			) 0 0 / 250% 100%,
			var(--color-surface-alt);
		border-top: 2px solid var(--color-primary);
		border-bottom: 2px solid var(--color-primary);
		font-family: var(--font-display);
		font-style: italic;
		font-size: 19px;
		line-height: 1.2;
		color: var(--color-text);
		animation: sheen 4s ease-in-out infinite;
	}

	.cloth a {
		color: var(--color-primary);
		font-style: normal;
		font-family: var(--font-serif);
		font-size: 16px;
		text-decoration: underline;
		text-decoration-thickness: 1px;
		text-underline-offset: 3px;
		margin-left: 2px;
	}

	.cloth a:hover,
	.cloth a:focus-visible {
		color: var(--color-primary-hover);
	}

	.parked {
		left: 24px;
		animation: bob 3.6s ease-in-out infinite;
	}

	.sr {
		position: absolute;
		width: 1px;
		height: 1px;
		overflow: hidden;
		clip: rect(0 0 0 0);
		white-space: nowrap;
	}

	/* ---------- letters: classic beach letter banner ---------- */

	.letters {
		position: relative;
		display: flex;
		align-items: center;
		gap: 2px;
		padding: 0 6px 0 4px;
	}

	.cell {
		position: relative;
		z-index: 1;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 16px;
		height: 28px;
		background:
			radial-gradient(circle, rgba(0, 0, 0, 0.05) 0.6px, transparent 0.8px) 0 0 / 4px 4px,
			#fff;
		color: #d22f3c;
		font-family: 'Arial Black', 'Helvetica Neue', Arial, sans-serif;
		font-weight: 900;
		font-size: 15px;
		line-height: 1;
		animation: wave 1.3s ease-in-out infinite;
		animation-delay: calc(var(--d) * -0.07s);
	}

	.cell.space {
		width: 7px;
		background: transparent;
	}

	.cell-link {
		display: flex;
		gap: 2px;
		text-decoration: none;
	}

	.cell.inv {
		background: var(--color-primary);
		color: #fff;
	}

	.cell-link:hover .cell.inv,
	.cell-link:focus-visible .cell.inv {
		background: var(--color-primary-hover);
	}

	.cell-link:focus-visible {
		outline: 2px solid var(--color-primary);
		outline-offset: 3px;
	}

	:global(html.dark) .cell:not(.space):not(.inv) {
		background:
			radial-gradient(circle, rgba(0, 0, 0, 0.06) 0.6px, transparent 0.8px) 0 0 / 4px 4px,
			#f3f1ec;
	}

	/* ---------- logo board: printed panel leading the letters ---------- */

	.logo-board {
		position: relative;
		z-index: 1;
		display: inline-flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		height: 38px;
		padding: 0 10px;
		margin-right: 6px;
		background: linear-gradient(135deg, var(--color-primary), #e07a5f);
		color: #fff;
		line-height: 1;
		box-shadow: inset 0 0 0 2px rgba(255, 255, 255, 0.35);
		animation: wave 1.3s ease-in-out infinite;
	}

	.logo-board em {
		font-family: var(--font-display);
		font-size: 14px;
	}

	.logo-board b {
		font-family: 'Arial Black', 'Helvetica Neue', Arial, sans-serif;
		font-size: 15px;
		letter-spacing: 0.06em;
		text-transform: uppercase;
	}

	/* ---------- billboard: one big printed nylon sheet ---------- */

	.board {
		display: block;
		padding: 12px 20px 12px 18px;
		background:
			/* folds in the nylon, rippling back from the tow pole */
			repeating-linear-gradient(
				90deg,
				rgba(255, 255, 255, 0.1) 0 18px,
				rgba(0, 0, 0, 0.08) 30px,
				rgba(255, 255, 255, 0.1) 48px
			) 0 0 / 96px 100%,
			linear-gradient(90deg, #a93a58, var(--color-primary) 30%, #e0607e);
		border-right: 4px solid #3b2a2f; /* tow pole */
		border-left: 3px solid #3b2a2f; /* weighted tail pole */
		color: #fff;
		font-family: var(--font-display);
		font-size: 22px;
		line-height: 1.1;
		letter-spacing: 0.01em;
		text-shadow: 0 1px 0 rgba(0, 0, 0, 0.15);
		animation: ripple 1.2s linear infinite;
	}

	.board a {
		display: inline-block;
		margin-left: 6px;
		padding: 3px 12px 4px;
		border-radius: 999px;
		background: #fff;
		color: var(--color-primary-hover);
		font-family: var(--font-serif);
		font-size: 15px;
		text-decoration: none;
		text-shadow: none;
		vertical-align: 2px;
	}

	.board a:hover,
	.board a:focus-visible {
		background: #ffe8ee;
	}

	/* ---------- stitched: soft vintage pennant ---------- */

	.stitched {
		display: block;
		padding: 10px 22px;
		background:
			repeating-linear-gradient(45deg, rgba(0, 0, 0, 0.018) 0 2px, transparent 2px 6px),
			#fbf3e6;
		border-radius: 3px;
		outline: 1.5px dashed var(--color-primary);
		outline-offset: -6px;
		box-shadow:
			inset 0 0 0 1px rgba(0, 0, 0, 0.06),
			0 0 0 3px #fbf3e6;
		color: #3d2a24;
		font-family: var(--font-display);
		font-style: italic;
		font-size: 19px;
		line-height: 1.2;
		animation: flutter 1.6s ease-in-out infinite;
	}

	.stitched a {
		color: #c8486a; /* fixed: the cream cloth is light in both themes */
		text-underline-offset: 3px;
		text-decoration-thickness: 1px;
	}

	:global(html.dark) .stitched {
		background:
			repeating-linear-gradient(45deg, rgba(0, 0, 0, 0.03) 0 2px, transparent 2px 6px),
			#efe4d2;
		box-shadow:
			inset 0 0 0 1px rgba(0, 0, 0, 0.06),
			0 0 0 3px #efe4d2;
	}

	/* ---------- tow ropes ---------- */

	.ropes {
		--tuck-in: 18px; /* how far the ropes reach back under the last tile */
		--tuck-out: 14px; /* how far they reach forward under the plane */
		position: absolute;
		z-index: 0;
		left: calc(100% - var(--tuck-in));
		top: var(--inset);
		width: calc(var(--tuck-in) + var(--gap) + var(--tail-x) + var(--tuck-out));
		height: calc(100% - 2 * var(--inset));
		overflow: visible;
		pointer-events: none;
	}

	/* everything in the banner sits on top of the ropes */
	.banner > :global(:not(.ropes)) {
		position: relative;
		z-index: 1;
	}

	.ropes line {
		stroke: var(--color-muted);
		stroke-width: 1;
		opacity: 0.75;
	}

	/* ---------- plane + smoke ---------- */

	.craft {
		position: relative;
		flex: none;
		width: 60px;
		height: 60px;
		margin-left: var(--gap);
	}

	.plane {
		position: relative;
		z-index: 3; /* above the banner's ropes */
		display: block;
		width: 60px;
		height: 60px;
		/* The emoji points up-right; tilt it so the nose leads, slightly climbing. */
		transform: rotate(44deg);
		animation: tilt 3.6s ease-in-out infinite;
		user-select: none;
	}

	.smoke {
		position: absolute;
		z-index: 0;
		left: 6px;
		top: 30px;
		width: 0;
		height: 0;
	}

	.smoke span {
		position: absolute;
		left: 0;
		top: 0;
		width: 18px;
		height: 18px;
		margin: -9px 0 0 -9px;
		border-radius: 50%;
		background: color-mix(in srgb, var(--color-muted) 45%, var(--color-surface));
		filter: blur(3px);
		opacity: 0;
		animation: puff 2.8s ease-out infinite;
		animation-delay: calc(var(--i) * -0.2s);
	}

	/* ---------- keyframes ---------- */

	/* Start fully off the left edge, end fully off the right edge, then wait a beat. */
	@keyframes fly {
		0% {
			translate: -100% 0;
		}
		85% {
			translate: 100vw 0;
		}
		100% {
			translate: 100vw 0;
		}
	}

	@keyframes bob {
		0%,
		100% {
			transform: translateY(0);
		}
		50% {
			transform: translateY(-5px);
		}
	}

	@keyframes tilt {
		0%,
		100% {
			transform: rotate(43deg);
		}
		50% {
			transform: rotate(46deg);
		}
	}

	@keyframes flutter {
		0%,
		100% {
			transform: skewY(0deg) translateY(0);
		}
		50% {
			transform: skewY(-1.4deg) translateY(1px);
		}
	}

	@keyframes sheen {
		0% {
			background-position: 0 0, 120% 0, 0 0;
		}
		100% {
			background-position: 0 0, -120% 0, 0 0;
		}
	}

	@keyframes wave {
		0%,
		100% {
			transform: translateY(0) rotate(0deg);
		}
		50% {
			transform: translateY(-2.5px) rotate(-1.5deg);
		}
	}

	@keyframes ripple {
		from {
			background-position: 0 0, 0 0;
		}
		to {
			background-position: -96px 0, 0 0;
		}
	}

	/* Smoke leaves the tail, swells, drifts back and up, and fades out. */
	@keyframes puff {
		0% {
			opacity: 0;
			transform: translate(0, 0) scale(0.35);
		}
		10% {
			opacity: 0.75;
		}
		60% {
			opacity: 0.35;
		}
		100% {
			opacity: 0;
			transform: translate(-220px, -26px) scale(3);
		}
	}

	:global(html.dark) .cloth {
		background:
			repeating-linear-gradient(90deg, rgba(255, 255, 255, 0.03) 0 1px, transparent 1px 38px),
			linear-gradient(100deg, transparent 30%, rgba(255, 255, 255, 0.07) 45%, transparent 60%) 0 0 / 250% 100%,
			var(--color-surface-alt);
	}

	@media (max-width: 767px) {
		.sky {
			top: 0;
			height: 58px;
		}

		.flight {
			top: 8px;
			animation-duration: 20s, 3.6s;
		}

		.cloth {
			font-size: 15px;
			padding: 5px 14px 5px 22px;
		}

		.cloth a {
			font-size: 13px;
		}

		.craft,
		.plane {
			width: 42px;
			height: 42px;
		}

		.flight {
			--gap: 30px;
			--tail-x: 3.5px;
		}

		.smoke {
			left: 4px;
			top: 21px;
		}

		.cell {
			width: 13px;
			height: 23px;
			font-size: 12px;
		}

		.cell.space {
			width: 5px;
		}
	}

	/* No flying for people who prefer less motion: the banner just sits at the top. */
	@media (prefers-reduced-motion: reduce) {
		.flight,
		.banner,
		.cloth,
		.plane,
		.cell,
		.logo-board,
		.board,
		.stitched {
			animation: none;
		}

		.smoke {
			display: none;
		}

		.flight {
			left: 50%;
			translate: -50% 0;
		}
	}
</style>
