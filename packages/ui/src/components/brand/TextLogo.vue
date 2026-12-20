<template>
	<svg
		xmlns="http://www.w3.org/2000/svg"
		viewBox="0 0 3307 593"
		:class="{ animate }"
		role="img"
		aria-label="MJLRinth"
	>
		<text
			x="0"
			y="470"
			font-family="Inter, DejaVu Sans, Verdana, sans-serif"
			font-weight="800"
			font-size="520"
			fill="currentColor"
		>
			MJL<tspan fill="var(--color-brand)">Rinth</tspan>
		</text>
	</svg>
</template>

<script setup lang="ts">
defineProps<{
	animate?: boolean
}>()
</script>
