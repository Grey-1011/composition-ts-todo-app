<script setup lang="ts">
	import type { TaskFilter } from "../types";

	const emits = defineEmits<{
		setFilter: [filter: TaskFilter];
	}>();

	const props = defineProps<{
		filter: TaskFilter;
		currentFilter: TaskFilter;
	}>();
</script>

<template>
	<button
		:class="{ contrast: props.currentFilter === props.filter }"
		@click="emits('setFilter', props.filter)"
	>
		{{ props.filter }}
	</button>
</template>

<style scoped>
	button {
		text-transform: capitalize;
	}
</style>
