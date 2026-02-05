<script setup>
import { Head, Link } from '@inertiajs/vue3';
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';

defineProps({
    event: Object,
    attendedRegistrations: Array,
    nonAttendedRegistrations: Array,
    likesCount: Number,
    dislikesCount: Number,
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
</script>

<template>
    <Head title="Отчет по мероприятию" />

    <AdminOrganizerLayout>
        <div class="min-h-screen bg-white text-black">
            <div class="container mx-auto px-6 lg:px-8 py-12">
                <!-- Навигация -->
                <div class="mb-8">
                    <Link
                        :href="route('organizer.events.index')"
                        class="inline-flex items-center gap-2 text-sm font-medium tracking-wide uppercase text-gray-500 hover:text-black transition-colors duration-200 group"
                    >
                        <svg class="w-4 h-4 transform transition-transform group-hover:-translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
                        </svg>
                        <span>Назад к мероприятиям</span>
                    </Link>
                </div>

                <!-- Заголовок -->
                <div class="mb-12">
                    <h1 class="text-4xl font-light tracking-tight mb-3">Отчет по мероприятию</h1>
                    <div class="w-16 h-px bg-black mb-4"></div>
                    <p class="text-gray-600 text-lg font-light">Детальная статистика посещаемости</p>
                </div>

                <!-- Информация о мероприятии -->
                <div class="border border-gray-200 p-8 mb-12 bg-gray-50">
                    <div class="flex flex-col lg:flex-row lg:items-start gap-8">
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
                            <h2 class="text-2xl font-light mb-4">{{ event.name }}</h2>
                            <p class="text-gray-600 mb-6 font-light">{{ event.description }}</p>

                            <!-- Статистика -->
                            <div class="grid grid-cols-2 md:grid-cols-5 gap-4">
                                <div class="text-center p-4 border border-gray-200 bg-white">
                                    <div class="text-xl font-light text-black mb-1">{{ formatDate(event.start_time) }}</div>
                                    <div class="text-xs font-medium tracking-wider uppercase text-gray-500">Дата</div>
                                </div>
                                <div class="text-center p-4 border border-gray-200 bg-white">
                                    <div class="text-xl font-light text-black mb-1">{{ event.duration }}</div>
                                    <div class="text-xs font-medium tracking-wider uppercase text-gray-500">Минут</div>
                                </div>
                                <div class="text-center p-4 border border-gray-200 bg-white">
                                    <div class="text-xl font-light text-black mb-1">{{ event.registrations?.length || 0 }}/{{ event.max_attendees }}</div>
                                    <div class="text-xs font-medium tracking-wider uppercase text-gray-500">Участники</div>
                                </div>
                                <div class="text-center p-4 border border-black bg-white">
                                    <div class="text-xl font-light text-black mb-1">{{ likesCount }}</div>
                                    <div class="text-xs font-medium tracking-wider uppercase text-gray-500">Положительные</div>
                                </div>
                                <div class="text-center p-4 border border-gray-200 bg-white">
                                    <div class="text-xl font-light text-black mb-1">{{ dislikesCount }}</div>
                                    <div class="text-xs font-medium tracking-wider uppercase text-gray-500">Отрицательные</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Основная статистика -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-12">
                    <div class="text-center p-8 border border-gray-200">
                        <div class="text-5xl font-light text-black mb-3">{{ attendedRegistrations.length }}</div>
                        <div class="text-sm font-medium tracking-wider uppercase text-gray-500">Посетили мероприятие</div>
                    </div>
                    <div class="text-center p-8 border border-gray-200">
                        <div class="text-5xl font-light text-black mb-3">{{ nonAttendedRegistrations.length }}</div>
                        <div class="text-sm font-medium tracking-wider uppercase text-gray-500">Не посетили</div>
                    </div>
                    <div class="text-center p-8 border border-black">
                        <div class="text-5xl font-light text-black mb-3">{{ event.registrations?.length || 0 }}</div>
                        <div class="text-sm font-medium tracking-wider uppercase text-gray-500">Всего зарегистрировано</div>
                    </div>
                </div>

                <!-- Посетившие мероприятие -->
                <div class="mb-12">
                    <div class="flex items-center gap-4 mb-6">
                        <div class="w-3 h-12 bg-black"></div>
                        <div>
                            <h3 class="text-2xl font-light text-black">Посетили мероприятие</h3>
                            <p class="text-gray-600 font-light">{{ attendedRegistrations.length }} участников</p>
                        </div>
                    </div>

                    <div v-if="attendedRegistrations.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                        <div
                            v-for="registration in attendedRegistrations"
                            :key="registration.id"
                            class="p-6 border border-gray-200 hover:bg-gray-50 transition-colors duration-200"
                        >
                            <div class="flex items-center gap-4">
                                <div class="relative">
                                    <div v-if="registration.user.profile_photo_path" class="w-14 h-14 overflow-hidden border border-gray-300 bg-gray-100">
                                        <img
                                            :src="getImagePath(`/storage/${registration.user.profile_photo_path}`)"
                                            :alt="registration.user.name"
                                            class="w-full h-full object-cover"
                                        >
                                    </div>
                                    <div v-else class="w-14 h-14 bg-gray-100 border border-gray-300 flex items-center justify-center">
                                        <span class="text-lg font-medium text-black">
                                            {{ registration.user.name.charAt(0).toUpperCase() }}
                                        </span>
                                    </div>
                                    <div class="absolute -bottom-1 -right-1 w-4 h-4 border-2 border-white bg-black"></div>
                                </div>
                                <div class="flex-1">
                                    <h4 class="text-lg font-medium text-black mb-1">{{ registration.user.name }}</h4>
                                    <p class="text-gray-600 text-sm mb-2">{{ registration.user.email }}</p>
                                    <p class="text-gray-500 text-xs font-medium tracking-wider uppercase">
                                        Код: <span class="font-bold">{{ registration.confirmation_code }}</span>
                                    </p>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div v-else class="text-center py-12 border border-gray-200">
                        <div class="w-16 h-16 mx-auto mb-4 bg-gray-50 border border-gray-300 flex items-center justify-center">
                            <svg class="w-8 h-8 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />
                            </svg>
                        </div>
                        <p class="text-gray-600 font-light">Никто не посетил мероприятие</p>
                    </div>
                </div>

                <!-- Не посетившие мероприятие -->
                <div>
                    <div class="flex items-center gap-4 mb-6">
                        <div class="w-3 h-12 bg-gray-400"></div>
                        <div>
                            <h3 class="text-2xl font-light text-black">Не посетили мероприятие</h3>
                            <p class="text-gray-600 font-light">{{ nonAttendedRegistrations.length }} участников</p>
                        </div>
                    </div>

                    <div v-if="nonAttendedRegistrations.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                        <div
                            v-for="registration in nonAttendedRegistrations"
                            :key="registration.id"
                            class="p-6 border border-gray-200 hover:bg-gray-50 transition-colors duration-200"
                        >
                            <div class="flex items-center gap-4">
                                <div class="relative">
                                    <div v-if="registration.user.profile_photo_path" class="w-14 h-14 overflow-hidden border border-gray-300 bg-gray-100">
                                        <img
                                            :src="getImagePath(`/storage/${registration.user.profile_photo_path}`)"
                                            :alt="registration.user.name"
                                            class="w-full h-full object-cover"
                                        >
                                    </div>
                                    <div v-else class="w-14 h-14 bg-gray-100 border border-gray-300 flex items-center justify-center">
                                        <span class="text-lg font-medium text-black">
                                            {{ registration.user.name.charAt(0).toUpperCase() }}
                                        </span>
                                    </div>
                                    <div class="absolute -bottom-1 -right-1 w-4 h-4 border-2 border-white bg-gray-400"></div>
                                </div>
                                <div class="flex-1">
                                    <h4 class="text-lg font-medium text-black mb-1">{{ registration.user.name }}</h4>
                                    <p class="text-gray-600 text-sm mb-2">{{ registration.user.email }}</p>
                                    <p class="text-gray-500 text-xs font-medium tracking-wider uppercase">
                                        Код: <span class="font-bold">{{ registration.confirmation_code }}</span>
                                    </p>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div v-else class="text-center py-12 border border-gray-200">
                        <div class="w-16 h-16 mx-auto mb-4 bg-gray-50 border border-gray-300 flex items-center justify-center">
                            <svg class="w-8 h-8 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
                            </svg>
                        </div>
                        <p class="text-gray-600 font-light">Все зарегистрированные участники посетили мероприятие</p>
                    </div>
                </div>
            </div>
        </div>
    </AdminOrganizerLayout>
</template>
