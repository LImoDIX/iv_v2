<script setup>
import { computed } from 'vue';
import { Link } from '@inertiajs/vue3';

const props = defineProps({
    href: {
        type: String,
        required: true,
    },
    active: {
        type: Boolean,
    },
});

const classes = computed(() =>
    props.active
        ? 'block w-full ps-4 pe-4 py-3 text-sm font-medium text-black border-l-4 border-black bg-gray-50 focus:outline-none transition-colors duration-200'
        : 'block w-full ps-4 pe-4 py-3 text-sm font-medium text-gray-600 hover:text-black hover:bg-gray-50 border-l-4 border-transparent hover:border-gray-300 focus:outline-none transition-colors duration-200'
);
</script>

<template>
    <Link :href="href" :class="classes">
        <slot />
    </Link>
</template>
