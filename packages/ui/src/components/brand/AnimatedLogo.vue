<template>
	<div>
		<svg class="rotate outer" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
			<circle
				cx="50"
				cy="50"
				r="46"
				fill="none"
				stroke="var(--color-brand)"
				stroke-width="4"
				stroke-dasharray="40 22"
				stroke-linecap="round"
			/>
		</svg>
		<svg class="rotate inner" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
			<circle
				cx="50"
				cy="50"
				r="36"
				fill="none"
				stroke="var(--color-brand)"
				stroke-width="3"
				stroke-dasharray="26 18"
				stroke-linecap="round"
				opacity="0.6"
			/>
		</svg>
		<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
			<text
				x="50"
				y="60"
				text-anchor="middle"
				font-family="Inter, DejaVu Sans, Verdana, sans-serif"
				font-weight="800"
				font-size="28"
				fill="var(--color-brand)"
			>
				MJL
			</text>
		</svg>
	</div>
</template>

<style scoped>
div {
	height: 5rem;

	svg {
		width: 5rem;
		height: 5rem;
		position: absolute;
		&.rotate {
			animation: rotate 4s infinite linear;
			&.inner {
				animation: rotate 6s infinite linear reverse;
			}
		}
	}
}

@keyframes rotate {
	0% {
		transform: rotate(0);
	}
	100% {
		transform: rotate(360deg);
	}
}
</style>
