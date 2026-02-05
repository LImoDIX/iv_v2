<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link } from '@inertiajs/vue3';
import { usePage } from '@inertiajs/vue3';

const props = defineProps({
    news: Object,
});

const page = usePage();
const user = page.props.auth.user;

// Функция для получения корректного URL изображения
const getImageUrl = (imagePath) => {
    if (!imagePath) return null;

    if (imagePath.startsWith('http')) {
        return imagePath;
    }

    if (imagePath.startsWith('storage/')) {
        return `/${imagePath}`;
    }

    return `/storage/${imagePath}`;
};

// Функция для получения маршрута дашборда в зависимости от роли пользователя
const getDashboardRoute = () => {
    if (user.role === 'admin') {
        return route('dashboard.admin');
    } else if (user.role === 'organizer') {
        return route('dashboard.organizer');
    } else {
        return route('dashboard.visitor');
    }
};

// Форматирование даты
const formatDate = (dateString) => {
    const date = new Date(dateString);
    return date.toLocaleDateString('ru-RU', {
        day: 'numeric',
        month: 'long',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
    });
};
</script>

<template>
    <Head :title="news.title" />

    <AuthenticatedLayout>
        <div class="min-h-screen bg-white text-black">
            <div class="container mx-auto px-6 lg:px-8 py-12">
                <!-- Навигация -->
                <div class="mb-8">
                    <Link
                        :href="getDashboardRoute()"
                        class="inline-flex items-center gap-2 text-sm font-medium tracking-wide uppercase text-gray-500 hover:text-black transition-colors duration-200 group"
                    >
                        <svg class="w-4 h-4 transform transition-transform group-hover:-translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 19l-7-7m0 0l7-7m-7 7h18"/>
                        </svg>
                        <span>Назад к главной</span>
                    </Link>
                </div>

                <!-- Основной контент -->
                <div class="max-w-4xl mx-auto">
                    <!-- Шапка новости -->
                    <div class="mb-8">
                        <div class="inline-flex items-center gap-3 mb-6">
                            <div class="w-px h-6 bg-black"></div>
                            <span class="text-xs font-medium tracking-widest uppercase text-gray-500">Новость</span>
                        </div>

                        <h1 class="text-4xl md:text-5xl font-light tracking-tight leading-tight mb-4">
                            {{ news.title }}
                        </h1>

                        <!-- Мета-информация -->
                        <div class="flex flex-wrap items-center gap-4 text-sm text-gray-600 mb-8">
                            <div class="flex items-center gap-2">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                                </svg>
                                <span>{{ formatDate(news.created_at) }}</span>
                            </div>
                            <div v-if="news.user" class="flex items-center gap-2">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                                </svg>
                                <span>Автор: {{ news.user.name }}</span>
                            </div>
                        </div>
                    </div>

                    <!-- Изображение новости -->
                    <div class="mb-12">
                        <div v-if="news.photo_path" class="bg-gray-50 border border-gray-200 overflow-hidden">
                            <img
                                :src="getImageUrl(news.photo_path)"
                                :alt="news.title"
                                class="w-full h-auto max-h-[500px] object-cover"
                                loading="lazy"
                                width="800"
                                height="500"
                            >
                        </div>
                        <div v-else class="aspect-[16/9] bg-gray-50 border border-gray-200 flex items-center justify-center">
                            <div class="text-center">
                                <svg class="w-16 h-16 text-gray-400 mx-auto mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                                </svg>
                                <p class="text-sm text-gray-500 font-light">Изображение отсутствует</p>
                            </div>
                        </div>
                    </div>

                    <!-- Текст новости -->
                    <div class="prose prose-lg max-w-none">
                        <div class="text-lg text-gray-600 leading-relaxed whitespace-pre-line font-light">
                            {{ news.description || 'Описание отсутствует' }}
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>

<style scoped>
.prose {
    color: inherit;
}

.prose p {
    margin-top: 0;
    margin-bottom: 1.5em;
}

.prose-lg {
    font-size: 1.125rem;
    line-height: 1.7777778;
}
</style>
