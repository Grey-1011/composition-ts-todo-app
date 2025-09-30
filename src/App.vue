<script setup lang="ts">
	import { computed, ref } from "vue";
	import TaskForm from "./components/TaskForm.vue";
	import type { Task, TaskFilter } from "./types";
	import TaskList from "./components/TaskList.vue";
	import FilterButton from "./components/FilterButton.vue";

	const message = ref("Hello");
	const tasks = ref<Task[]>([]);
	const filter = ref<TaskFilter>("all");

	const addTask = (newTask: string) => {
		tasks.value.push({
			id: crypto.randomUUID(),
			title: newTask,
			done: false,
		});
	};

	const toggleDone = (id: string) => {
		const task = tasks.value.find((task) => task.id === id);
		if (task) {
			task.done = !task.done;
		}
	};

	const totalDone = computed(() =>
		tasks.value.reduce((total, task) => (task.done ? total + 1 : total), 0),
	);

	const removeTask = (id: string) => {
		const index = tasks.value.findIndex((task) => task.id === id);
		if (index !== -1) {
			tasks.value.splice(index, 1);
		}
	};

	const setFilter = (value: TaskFilter) => {
		filter.value = value;
	};

	const filterTasks = computed(() => {
		switch (filter.value) {
			case "all":
				return tasks.value;
			case "done":
				return tasks.value.filter((task) => task.done);
			case "todo":
				return tasks.value.filter((task) => !task.done);
		}
		return tasks.value;
	});
</script>

<template>
	<main>
		<h1>{{ message }}</h1>
		<TaskForm @add-task="addTask" />
		<h3 v-if="!tasks.length">Add a task to get started.</h3>
		<h3 v-else>{{ totalDone }} / {{ tasks.length }} tasks completed</h3>
		<div class="button-container" v-if="tasks.length">
			<FilterButton :currentFilter="filter" filter="all" @set-filter="setFilter" />
			<FilterButton :currentFilter="filter" filter="todo" @set-filter="setFilter" />
			<FilterButton :currentFilter="filter" filter="done" @set-filter="setFilter" />
		</div>
		<TaskList
			v-bind:tasks="filterTasks"
			@toggle-done="toggleDone"
			@remove-task="removeTask"
		/>
	</main>
</template>

<style scoped>
	main {
		max-width: 800px;
		margin: 1rem auto;
	}

	.button-container {
		display: flex;
		justify-content: end;
		gap: 0.5rem;
	}
</style>
