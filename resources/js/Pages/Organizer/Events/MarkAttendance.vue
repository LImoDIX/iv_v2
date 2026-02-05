<script setup>
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';
import { computed } from 'vue';
import InputLabel from '@/Components/InputLabel.vue';
import TextInput from '@/Components/TextInput.vue';
import PrimaryButton from '@/Components/PrimaryButton.vue';

const props = defineProps({
    event: Object,
    registrations: Array,
    attendanceStatus: Object,
});

const searchForm = useForm({
    query: '',
});

// Вычисляемое свойство для фильтрации регистраций
const filteredRegistrations = computed(() => {
    if (!searchForm.query) {
        return props.registrations;
    }

    const query = searchForm.query.toLowerCase();
    return props.registrations.filter(registration =>
        registration.confirmation_code.toLowerCase().includes(query) ||
        registration.user.name.toLowerCase().includes(query)
    );
});

const handleSearch = (e) => {
    e.preventDefault();
};

const toggleAttendance = (registrationId, currentStatus) => {
    const form = useForm({
        attended: !currentStatus,
    });

    form.post(route('organizer.events.update-attendance', {
        event: props.event.id,
        registration: registrationId
    }), {
        preserveScroll: true,
    });
};

// Функция для корректного отображения пути к изображению
const getImagePath = (path) => {
    if (!path) return null;
    return path.replace('/storage//storage/', '/storage/');
};

// Форматирование даты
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
    <Head title="Отметить посетителей" />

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
                    <h1 class="text-4xl font-light tracking-tight mb-3">Отметить посетителей</h1>
                    <div class="w-16 h-px bg-black mb-4"></div>
                    <p class="text-gray-600 text-lg font-light">Отметьте участников, которые посетили мероприятие</p>
                </div>

                <!-- Информация о мероприятии -->
                <div class="border border-gray-200 p-8 mb-12 bg-gray-50">
                    <div class="flex flex-col md:flex-row md:items-start gap-8">
                        <!-- Изображение -->
                        <div class="flex-shrink-0">
                            <div v-if="event.photo_path" class="w-32 h-32 bg-gray-100 overflow-hidden border border-gray-300">
                                <img
                                    :src="getImagePath(event.photo_path)"
                                    :alt="event.name"
                                    class="w-full h-full object-cover"
                                >
                            </div>
                            <div v-else class="w-32 h-32 bg-gray-100 border border-gray-300 flex items-center justify-center">
                                <svg class="w-12 h-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                </svg>
                            </div>
                        </div>

                        <!-- Детали -->
                        <div class="flex-1">
                            <h2 class="text-2xl font-light mb-4">{{ event.name }}</h2>
                            <p class="text-gray-600 mb-6 font-light">{{ event.description }}</p>

                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <div class="flex items-center gap-3">
                                    <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                    </svg>
                                    <div>
                                        <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Дата</div>
                                        <div class="font-medium">{{ formatDate(event.start_time) }}</div>
                                    </div>
                                </div>

                                <div class="flex items-center gap-3">
                                    <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                                    </svg>
                                    <div>
                                        <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Время</div>
                                        <div class="font-medium">{{ formatTime(event.start_time) }}</div>
                                    </div>
                                </div>

                                <div class="flex items-center gap-3">
                                    <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                                    </svg>
                                    <div>
                                        <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Длительность</div>
                                        <div class="font-medium">{{ event.duration }} минут</div>
                                    </div>
                                </div>

                                <div class="flex items-center gap-3">
                                    <svg class="w-5 h-5 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                                    </svg>
                                    <div>
                                        <div class="text-xs font-medium uppercase tracking-wider text-gray-500">Участники</div>
                                        <div class="font-medium">{{ registrations.length }}/{{ event.max_attendees }}</div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Поиск -->
                <form @submit.prevent="handleSearch" class="mb-12">
                    <div class="flex flex-col sm:flex-row gap-4">
                        <div class="flex-1 relative">
                            <div class="absolute inset-y-0 left-0 pl-4 flex items-center pointer-events-none">
                                <svg class="w-5 h-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
                                </svg>
                            </div>
                            <TextInput
                                type="text"
                                v-model="searchForm.query"
                                placeholder="Поиск по коду или ФИО..."
                                class="pl-12 w-full"
                            />
                        </div>
                        <div class="flex gap-3">
                            <PrimaryButton
                                class="px-6 py-3 text-sm font-medium tracking-widest uppercase"
                            >
                                Поиск
                            </PrimaryButton>
                            <button
                                v-if="searchForm.query"
                                type="button"
                                @click="searchForm.query = ''"
                                class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-gray-300 hover:border-black hover:text-black transition-colors duration-200"
                            >
                                Сбросить
                            </button>
                        </div>
                    </div>
                </form>

                <!-- Список регистраций -->
                <div v-if="filteredRegistrations.length > 0" class="space-y-4 mb-12">
                    <div
                        v-for="registration in filteredRegistrations"
                        :key="registration.id"
                        class="border border-gray-200 p-6 hover:bg-gray-50 transition-colors duration-200"
                    >
                        <div class="flex flex-col md:flex-row md:items-center justify-between gap-6">
                            <!-- Информация о пользователе -->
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
                                    <div class="absolute -bottom-1 -right-1 w-4 h-4 border-2 border-white"
                                        :class="attendanceStatus[registration.id] ? 'bg-black' : 'bg-gray-400'">
                                    </div>
                                </div>
                                <div>
                                    <h4 class="text-lg font-medium text-black mb-1">{{ registration.user.name }}</h4>
                                    <p class="text-gray-600 text-sm mb-2">{{ registration.user.email }}</p>
                                    <p class="text-gray-500 text-xs font-medium tracking-wider uppercase">
                                        Код: <span class="font-bold">{{ registration.confirmation_code }}</span>
                                    </p>
                                </div>
                            </div>

                            <!-- Статус и кнопка -->
                            <div class="flex items-center gap-4">
                                <span
                                    :class="[
                                        'px-3 py-1 text-xs font-medium tracking-wider uppercase border',
                                        attendanceStatus[registration.id]
                                            ? 'border-black text-black'
                                            : 'border-gray-400 text-gray-400'
                                    ]"
                                >
                                    {{ attendanceStatus[registration.id] ? 'Посетил' : 'Не посетил' }}
                                </span>

                                <button
                                    @click="toggleAttendance(registration.id, attendanceStatus[registration.id])"
                                    type="button"
                                    :class="[
                                        'px-6 py-2 text-sm font-medium tracking-widest uppercase border transition-colors duration-200',
                                        attendanceStatus[registration.id]
                                            ? 'border-black text-white bg-black hover:bg-gray-900'
                                            : 'border-black text-black hover:bg-black hover:text-white'
                                    ]"
                                >
                                    {{ attendanceStatus[registration.id] ? 'Отменить' : 'Отметить' }}
                                </button>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Пустой список -->
                <div v-else class="text-center py-16 border border-gray-200 mb-12">
                    <div class="max-w-md mx-auto">
                        <div class="w-16 h-16 mx-auto mb-4 bg-gray-50 border border-gray-300 flex items-center justify-center">
                            <svg class="w-8 h-8 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />
                            </svg>
                        </div>
                        <h3 class="text-lg font-medium text-black mb-3">
                            {{ searchForm.query ? 'Участники не найдены' : 'Нет зарегистрированных участников' }}
                        </h3>
                        <p class="text-gray-600 font-light">
                            {{ searchForm.query ? 'Попробуйте изменить поисковый запрос' : 'На это мероприятие еще никто не зарегистрировался.' }}
                        </p>
                    </div>
                </div>

                <!-- Статистика -->
                <div v-if="registrations.length > 0" class="border-t border-gray-200 pt-12">
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class="text-center p-6 border border-gray-200">
                            <div class="text-4xl font-light text-black mb-2">{{ registrations.length }}</div>
                            <div class="text-sm font-medium tracking-wider uppercase text-gray-500">Всего зарегистрировано</div>
                        </div>
                        <div class="text-center p-6 border border-black">
                            <div class="text-4xl font-light text-black mb-2">
                                {{ Object.values(attendanceStatus).filter(status => status).length }}
                            </div>
                            <div class="text-sm font-medium tracking-wider uppercase text-gray-500">Посетили мероприятие</div>
                        </div>
                        <div class="text-center p-6 border border-gray-200">
                            <div class="text-4xl font-light text-black mb-2">
                                {{ Object.values(attendanceStatus).filter(status => !status).length }}
                            </div>
                            <div class="text-sm font-medium tracking-wider uppercase text-gray-500">Не посетили</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AdminOrganizerLayout>
</template>
