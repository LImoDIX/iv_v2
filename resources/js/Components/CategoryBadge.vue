<script setup>
const props = defineProps({
    category: String,
});
</script>

<template>
    <span
        v-if="category"
        class="inline-flex items-center px-3 py-1 text-xs font-medium tracking-wide uppercase text-gray-600 border border-gray-300 bg-white"
    >
        {{ category }}
    </span>
</template>
