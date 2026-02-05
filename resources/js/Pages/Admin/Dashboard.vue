<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { Link, usePage, Head } from '@inertiajs/vue3';
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';

const page = usePage();
const profilePhoto = ref(page.props.auth?.user?.profile_photo_path || null);
const profilePhotoPreview = ref(null);

const handleProfilePhotoUpdate = (event) => {
    profilePhotoPreview.value = event.detail.photoPath;
    profilePhoto.value = event.detail.photoPath;
};

onMounted(() => {
    window.addEventListener('profile-photo-updated', handleProfilePhotoUpdate);
});

onUnmounted(() => {
    window.removeEventListener('profile-photo-updated', handleProfilePhotoUpdate);
});
</script>

<template>
    <Head title="Панель администратора" />

    <AdminOrganizerLayout>
        <div class="min-h-screen bg-white py-8">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Welcome Section -->
                <div class="mb-12 text-center">
                    <div class="mx-auto max-w-3xl">
                        <h1 class="text-3xl sm:text-4xl font-light tracking-tight mb-6 text-black">
                            Добро пожаловать,
                            <span class="font-medium">{{ page.props.auth.user.name }}</span>!
                        </h1>
                        <p class="text-gray-600 mb-8 text-sm font-light max-w-2xl mx-auto leading-relaxed">
                            Обзор статистики и активности системы
                        </p>

                        <!-- Ссылки на новости -->
                        <div class="flex gap-4 justify-center flex-wrap">
                            <Link
                                :href="route('admin.news.index')"
                                class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 transition-colors duration-300"
                            >
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z"/>
                                </svg>
                                Управление новостями
                            </Link>
                            <Link
                                :href="route('admin.news.create')"
                                class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-black hover:text-white border border-black hover:bg-black transition-colors duration-300"
                            >
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 9v3m0 0v3m0-3h3m-3 0H9m12 0a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                </svg>
                                Создать новость
                            </Link>
                        </div>
                    </div>
                </div>

                <!-- Stats Cards -->
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-12">
                    <!-- Total Users -->
                    <div class="p-6 border border-gray-200 hover:border-black transition-colors duration-300 group text-center">
                        <div class="mb-4 flex justify-center">
                            <div class="w-12 h-12 border border-gray-200 flex items-center justify-center">
                                <svg class="h-6 w-6 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"/>
                                </svg>
                            </div>
                        </div>
                        <h4 class="text-lg font-medium mb-2 text-black">Всего пользователей</h4>
                        <p class="text-3xl font-light text-black">{{ page.props.stats.totalUsers }}</p>
                    </div>

                    <!-- Total Events -->
                    <div class="p-6 border border-gray-200 hover:border-black transition-colors duration-300 group text-center">
                        <div class="mb-4 flex justify-center">
                            <div class="w-12 h-12 border border-gray-200 flex items-center justify-center">
                                <svg class="h-6 w-6 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                                </svg>
                            </div>
                        </div>
                        <h4 class="text-lg font-medium mb-2 text-black">Всего мероприятий</h4>
                        <p class="text-3xl font-light text-black">{{ page.props.stats.totalEvents }}</p>
                    </div>

                    <!-- Blocked Users -->
                    <div class="p-6 border border-gray-200 hover:border-black transition-colors duration-300 group text-center">
                        <div class="mb-4 flex justify-center">
                            <div class="w-12 h-12 border border-gray-200 flex items-center justify-center">
                                <svg class="h-6 w-6 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M18.364 18.364A9 9 0 005.636 5.636m12.728 12.728A9 9 0 015.636 5.636m12.728 12.728L5.636 5.636"/>
                                </svg>
                            </div>
                        </div>
                        <h4 class="text-lg font-medium mb-2 text-black">Заблокированные</h4>
                        <p class="text-3xl font-light text-black">{{ page.props.stats.blockedUsers }}</p>
                    </div>

                    <!-- Active Events -->
                    <div class="p-6 border border-gray-200 hover:border-black transition-colors duration-300 group text-center">
                        <div class="mb-4 flex justify-center">
                            <div class="w-12 h-12 border border-gray-200 flex items-center justify-center">
                                <svg class="h-6 w-6 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                                </svg>
                            </div>
                        </div>
                        <h4 class="text-lg font-medium mb-2 text-black">Активные мероприятия</h4>
                        <p class="text-3xl font-light text-black">{{ page.props.stats.activeEvents }}</p>
                    </div>
                </div>

                <!-- Recent Activity -->
                <div class="grid grid-cols-1 xl:grid-cols-2 gap-8">
                    <!-- Recent Users -->
                    <div class="border border-gray-200 p-6 hover:border-black transition-colors duration-300 group">
                        <div class="flex items-center justify-between mb-6">
                            <div class="flex items-center gap-4">
                                <div class="w-10 h-10 border border-gray-200 flex items-center justify-center">
                                    <svg class="h-5 w-5 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"/>
                                    </svg>
                                </div>
                                <div>
                                    <h3 class="text-xl font-light text-black">Новые пользователи</h3>
                                    <p class="text-gray-600 text-sm font-light">{{ page.props.recentUsers.length }} новых</p>
                                </div>
                            </div>
                        </div>

                        <div class="space-y-4">
                            <div
                                v-for="user in page.props.recentUsers"
                                :key="user.id"
                                class="flex items-center gap-4 p-4 border border-gray-200 hover:border-black transition-colors duration-300"
                            >
                                <div class="relative">
                                    <div v-if="user.profile_photo_path" class="w-12 h-12 rounded-full overflow-hidden border border-gray-200">
                                        <img :src="`/storage/${user.profile_photo_path}`" :alt="user.name" class="w-full h-full object-cover">
                                    </div>
                                    <div v-else class="w-12 h-12 rounded-full bg-gray-100 flex items-center justify-center border border-gray-200">
                                        {{ user.name.charAt(0).toUpperCase() }}
                                    </div>
                                    <div class="absolute -bottom-1 -right-1 w-3 h-3 rounded-full border border-white"
                                         :class="[
                                             user.role === 'admin' ? 'bg-gray-400' :
                                             user.role === 'organizer' ? 'bg-gray-300' :
                                             'bg-gray-200'
                                         ]">
                                    </div>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <p class="font-medium text-sm text-black truncate">{{ user.name }}</p>
                                    <p class="text-gray-600 text-xs truncate">{{ user.email }}</p>
                                </div>
                                <span
                                    :class="[
                                        'px-2 py-1 inline-flex text-xs font-medium tracking-widest uppercase border',
                                        user.role === 'admin' ? 'text-black border-gray-300' :
                                        user.role === 'organizer' ? 'text-black border-gray-300' :
                                        'text-black border-gray-300'
                                    ]"
                                >
                                    {{ user.role === 'admin' ? 'Админ' : user.role === 'organizer' ? 'Организатор' : 'Посетитель' }}
                                </span>
                            </div>
                        </div>

                        <Link
                            :href="route('admin.users.index')"
                            class="mt-6 w-full px-4 py-3 text-sm font-medium tracking-widest uppercase text-black hover:text-white border border-black hover:bg-black transition-colors duration-300 flex items-center justify-center gap-2"
                        >
                            <span>Посмотреть всех пользователей</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5l7 7-7 7"/>
                            </svg>
                        </Link>
                    </div>

                    <!-- Recent Events -->
                    <div class="border border-gray-200 p-6 hover:border-black transition-colors duration-300 group">
                        <div class="flex items-center justify-between mb-6">
                            <div class="flex items-center gap-4">
                                <div class="w-10 h-10 border border-gray-200 flex items-center justify-center">
                                    <svg class="h-5 w-5 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                                    </svg>
                                </div>
                                <div>
                                    <h3 class="text-xl font-light text-black">Новые мероприятия</h3>
                                    <p class="text-gray-600 text-sm font-light">{{ page.props.recentEvents.length }} новых</p>
                                </div>
                            </div>
                        </div>

                        <div class="space-y-4">
                            <div
                                v-for="event in page.props.recentEvents"
                                :key="event.id"
                                class="flex items-center gap-4 p-4 border border-gray-200 hover:border-black transition-colors duration-300"
                            >
                                <div class="relative">
                                    <div v-if="event.photo_path" class="w-12 h-12 overflow-hidden border border-gray-200">
                                        <img :src="`/storage/${event.photo_path}`" :alt="event.name" class="w-full h-full object-cover">
                                    </div>
                                    <div v-else class="w-12 h-12 bg-gray-100 flex items-center justify-center border border-gray-200">
                                        <svg class="w-5 h-5 text-black" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                                        </svg>
                                    </div>
                                </div>
                                <div class="flex-1 min-w-0">
                                    <p class="font-medium text-sm text-black truncate">{{ event.name }}</p>
                                    <p class="text-gray-600 text-xs truncate">Организатор: {{ event.organizer.name }}</p>
                                </div>
                                <span class="px-2 py-1 inline-flex text-xs font-medium tracking-widest uppercase border text-black border-gray-300">
                                    Одобрено
                                </span>
                            </div>
                        </div>

                        <Link
                            :href="route('admin.events.index')"
                            class="mt-6 w-full px-4 py-3 text-sm font-medium tracking-widest uppercase text-black hover:text-white border border-black hover:bg-black transition-colors duration-300 flex items-center justify-center gap-2"
                        >
                            <span>Посмотреть все мероприятия</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5l7 7-7 7"/>
                            </svg>
                        </Link>
                    </div>
                </div>
            </div>
        </div>
    </AdminOrganizerLayout>
</template>
