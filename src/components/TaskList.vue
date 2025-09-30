<script setup lang="ts">
	import type { Task } from "../types";

	const { tasks } = defineProps<{
		tasks: Task[];
	}>();
	// const { tasks } = defineProps(["tasks"])
	console.log(tasks);

	const emits = defineEmits<{
		toggleDone: [id: string];
		removeTask: [id: string];
	}>();
</script>

<template>
	<TransitionGroup name="task-list" tag="div" class="task-list">
		<article v-for="task in tasks" :key="task.id" class="task">
			<label>
				<input
					type="checkbox"
					:checked="task.done"
					@input="emits('toggleDone', task.id)"
				/>
				<span :class="{ done: task.done }">{{ task.title }}</span>
			</label>
			<button class="outline" @click="emits('removeTask', task.id)">
				Remove
			</button>
		</article>
	</TransitionGroup>
</template>

<style scoped>
	.task-list {
		margin-top: 1rem;
	}
	.done {
		text-decoration: line-through;
		opacity: 0.6;
		color: #888;
	}
	.task {
		display: flex;
		justify-content: space-between;
		align-items: center;
	}
  .task-list-enter-active, .task-list-leave-active {
    transition: all .5s ease;
  }

  .task-list-enter-from, .task-list-leave-to {
    opacity: 0;
    transform: translateX(300px);
  }
</style>
