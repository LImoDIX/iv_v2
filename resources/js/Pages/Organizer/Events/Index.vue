<script setup>
import { Head, Link } from '@inertiajs/vue3';
import { ref, computed } from 'vue';
import axios from 'axios';
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';

const props = defineProps({
    events: Object,
});

// Состояние для поискового запроса
const searchQuery = ref('');

// Фильтрация мероприятий по поисковому запросу
const filteredEvents = computed(() => {
    if (!searchQuery.value) {
        return props.events.data;
    }

    return props.events.data.filter(event =>
        event.name.toLowerCase().includes(searchQuery.value.toLowerCase())
    );
});

const completeEvent = (eventId) => {
    if (confirm('Вы уверены, что хотите завершить это мероприятие?')) {
        // Отправляем POST запрос для завершения мероприятия
        axios.post(route('organizer.events.complete', eventId))
            .then((response) => {
                // Перезагружаем страницу после успешного завершения
                window.location.reload();
            })
            .catch((error) => {
                console.error('Ошибка при завершении мероприятия:', error);
                if (error.response && error.response.data && error.response.data.message) {
                    alert('Ошибка: ' + error.response.data.message);
                } else {
                    alert('Произошла ошибка при завершении мероприятия.');
                }
            });
    }
};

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
    <Head title="Мои мероприятия" />

    <AdminOrganizerLayout>
        <div class="min-h-screen bg-white text-black">
            <div class="container mx-auto px-6 lg:px-8 py-12">
                <!-- Заголовок -->
                <div class="flex flex-col lg:flex-row lg:items-center justify-between mb-12 gap-6">
                    <div>
                        <h1 class="text-4xl font-light tracking-tight mb-3">Мои мероприятия</h1>
                        <div class="w-16 h-px bg-black mb-4"></div>
                        <p class="text-gray-600 text-lg font-light">Управление вашими мероприятиями</p>
                    </div>
                    <Link
                        :href="route('organizer.events.create')"
                        class="px-8 py-4 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-200"
                    >
                        Создать мероприятие
                    </Link>
                </div>

                <!-- Поиск -->
                <div class="mb-12">
                    <div class="relative">
                        <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
                            <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                            </svg>
                        </div>
                        <input
                            v-model="searchQuery"
                            type="text"
                            placeholder="Поиск по названию мероприятия..."
                            class="block w-full pl-12 pr-4 py-3 bg-white border border-gray-300 focus:border-black focus:ring-1 focus:ring-black outline-none transition-colors duration-200 placeholder-gray-400"
                        />
                    </div>
                </div>

                <!-- Список мероприятий -->
                <div v-if="filteredEvents.length > 0" class="space-y-8">
                    <div
                        v-for="event in filteredEvents"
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
                                                        <div class="font-medium">{{ event.registrations_count || 0 }} / {{ event.max_attendees }}</div>
                                                    </div>
                                                </div>
                                                <div class="flex items-center gap-4">
                                                    <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                                                    </svg>
                                                    <div>
                                                        <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Посетили</div>
                                                        <div class="font-medium">{{ event.attendances_count || 0 }} участников</div>
                                                    </div>
                                                </div>
                                            </div>

                                            <!-- Статус -->
                                            <div class="flex flex-wrap gap-3">
                                                <span
                                                    v-if="event.is_completed"
                                                    class="px-4 py-2 text-xs font-medium tracking-widest uppercase border border-gray-300 text-gray-600"
                                                >
                                                    Завершено
                                                </span>
                                                <span
                                                    v-else
                                                    class="px-4 py-2 text-xs font-medium tracking-widest uppercase border border-black text-black"
                                                >
                                                    Активное
                                                </span>
                                            </div>
                                        </div>

                                        <!-- Действия -->
                                        <div class="flex flex-wrap gap-3 lg:justify-end">
                                            <Link
                                                v-if="!event.is_completed"
                                                :href="route('organizer.events.mark-attendance', event.id)"
                                                class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-200"
                                            >
                                                Отметить посетителей
                                            </Link>
                                            <button
                                                v-if="!event.is_completed"
                                                @click="completeEvent(event.id)"
                                                class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-black text-white bg-black hover:bg-gray-900 transition-colors duration-200"
                                            >
                                                Завершить
                                            </button>
                                            <Link
                                                v-if="event.is_completed"
                                                :href="route('organizer.events.report', event.id)"
                                                class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-200"
                                            >
                                                Отчет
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

                <!-- Пустой список (нет мероприятий) -->
                <div v-else-if="events.data.length === 0 && !searchQuery" class="text-center py-20">
                    <div class="max-w-md mx-auto">
                        <div class="w-24 h-24 mx-auto mb-4 bg-gray-50 border border-gray-300 flex items-center justify-center">
                            <svg class="w-12 h-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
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

                <!-- Пустой список (не найдено по поиску) -->
                <div v-else-if="searchQuery && filteredEvents.length === 0" class="text-center py-20">
                    <div class="max-w-md mx-auto">
                        <div class="w-24 h-24 mx-auto mb-4 bg-gray-50 border border-gray-300 flex items-center justify-center">
                            <svg class="w-12 h-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
                            </svg>
                        </div>
                        <h3 class="text-lg font-medium text-black mb-3">Мероприятия не найдены</h3>
                        <p class="text-gray-600 font-light mb-8">Попробуйте изменить поисковый запрос</p>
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
