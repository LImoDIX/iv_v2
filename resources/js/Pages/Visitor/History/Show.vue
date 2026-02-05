<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head } from '@inertiajs/vue3';

const props = defineProps({
    event: Object,
    attendance: Object,
});

const getImageUrl = (imagePath) => {
    if (!imagePath) return null;
    if (imagePath.startsWith('http')) return imagePath;
    if (imagePath.startsWith('storage/')) return `/${imagePath}`;
    return `/storage/${imagePath}`;
};
</script>

<template>
    <Head :title="event.name" />

    <AuthenticatedLayout>
        <div class="min-h-screen bg-white text-black pt-20">
            <div class="container mx-auto px-6 lg:px-8 py-8">
                <!-- Breadcrumbs -->
                <div class="mb-8">
                    <nav class="text-sm">
                        <ol class="flex items-center space-x-2">
                            <li>
                                <a href="/" class="text-gray-500 hover:text-black transition-colors duration-200">Главная</a>
                            </li>
                            <li class="flex items-center space-x-2">
                                <span class="text-gray-400">/</span>
                                <a :href="route('visitor.history')" class="text-gray-500 hover:text-black transition-colors duration-200">История</a>
                            </li>
                            <li class="flex items-center space-x-2">
                                <span class="text-gray-400">/</span>
                                <span class="text-black font-medium truncate max-w-xs">{{ event.name }}</span>
                            </li>
                        </ol>
                    </nav>
                </div>

                <!-- Main Content -->
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-12">
                    <!-- Left Column -->
                    <div class="lg:col-span-2">
                        <!-- Event Image -->
                        <div class="mb-8">
                            <div class="relative overflow-hidden bg-gray-50 aspect-video">
                                <img
                                    v-if="event.photo_path"
                                    :src="getImageUrl(event.photo_path)"
                                    :alt="event.name"
                                    class="w-full h-full object-cover"
                                />
                                <div v-else class="w-full h-full flex items-center justify-center">
                                    <div class="text-center">
                                        <div class="w-20 h-20 bg-black text-white flex items-center justify-center mx-auto mb-4">
                                            <span class="text-lg font-light">IAT</span>
                                        </div>
                                        <p class="text-gray-500 text-sm font-light">Изображение мероприятия</p>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Event Title -->
                        <div class="mb-8">
                            <h1 class="text-4xl font-light tracking-tight mb-4">{{ event.name }}</h1>
                            <div class="w-20 h-px bg-black mb-6"></div>
                        </div>

                        <!-- Description -->
                        <div class="mb-12">
                            <h2 class="text-lg font-medium tracking-wide uppercase mb-4">Описание</h2>
                            <p class="text-gray-600 font-light leading-relaxed text-lg">
                                {{ event.description || 'Описание отсутствует' }}
                            </p>
                        </div>

                        <!-- Event Details Grid -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-12">
                            <!-- Category -->
                            <div class="border border-gray-200 p-6">
                                <div class="flex items-center mb-4">
                                    <div class="w-10 h-10 bg-black flex items-center justify-center mr-4">
                                        <span class="text-white text-sm font-light">CT</span>
                                    </div>
                                    <h3 class="text-lg font-medium">Категория</h3>
                                </div>
                                <p class="text-gray-600 font-light" v-if="event.category">
                                    {{ event.category.name }}
                                </p>
                                <p class="text-gray-400 font-light italic" v-else>
                                    Не указана
                                </p>
                            </div>

                            <!-- Organizer -->
                            <div class="border border-gray-200 p-6">
                                <div class="flex items-center mb-4">
                                    <div class="w-10 h-10 bg-black flex items-center justify-center mr-4">
                                        <span class="text-white text-sm font-light">OG</span>
                                    </div>
                                    <h3 class="text-lg font-medium">Организатор</h3>
                                </div>
                                <div class="flex items-center">
                                    <div class="w-12 h-12 rounded-full overflow-hidden border border-gray-300 mr-4">
                                        <img
                                            v-if="event.organizer.profile_photo_path"
                                            :src="getImageUrl(event.organizer.profile_photo_path)"
                                            :alt="event.organizer.name"
                                            class="w-full h-full object-cover"
                                        />
                                        <div v-else class="w-full h-full bg-gray-100 flex items-center justify-center">
                                            <span class="text-sm font-medium text-black">
                                                {{ event.organizer.name.charAt(0).toUpperCase() }}
                                            </span>
                                        </div>
                                    </div>
                                    <span class="text-gray-600 font-light">{{ event.organizer.name }}</span>
                                </div>
                            </div>

                            <!-- Date & Time -->
                            <div class="border border-gray-200 p-6">
                                <div class="flex items-center mb-4">
                                    <div class="w-10 h-10 bg-black flex items-center justify-center mr-4">
                                        <span class="text-white text-sm font-light">DT</span>
                                    </div>
                                    <h3 class="text-lg font-medium">Дата и время</h3>
                                </div>
                                <p class="text-gray-600 font-light">
                                    {{ new Date(event.start_time).toLocaleString('ru-RU', {
                                        weekday: 'long',
                                        year: 'numeric',
                                        month: 'long',
                                        day: 'numeric',
                                        hour: '2-digit',
                                        minute: '2-digit'
                                    }) }}
                                </p>
                            </div>

                            <!-- Duration -->
                            <div class="border border-gray-200 p-6">
                                <div class="flex items-center mb-4">
                                    <div class="w-10 h-10 bg-black flex items-center justify-center mr-4">
                                        <span class="text-white text-sm font-light">DR</span>
                                    </div>
                                    <h3 class="text-lg font-medium">Продолжительность</h3>
                                </div>
                                <p class="text-gray-600 font-light">{{ event.duration }} минут</p>
                            </div>
                        </div>
                    </div>

                    <!-- Right Column -->
                    <div class="lg:col-span-1">
                        <div class="border border-gray-200 p-8 sticky top-24">
                            <h3 class="text-lg font-medium tracking-wide uppercase mb-6">Информация о посещении</h3>

                            <div class="space-y-6">
                                <!-- Status -->
                                <div class="pb-6 border-b border-gray-100">
                                    <div class="flex justify-between items-center mb-2">
                                        <span class="text-sm font-light text-gray-500">Статус:</span>
                                        <span class="text-xs font-medium tracking-wide uppercase px-3 py-1 bg-black text-white">
                                            Завершено
                                        </span>
                                    </div>
                                    <div class="flex justify-between items-center">
                                        <span class="text-sm font-light text-gray-500">Дата посещения:</span>
                                        <span class="text-sm font-medium text-black">
                                            {{ new Date(attendance.attended_at).toLocaleDateString('ru-RU') }}
                                        </span>
                                    </div>
                                </div>

                                <!-- Back Button -->
                                <div>
                                    <a
                                        :href="route('visitor.history')"
                                        class="block w-full px-6 py-4 text-sm font-medium tracking-wide uppercase text-center border border-black text-black hover:bg-black hover:text-white transition-colors duration-300"
                                    >
                                        Назад к истории
                                    </a>
                                </div>

                                <!-- Stats -->
                                <div class="pt-6 border-t border-gray-100">
                                    <h4 class="text-sm font-medium tracking-wide uppercase mb-4">Статистика</h4>
                                    <div class="grid grid-cols-2 gap-4">
                                        <div class="text-center">
                                            <div class="text-2xl font-light mb-1">1</div>
                                            <div class="text-xs font-light text-gray-500">Посещение</div>
                                        </div>
                                        <div class="text-center">
                                            <div class="text-2xl font-light mb-1">100%</div>
                                            <div class="text-xs font-light text-gray-500">Присутствие</div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
