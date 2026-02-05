<script setup>
import { Head, Link } from '@inertiajs/vue3';
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';

defineProps({
    users: Object,
    authUser: Object,
});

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

const confirmDelete = (message) => {
    return confirm(message);
};
</script>

<template>
    <Head title="Управление пользователями" />

    <AdminOrganizerLayout>
        <div class="min-h-screen bg-white py-8">
            <div class="max-w-7xl mx-auto sm:px-6 lg:px-8">
                <!-- Main Content -->
                <div class="border border-gray-200">
                    <div class="p-8">
                        <!-- Header -->
                        <div class="flex flex-col lg:flex-row items-start lg:items-center justify-between mb-8 gap-6">
                            <div class="flex items-center gap-4">
                                <Link
                                    :href="route('dashboard.admin')"
                                    class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-gray-600 hover:text-black border border-gray-300 hover:border-black transition-colors duration-300"
                                >
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
                                    </svg>
                                    Назад
                                </Link>
                                <div>
                                    <h2 class="text-3xl font-light tracking-tight text-black">Управление пользователями</h2>
                                    <p class="text-gray-600 mt-2 text-sm font-light">Всего пользователей: {{ users.total }}</p>
                                </div>
                            </div>
                            <Link
                                :href="route('admin.users.create')"
                                class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 transition-colors duration-300"
                            >
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4v16m8-8H4"></path>
                                </svg>
                                Добавить пользователя
                            </Link>
                        </div>

                        <!-- Users Table -->
                        <div v-if="users.data.length > 0" class="overflow-hidden border border-gray-200">
                            <table class="min-w-full divide-y divide-gray-200">
                                <thead class="bg-gray-50">
                                    <tr>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Пользователь</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Логин</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Роль</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Статус</th>
                                        <th class="px-4 py-3 text-left text-xs font-medium tracking-widest uppercase text-gray-500">Действия</th>
                                    </tr>
                                </thead>
                                <tbody class="bg-white divide-y divide-gray-200">
                                    <tr v-for="user in users.data" :key="user.id" class="hover:bg-gray-50 transition-colors group">
                                        <!-- User Info -->
                                        <td class="px-4 py-3">
                                            <div class="flex items-center gap-4">
                                                <div class="relative">
                                                    <div v-if="user.profile_photo_path" class="w-10 h-10 rounded-full overflow-hidden border border-gray-200">
                                                        <img
                                                            :src="getImageUrl(user.profile_photo_path)"
                                                            :alt="user.name"
                                                            class="w-full h-full object-cover"
                                                            @error="(e) => { e.target.style.display = 'none'; }"
                                                            loading="lazy"
                                                            width="40"
                                                            height="40"
                                                        >
                                                    </div>
                                                    <div v-else class="w-10 h-10 rounded-full bg-gray-100 flex items-center justify-center text-black font-medium border border-gray-200">
                                                        {{ user.name.charAt(0).toUpperCase() }}
                                                    </div>
                                                    <div class="absolute -bottom-1 -right-1 w-3 h-3 rounded-full border border-white"
                                                         :class="user.is_blocked ? 'bg-gray-400' : 'bg-gray-300'">
                                                    </div>
                                                </div>
                                                <div>
                                                    <span class="text-sm font-medium text-black block">{{ user.name }}</span>
                                                    <span class="text-xs text-gray-500">ID: {{ user.id }}</span>
                                                </div>
                                            </div>
                                        </td>

                                        <!-- Username -->
                                        <td class="px-4 py-3">
                                            <span class="text-sm text-gray-700">@{{ user.username }}</span>
                                        </td>

                                        <!-- Role -->
                                        <td class="px-4 py-3">
                                            <span
                                                :class="[
                                                    'px-2 py-1 inline-flex text-xs font-medium tracking-widest uppercase border',
                                                    user.role === 'admin' ? 'text-black border-gray-300' :
                                                    user.role === 'organizer' ? 'text-black border-gray-300' :
                                                    'text-black border-gray-300'
                                                ]"
                                            >
                                                {{ user.role === 'admin' ? 'Администратор' : user.role === 'organizer' ? 'Организатор' : 'Посетитель' }}
                                            </span>
                                        </td>

                                        <!-- Status -->
                                        <td class="px-4 py-3">
                                            <span
                                                :class="[
                                                    'px-2 py-1 inline-flex text-xs font-medium tracking-widest uppercase border',
                                                    user.is_blocked ? 'text-black border-gray-300' : 'text-black border-gray-300'
                                                ]"
                                            >
                                                {{ user.is_blocked ? 'Заблокирован' : 'Активен' }}
                                            </span>
                                        </td>

                                        <!-- Actions -->
                                        <td class="px-4 py-3">
                                            <div v-if="authUser && authUser.id !== user.id" class="flex flex-wrap gap-2">
                                                <Link
                                                    :href="route('admin.users.edit', user.id)"
                                                    class="inline-flex items-center gap-1 px-2 py-1 text-xs font-medium text-black hover:text-gray-700 transition-colors border border-gray-300 hover:border-black"
                                                >
                                                    <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path>
                                                    </svg>
                                                    Редакт.
                                                </Link>
                                                <Link
                                                    v-if="!user.is_blocked"
                                                    :href="route('admin.users.toggle-block', user.id)"
                                                    method="post"
                                                    as="button"
                                                    type="button"
                                                    class="inline-flex items-center gap-1 px-2 py-1 text-xs font-medium text-black hover:text-gray-700 transition-colors border border-gray-300 hover:border-black"
                                                >
                                                    <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
                                                    </svg>
                                                    Блок.
                                                </Link>
                                                <Link
                                                    v-else
                                                    :href="route('admin.users.toggle-block', user.id)"
                                                    method="post"
                                                    as="button"
                                                    type="button"
                                                    class="inline-flex items-center gap-1 px-2 py-1 text-xs font-medium text-black hover:text-gray-700 transition-colors border border-gray-300 hover:border-black"
                                                >
                                                    <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path>
                                                    </svg>
                                                    Разблок.
                                                </Link>
                                                <Link
                                                    :href="route('admin.users.destroy', user.id)"
                                                    method="delete"
                                                    as="button"
                                                    type="button"
                                                    class="inline-flex items-center gap-1 px-2 py-1 text-xs font-medium text-black hover:text-gray-700 transition-colors border border-gray-300 hover:border-black"
                                                    @click="confirmDelete('Вы уверены, что хотите удалить этого пользователя?')"
                                                >
                                                    <svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"></path>
                                                    </svg>
                                                    Удалить
                                                </Link>
                                            </div>
                                            <div v-else class="text-xs text-gray-500 italic">
                                                Недоступно
                                            </div>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>

                        <!-- No users -->
                        <div v-else class="text-center py-16">
                            <div class="max-w-md mx-auto">
                                <div class="w-12 h-12 mx-auto mb-6 bg-gray-50 flex items-center justify-center border border-gray-200">
                                    <svg class="w-6 h-6 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"></path>
                                    </svg>
                                </div>
                                <h3 class="text-xl font-light text-black mb-3">Пользователи не найдены</h3>
                                <p class="text-gray-600 text-sm font-light mb-8">Начните с добавления первого пользователя</p>
                                <Link
                                    :href="route('admin.users.create')"
                                    class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 transition-colors duration-300"
                                >
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4v16m8-8H4"></path>
                                    </svg>
                                    Добавить пользователя
                                </Link>
                            </div>
                        </div>

                        <!-- Pagination -->
                        <div v-if="users.data.length > 0" class="mt-8 flex flex-col sm:flex-row justify-between items-center gap-6">
                            <div class="flex items-center gap-4">
                                <div v-if="users.prev_page_url">
                                    <Link
                                        :href="users.prev_page_url"
                                        class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-black hover:text-white border border-black hover:bg-black transition-colors duration-300"
                                    >
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 19l-7-7 7-7"></path>
                                        </svg>
                                        Назад
                                    </Link>
                                </div>
                                <div v-else>
                                    <span class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium text-gray-400 border border-gray-300">
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M15 19l-7-7 7-7"></path>
                                        </svg>
                                        Назад
                                    </span>
                                </div>

                                <div class="text-sm text-gray-600 font-light">
                                    Страница <span class="font-medium text-black">{{ users.current_page }}</span> из <span class="font-medium text-black">{{ users.last_page }}</span>
                                </div>
                            </div>

                            <div v-if="users.next_page_url">
                                <Link
                                    :href="users.next_page_url"
                                    class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-black hover:text-white border border-black hover:bg-black transition-colors duration-300"
                                >
                                    Вперед
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5l7 7-7 7"></path>
                                    </svg>
                                </Link>
                            </div>
                            <div v-else>
                                <span class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium text-gray-400 border border-gray-300">
                                    Вперед
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M9 5l7 7-7 7"></path>
                                    </svg>
                                </span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AdminOrganizerLayout>
</template>
