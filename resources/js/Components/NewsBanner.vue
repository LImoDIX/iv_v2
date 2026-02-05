<script setup>
import { ref, onMounted } from 'vue';
import { Link } from '@inertiajs/vue3';

const props = defineProps({
    news: Array,
});

const currentNewsIndex = ref(0);
const currentNews = ref(null);

const getImageUrl = (imagePath) => {
    if (!imagePath) return null;
    if (imagePath.startsWith('http')) return imagePath;
    if (imagePath.startsWith('storage/')) return `/${imagePath}`;
    return `/storage/${imagePath}`;
};

const nextNews = () => {
    if (props.news && props.news.length > 0) {
        currentNewsIndex.value = (currentNewsIndex.value + 1) % props.news.length;
        currentNews.value = props.news[currentNewsIndex.value];
    }
};

const prevNews = () => {
    if (props.news && props.news.length > 0) {
        currentNewsIndex.value = (currentNewsIndex.value - 1 + props.news.length) % props.news.length;
        currentNews.value = props.news[currentNewsIndex.value];
    }
};

onMounted(() => {
    if (props.news && props.news.length > 0) {
        currentNews.value = props.news[0];
        setInterval(nextNews, 8000);
    }
});
</script>

<template>
    <div v-if="currentNews" class="relative bg-white border border-gray-200 overflow-hidden">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 p-8">
            <!-- Text Content -->
            <div class="lg:col-span-2 space-y-6">
                <div class="inline-flex items-center gap-2">
                    <span class="text-xs font-medium tracking-widest uppercase text-gray-500">Новость</span>
                    <div class="w-px h-4 bg-gray-300"></div>
                    <span class="text-xs font-light text-gray-500">{{ currentNews.date || 'Сегодня' }}</span>
                </div>

                <h2 class="text-3xl md:text-4xl font-light tracking-tight text-black leading-tight">
                    {{ currentNews.title }}
                </h2>

                <p class="text-gray-600 text-lg font-light leading-relaxed max-w-3xl">
                    {{ currentNews.description }}
                </p>

                <div class="flex items-center gap-4 pt-4">
                    <Link
                        :href="`/news/${currentNews.id}`"
                        class="inline-flex items-center px-6 py-3 text-sm font-medium tracking-widest uppercase text-black border border-black hover:bg-black hover:text-white transition-colors duration-300 group"
                    >
                        <span>Читать далее</span>
                        <svg class="w-4 h-4 ml-2 transform transition-transform group-hover:translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M13 7l5 5m0 0l-5 5m5-5H6"/>
                        </svg>
                    </Link>

                    <button
                        v-if="news && news.length > 1"
                        @click="nextNews"
                        class="inline-flex items-center px-4 py-3 text-sm font-medium tracking-wide uppercase text-gray-500 hover:text-black transition-colors duration-300"
                    >
                        <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"/>
                        </svg>
                        Следующая
                    </button>
                </div>
            </div>

            <!-- Image -->
            <div class="flex justify-center lg:justify-end">
                <div class="relative w-full max-w-md aspect-square">
                    <div
                        v-if="currentNews.photo_path"
                        class="w-full h-full bg-gray-100 overflow-hidden relative"
                    >
                        <img
                            :src="getImageUrl(currentNews.photo_path)"
                            :alt="currentNews.title"
                            class="w-full h-full object-cover"
                            loading="lazy"
                            @error="(e) => { e.target.style.display = 'none'; }"
                        >
                    </div>
                    <div
                        v-else
                        class="w-full h-full bg-gray-50 flex items-center justify-center"
                    >
                        <svg class="w-16 h-16 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                        </svg>
                    </div>
                </div>
            </div>
        </div>

        <!-- Progress Indicators -->
        <div v-if="news && news.length > 1" class="px-8 pb-8">
            <div class="flex items-center justify-between">
                <div class="flex gap-2">
                    <div
                        v-for="(item, index) in news"
                        :key="item.id"
                        @click="currentNewsIndex = index; currentNews = item"
                        class="cursor-pointer"
                    >
                        <div
                            class="h-px transition-all duration-500"
                            :class="[
                                index === currentNewsIndex
                                    ? 'bg-black w-8'
                                    : 'bg-gray-300 w-4 hover:w-6'
                            ]"
                        ></div>
                    </div>
                </div>
                <span class="text-xs font-light text-gray-500">
                    {{ currentNewsIndex + 1 }} / {{ news.length }}
                </span>
            </div>
        </div>
    </div>
</template>
