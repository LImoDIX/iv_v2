<script setup>
import { Head, Link } from '@inertiajs/vue3';
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';

defineProps({
    events: Object,
});

const getImagePath = (path) => {
    if (!path) return null;
    return path.replace('/storage//storage/', '/storage/');
};

const formatDateTime = (dateString) => {
    const date = new Date(dateString);
    return date.toLocaleString('ru-RU', {
        day: 'numeric',
        month: 'long',
        year: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
    });
};
</script>

<template>
    <Head title="Статистика мероприятий" />

    <AdminOrganizerLayout>
        <div class="min-h-screen bg-white text-black">
            <div class="container mx-auto px-6 lg:px-8 py-12">
                <!-- Навигация -->
                <div class="mb-8">
                    <Link
                        :href="route('dashboard.organizer')"
                        class="inline-flex items-center gap-2 text-sm font-medium tracking-wide uppercase text-gray-500 hover:text-black transition-colors duration-200 group"
                    >
                        <svg class="w-4 h-4 transform transition-transform group-hover:-translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
                        </svg>
                        <span>Назад в панель управления</span>
                    </Link>
                </div>

                <!-- Заголовок -->
                <div class="mb-12">
                    <h1 class="text-4xl font-light tracking-tight mb-3">Статистика мероприятий</h1>
                    <div class="w-16 h-px bg-black mb-4"></div>
                    <p class="text-gray-600 text-lg font-light">Аналитика завершенных мероприятий</p>
                </div>

                <!-- Список мероприятий -->
                <div v-if="events.data.length > 0" class="space-y-8">
                    <div
                        v-for="event in events.data"
                        :key="event.id"
                        class="border border-gray-200 hover:border-black transition-colors duration-200"
                    >
                        <div class="p-8">
                            <div class="flex flex-col lg:flex-row gap-8">
                                <!-- Изображение -->
                                <div class="flex-shrink-0">
                                    <div v-if="event.photo_path" class="w-40 h-40 bg-gray-100 overflow-hidden border border-gray-300">
                                        <img
                                            :src="getImagePath(event.photo_path)"
                                            :alt="event.name"
                                            class="w-full h-full object-cover"
                                        >
                                    </div>
                                    <div v-else class="w-40 h-40 bg-gray-100 border border-gray-300 flex items-center justify-center">
                                        <svg class="w-12 h-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                        </svg>
                                    </div>
                                </div>

                                <!-- Детали -->
                                <div class="flex-1">
                                    <div class="flex flex-col lg:flex-row lg:items-start lg:justify-between gap-6">
                                        <div class="flex-1">
                                            <h3 class="text-2xl font-light mb-4">{{ event.name }}</h3>
                                            <p class="text-gray-600 mb-6 font-light">{{ event.description }}</p>

                                            <!-- Информация о мероприятии -->
                                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                                                <div class="flex items-center gap-4">
                                                    <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                                    </svg>
                                                    <div>
                                                        <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Дата и время</div>
                                                        <div class="font-medium">{{ formatDateTime(event.start_time) }}</div>
                                                    </div>
                                                </div>
                                                <div class="flex items-center gap-4">
                                                    <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                                                    </svg>
                                                    <div>
                                                        <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Продолжительность</div>
                                                        <div class="font-medium">{{ event.duration }} минут</div>
                                                    </div>
                                                </div>
                                                <div class="flex items-center gap-4">
                                                    <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                                                    </svg>
                                                    <div>
                                                        <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Участники</div>
                                                        <div class="font-medium">{{ event.attendees_count || 0 }} / {{ event.max_attendees }}</div>
                                                    </div>
                                                </div>
                                                <div class="flex items-center gap-4">
                                                    <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M14 10h4.764a2 2 0 011.789 2.894l-3.5 7A2 2 0 0115.263 21h-4.017c-.163 0-.326-.02-.485-.06L7 20m7-10V5a2 2 0 00-2-2h-.095c-.5 0-.905.405-.905.905 0 .714-.211 1.412-.608 2.006L7 11v9m7-10h-2M7 20H5a2 2 0 01-2-2v-6a2 2 0 012-2h2.5" />
                                                    </svg>
                                                    <div>
                                                        <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Оценки</div>
                                                        <div class="font-medium">{{ event.likes_count || 0 }} 👍 / {{ event.dislikes_count || 0 }} 👎</div>
                                                    </div>
                                                </div>
                                            </div>
                                        </div>

                                        <!-- Кнопки действий -->
                                        <div class="flex flex-wrap gap-3 lg:justify-end">
                                            <Link
                                                :href="route('organizer.events.report', event.id)"
                                                class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-200"
                                            >
                                                Подробный отчет
                                            </Link>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Пагинация -->
                    <div class="mt-12 flex flex-col sm:flex-row justify-between items-center gap-6">
                        <div class="flex items-center gap-4">
                            <div v-if="events.prev_page_url">
                                <Link
                                    :href="events.prev_page_url"
                                    class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-gray-300 text-gray-700 hover:border-black hover:text-black transition-colors duration-200"
                                >
                                    Назад
                                </Link>
                            </div>
                            <div v-else>
                                <span class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-gray-300 text-gray-300 cursor-not-allowed">
                                    Назад
                                </span>
                            </div>

                            <div class="text-sm font-medium text-gray-700">
                                Страница <span class="font-bold">{{ events.current_page }}</span> из <span class="font-bold">{{ events.last_page }}</span>
                            </div>
                        </div>

                        <div v-if="events.next_page_url">
                            <Link
                                :href="events.next_page_url"
                                class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-gray-300 text-gray-700 hover:border-black hover:text-black transition-colors duration-200"
                            >
                                Вперед
                            </Link>
                        </div>
                        <div v-else>
                            <span class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-gray-300 text-gray-300 cursor-not-allowed">
                                Вперед
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Пустой список -->
                <div v-else class="text-center py-20">
                    <div class="max-w-md mx-auto">
                        <div class="w-24 h-24 mx-auto mb-4 bg-gray-50 border border-gray-300 flex items-center justify-center">
                            <svg class="w-12 h-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
                            </svg>
                        </div>
                        <h3 class="text-lg font-medium text-black mb-3">У вас пока нет завершенных мероприятий</h3>
                        <p class="text-gray-600 font-light mb-8">Завершите мероприятия, чтобы увидеть здесь статистику</p>
                        <Link
                            :href="route('organizer.events.index')"
                            class="px-8 py-4 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-200"
                        >
                            Перейти к мероприятиям
                        </Link>
                    </div>
                </div>
            </div>
        </div>
    </AdminOrganizerLayout>
</template>
