<script setup>
import { ref } from 'vue';
import { Link, Head } from '@inertiajs/vue3';
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';
import NewsBanner from '@/Components/NewsBanner.vue';

const props = defineProps({
    events: Object,
    news: Array,
});

const getImagePath = (path) => {
    if (!path) return null;
    return path.replace('/storage//storage/', '/storage/');
};

const formatDate = (dateString) => {
    const date = new Date(dateString);
    return date.toLocaleDateString('ru-RU', {
        day: 'numeric',
        month: 'long',
        year: 'numeric'
    });
};

const formatTime = (dateString) => {
    const date = new Date(dateString);
    return date.toLocaleTimeString('ru-RU', {
        hour: '2-digit',
        minute: '2-digit'
    });
};
</script>

<template>
    <Head title="Панель организатора" />

    <AdminOrganizerLayout>
        <div class="min-h-screen bg-white text-black">
            <div class="container mx-auto px-6 lg:px-8 py-12">
                <!-- Баннер новостей -->
                <NewsBanner v-if="news && news.length > 0" :news="news" />

                <!-- Приветствие -->
                <div class="mb-12">
                    <div class="w-16 h-px bg-black mb-6"></div>
                    <p class="text-gray-600 text-lg font-light">Обзор ваших мероприятий и статистика</p>
                </div>

                <!-- Карточки статистики -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
                    <!-- Всего мероприятий -->
                    <div class="p-8 border border-gray-200 text-center">
                        <div class="mb-6">
                            <div class="w-16 h-16 mx-auto bg-gray-100 border border-gray-300 flex items-center justify-center">
                                <svg class="w-8 h-8 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                </svg>
                            </div>
                        </div>
                        <h4 class="text-lg font-medium mb-3 text-black">Всего мероприятий</h4>
                        <p class="text-4xl font-light text-black">{{ events?.data?.length || 0 }}</p>
                    </div>

                    <!-- Участников всего -->
                    <div class="p-8 border border-black text-center">
                        <div class="mb-6">
                            <div class="w-16 h-16 mx-auto bg-black border border-black flex items-center justify-center">
                                <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                                </svg>
                            </div>
                        </div>
                        <h4 class="text-lg font-medium mb-3 text-black">Участников всего</h4>
                        <p class="text-4xl font-light text-black">
                            {{ events?.data?.reduce((sum, e) => sum + (e.registrations?.length || 0), 0) }}
                        </p>
                    </div>

                    <!-- Ближайшее событие -->
                    <div class="p-8 border border-gray-200 text-center">
                        <div class="mb-6">
                            <div class="w-16 h-16 mx-auto bg-gray-100 border border-gray-300 flex items-center justify-center">
                                <svg class="w-8 h-8 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                                </svg>
                            </div>
                        </div>
                        <h4 class="text-lg font-medium mb-3 text-black">Ближайшее событие</h4>
                        <p class="text-lg font-medium text-black truncate">
                            {{ events?.data?.[0]?.name || 'Нет событий' }}
                        </p>
                        <div class="mt-2 text-gray-600 text-sm font-light">
                            <span v-if="events?.data?.[0]">
                                {{ formatDate(events.data[0].start_time) }}
                            </span>
                            <span v-else>—</span>
                        </div>
                    </div>
                </div>

                <!-- Последние мероприятия -->
                <div v-if="events?.data?.length > 0" class="mb-12">
                    <div class="flex items-center justify-between mb-8">
                        <div class="flex items-center gap-4">
                            <div class="w-3 h-12 bg-black"></div>
                            <div>
                                <h3 class="text-2xl font-light text-black">Последние мероприятия</h3>
                                <p class="text-gray-600 font-light">Ваши недавно созданные мероприятия</p>
                            </div>
                        </div>
                    </div>

                    <div class="space-y-4">
                        <div
                            v-for="event in events.data.slice(0, 5)"
                            :key="event.id"
                            class="flex items-center gap-6 p-6 border border-gray-200 hover:bg-gray-50 transition-colors duration-200"
                        >
                            <!-- Изображение -->
                            <div class="flex-shrink-0">
                                <div v-if="event.photo_path" class="w-16 h-16 bg-gray-100 overflow-hidden border border-gray-300">
                                    <img
                                        :src="getImagePath(event.photo_path)"
                                        :alt="event.name"
                                        class="w-full h-full object-cover"
                                    >
                                </div>
                                <div v-else class="w-16 h-16 bg-gray-100 border border-gray-300 flex items-center justify-center">
                                    <svg class="w-8 h-8 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                    </svg>
                                </div>
                            </div>

                            <!-- Детали -->
                            <div class="flex-1 min-w-0">
                                <p class="text-lg font-medium text-black truncate">{{ event.name }}</p>
                                <p class="text-gray-600 text-sm truncate">{{ event.description }}</p>
                                <div class="flex items-center gap-4 mt-2 text-xs text-gray-500">
                                    <div class="flex items-center gap-1">
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                        </svg>
                                        {{ formatDate(event.start_time) }}
                                    </div>
                                    <div class="flex items-center gap-1">
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                                        </svg>
                                        {{ formatTime(event.start_time) }}
                                    </div>
                                </div>
                            </div>

                            <!-- Статистика -->
                            <div class="flex items-center gap-6">
                                <div class="text-center">
                                    <div class="text-lg font-medium text-black">{{ event.registrations?.length || 0 }}</div>
                                    <div class="text-xs text-gray-600">Регистрации</div>
                                </div>
                                <div class="text-center">
                                    <div class="text-lg font-medium text-black">{{ event.attendances?.length || 0 }}</div>
                                    <div class="text-xs text-gray-600">Посещения</div>
                                </div>
                            </div>

                            <!-- Статус и кнопка -->
                            <div class="flex flex-col gap-2">
                                <span v-if="!event.is_completed" class="px-3 py-1 text-xs font-medium tracking-wider uppercase border border-black text-black">
                                    Активное
                                </span>
                                <span v-else class="px-3 py-1 text-xs font-medium tracking-wider uppercase border border-gray-300 text-gray-500">
                                    Завершено
                                </span>

                                <Link
                                    v-if="!event.is_completed"
                                    :href="route('organizer.events.mark-attendance', event.id)"
                                    class="px-4 py-2 text-xs font-medium tracking-wider uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-200 text-center"
                                >
                                    Отметить
                                </Link>
                            </div>
                        </div>
                    </div>

                    <!-- Ссылка на все мероприятия -->
                    <div class="mt-8 pt-8 border-t border-gray-200">
                        <Link
                            :href="route('organizer.events.index')"
                            class="flex items-center justify-center gap-3 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-200 py-3 px-6"
                        >
                            <span>Просмотреть все мероприятия</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5l7 7-7 7"/>
                            </svg>
                        </Link>
                    </div>
                </div>

                <!-- Пустой список мероприятий -->
                <div v-else class="text-center py-12 border border-gray-200">
                    <div class="max-w-md mx-auto">
                        <div class="w-20 h-20 mx-auto mb-4 bg-gray-50 border border-gray-300 flex items-center justify-center">
                            <svg class="w-10 h-10 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                            </svg>
                        </div>
                        <h3 class="text-lg font-medium text-black mb-3">У вас пока нет мероприятий</h3>
                        <p class="text-gray-600 font-light mb-8">Начните с создания вашего первого мероприятия</p>
                        <Link
                            :href="route('organizer.events.create')"
                            class="px-8 py-4 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-200"
                        >
                            Создать мероприятие
                        </Link>
                    </div>
                </div>
            </div>
        </div>
    </AdminOrganizerLayout>
</template>
