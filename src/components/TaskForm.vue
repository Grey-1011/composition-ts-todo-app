<script setup lang="ts">
	import { ref } from "vue";

	const newTask = ref("");

	const emit = defineEmits<{
		addTask: [newTask: string];
	}>();

	const formSubmitted = () => {
		if (newTask.value.trim()) {
			emit("addTask", newTask.value.trim());
			newTask.value = "";
		} else {
			error.value = "Task cannot be empty!";
		}
	};

	const error = ref("");
</script>

<template>
	<form @submit.prevent="formSubmitted">
		<label>
			New Task
			<input
				name="newTask"
				:aria-invalid="!!error || undefined"
				@input="error = ''"
				v-model="newTask"
			/>
			<small v-if="error" id="invalid-helper">{{ error }}</small>
		</label>
		<div class="button-container">
			<button>Add</button>
		</div>
	</form>
</template>

<style scoped>
	.button-container {
		display: flex;
		justify-content: end;
	}
</style>
