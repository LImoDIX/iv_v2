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
        ? 'inline-flex items-center px-3 py-2 text-sm font-medium tracking-wide uppercase text-black border-b-2 border-black transition-colors duration-200'
        : 'inline-flex items-center px-3 py-2 text-sm font-medium tracking-wide uppercase text-gray-500 hover:text-black hover:border-b hover:border-gray-300 transition-colors duration-200'
);
</script>

<template>
    <Link :href="href" :class="classes">
        <slot />
    </Link>
</template>
