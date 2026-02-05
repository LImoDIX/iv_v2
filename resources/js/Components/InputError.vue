<script setup>
defineProps({
    message: {
        type: String,
    },
});
</script>

<template>
    <div v-show="message" class="mt-1">
        <p class="text-xs text-gray-600 font-light">
            {{ message }}
        </p>
    </div>
</template>
