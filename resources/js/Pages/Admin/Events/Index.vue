<script setup>
import { Head, Link, router } from '@inertiajs/vue3';
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';
import { ref } from 'vue';

const props = defineProps({
    events: Object,
});

const searchQuery = ref('');

const handleSearch = () => {
    if (searchQuery.value.trim()) {
        router.get(route('admin.events.index'), { search: searchQuery.value.trim() }, { preserveState: true });
    } else {
        router.get(route('admin.events.index'), {}, { preserveState: true });
    }
};

const resetSearch = () => {
    searchQuery.value = '';
    router.get(route('admin.events.index'), {}, { preserveState: true });
};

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
</script>

<template>
    <Head title="Управление мероприятиями" />

    <AdminOrganizerLayout>
        <div class="py-8 bg-white min-h-screen">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Header -->
                <div class="mb-8">
                    <div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-4">
                        <div class="flex items-center gap-4">
                            <Link
                                :href="route('dashboard.admin')"
                                class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-gray-600 hover:text-black border border-gray-300 hover:border-black transition-colors duration-300"
                            >
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
                                </svg>
                                На главную
                            </Link>
                            <div>
                                <h2 class="text-3xl font-light tracking-tight text-black">Управление мероприятиями</h2>
                                <p class="text-gray-600 mt-2 text-sm font-light">Всего мероприятий: {{ events.total }}</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Search Form -->
                <div class="mb-8">
                    <div class="flex flex-col md:flex-row gap-3">
                        <div class="flex flex-1">
                            <input
                                type="text"
                                v-model="searchQuery"
                                placeholder="Поиск мероприятий по названию..."
                                class="flex-1 px-4 py-3 text-sm bg-white border border-gray-300 focus:border-black focus:ring-1 focus:ring-black outline-none transition-colors duration-200 placeholder-gray-400"
                                @keyup.enter="handleSearch"
                            />
                            <button
                                @click="handleSearch"
                                class="px-4 py-3 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 transition-colors duration-300"
                            >
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/>
                                </svg>
                            </button>
                        </div>
                        <button
                            @click="resetSearch"
                            class="px-4 py-3 text-sm font-medium tracking-widest uppercase text-gray-600 hover:text-black border border-gray-300 hover:border-black transition-colors duration-300"
                        >
                            Сброс
                        </button>
                    </div>
                </div>

                <!-- Events Table -->
                <div v-if="events && events.data && events.data.length > 0">
                    <div class="border border-gray-200 overflow-hidden">
                        <div class="overflow-x-auto">
                            <table class="min-w-full divide-y divide-gray-200">
                                <!-- Table Head -->
                                <thead class="bg-gray-50">
                                    <tr>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Фото</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Название</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Организатор</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Дата</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Участники</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Статус</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Действия</th>
                                    </tr>
                                </thead>

                                <!-- Table Body -->
                                <tbody class="bg-white divide-y divide-gray-200">
                                    <tr v-for="event in events.data" :key="event.id"
                                        class="hover:bg-gray-50 transition-colors">

                                        <!-- Фотография -->
                                        <td class="px-4 py-3">
                                            <div v-if="event.photo_path" class="w-12 h-12 overflow-hidden border border-gray-200">
                                                <img
                                                    :src="getImageUrl(event.photo_path)"
                                                    :alt="event.name"
                                                    class="w-full h-full object-cover"
                                                    loading="lazy"
                                                    width="48"
                                                    height="48"
                                                    @error="(e) => { e.target.style.display = 'none'; }"
                                                >
                                            </div>
                                            <div v-else class="w-12 h-12 bg-gray-50 flex items-center justify-center border border-gray-200">
                                                <svg class="w-5 h-5 text-gray-400" viewBox="0 0 24 24" fill="none" stroke="currentColor">
                                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M21 19V5c0-1.1-.9-2-2-2H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2zM8.5 13.5l2.5 3.01L14.5 12l4.5 6H5l3.5-4.5z"/>
                                                </svg>
                                            </div>
                                        </td>

                                        <!-- Название -->
                                        <td class="px-4 py-3">
                                            <div class="font-medium text-black">{{ event.name }}</div>
                                        </td>

                                        <!-- Организатор -->
                                        <td class="px-4 py-3 text-sm text-gray-900">
                                            <div class="flex items-center gap-2">
                                                <div v-if="event.organizer?.profile_photo_path" class="w-6 h-6 rounded-full overflow-hidden border border-gray-200">
                                                    <img
                                                        :src="getImageUrl(event.organizer.profile_photo_path)"
                                                        :alt="event.organizer.name"
                                                        class="w-full h-full object-cover"
                                                        loading="lazy"
                                                        width="24"
                                                        height="24"
                                                    >
                                                </div>
                                                <div v-else class="w-6 h-6 rounded-full bg-gray-100 flex items-center justify-center border border-gray-200">
                                                    <span class="text-xs font-medium text-black">
                                                        {{ event.organizer?.name?.charAt(0)?.toUpperCase() || 'O' }}
                                                    </span>
                                                </div>
                                                <span class="text-sm">{{ event.organizer?.name || 'Не указан' }}</span>
                                            </div>
                                        </td>

                                        <!-- Дата -->
                                        <td class="px-4 py-3 text-sm text-gray-600">
                                            {{ new Date(event.start_time).toLocaleString('ru-RU') }}
                                        </td>

                                        <!-- Участники -->
                                        <td class="px-4 py-3">
                                            <div class="flex flex-col gap-1">
                                                <span class="px-2 py-1 inline-flex text-xs font-medium text-gray-600 border border-gray-300">
                                                    Регистрации: {{ event.registrations_count || event.registrations?.length || 0 }} / {{ event.max_attendees }}
                                                </span>
                                                <span class="px-2 py-1 inline-flex text-xs font-medium text-gray-600 border border-gray-300">
                                                    Посетили: {{ event.attendances_count || 0 }}
                                                </span>
                                            </div>
                                        </td>

                                        <!-- Статус -->
                                        <td class="px-4 py-3">
                                            <span v-if="event.is_completed" class="px-2 py-1 inline-flex text-xs font-medium text-gray-600 border border-gray-300">
                                                Завершено
                                            </span>
                                            <span v-else class="px-2 py-1 inline-flex text-xs font-medium text-gray-600 border border-gray-300">
                                                Одобрено
                                            </span>
                                        </td>

                                        <!-- Действия -->
                                        <td class="px-4 py-3 text-sm font-medium">
                                            <div class="flex flex-wrap gap-2">
                                                <Link
                                                    :href="route('admin.events.report', event.id)"
                                                    class="inline-flex items-center gap-2 px-3 py-2 text-xs font-medium tracking-widest uppercase text-black hover:text-white border border-black hover:bg-black transition-colors duration-300"
                                                >
                                                    Подробнее
                                                </Link>
                                            </div>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>

                    <!-- Pagination -->
                    <div v-if="events.data.length > 0" class="mt-8 flex justify-center items-center gap-4">
                        <Link
                            v-if="events.prev_page_url"
                            :href="events.prev_page_url"
                            class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-black hover:text-white border border-black hover:bg-black transition-colors duration-300"
                        >
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 19l-7-7 7-7"></path>
                            </svg>
                            Назад
                        </Link>
                        <span v-else class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium text-gray-400 border border-gray-300">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 19l-7-7 7-7"></path>
                            </svg>
                            Назад
                        </span>

                        <span class="text-sm text-gray-600 font-light">
                            Страница {{ events.current_page }} из {{ events.last_page }}
                        </span>

                        <Link
                            v-if="events.next_page_url"
                            :href="events.next_page_url"
                            class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-black hover:text-white border border-black hover:bg-black transition-colors duration-300"
                        >
                            Вперед
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5l7 7-7 7"></path>
                            </svg>
                        </Link>
                        <span v-else class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium text-gray-400 border border-gray-300">
                            Вперед
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5l7 7-7 7"></path>
                            </svg>
                        </span>
                    </div>
                </div>

                <!-- Empty State -->
                <div v-else class="border border-gray-200 p-12 text-center">
                    <div class="max-w-md mx-auto">
                        <div class="w-12 h-12 mx-auto mb-4 bg-gray-50 flex items-center justify-center border border-gray-200">
                            <svg class="w-6 h-6 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
                            </svg>
                        </div>
                        <h3 class="text-xl font-light text-black mb-2">Мероприятия не найдены</h3>
                        <p class="text-gray-600 text-sm font-light">На данный момент нет мероприятий для отображения.</p>
                    </div>
                </div>
            </div>
        </div>
    </AdminOrganizerLayout>
</template>
