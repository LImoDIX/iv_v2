<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, router } from '@inertiajs/vue3';
import { ref } from 'vue';

const props = defineProps({
    events: Object,
    query: String,
});

const searchQuery = ref(props.query || '');

const handleSearch = (e) => {
    e.preventDefault();
    if (searchQuery.value.trim()) {
        router.get(route('visitor.events.search', { query: searchQuery.value.trim() }));
    }
};

const resetSearch = () => {
    searchQuery.value = '';
    router.get(route('visitor.events.index'));
};

const getImageUrl = (imagePath) => {
    if (!imagePath) return null;
    if (imagePath.startsWith('http')) return imagePath;
    if (imagePath.startsWith('storage/')) return `/${imagePath}`;
    return `/storage/${imagePath}`;
};
</script>

<template>
    <Head title="Мероприятия" />

    <AuthenticatedLayout>
        <div class="min-h-screen bg-white text-black pt-20">
            <div class="container mx-auto px-6 lg:px-8 py-12">
                <!-- Header -->
                <div class="mb-12">
                    <div class="flex flex-col md:flex-row md:items-center justify-between gap-6 mb-8">
                        <div>
                            <div class="inline-block mb-4">
                                <span class="text-xs font-medium tracking-widest uppercase text-gray-500 border-b border-gray-300 pb-1">
                                    Каталог мероприятий
                                </span>
                            </div>
                            <h1 class="text-4xl md:text-5xl font-light tracking-tight mb-4">Мероприятия</h1>
                            <p class="text-gray-600 font-light text-lg max-w-2xl">
                                Откройте для себя увлекательные мероприятия и присоединяйтесь к сообществу
                            </p>
                        </div>
                        <Link
                            :href="route('dashboard.visitor')"
                            class="px-6 py-3 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300 self-start"
                        >
                            На главную →
                        </Link>
                    </div>
                </div>

                <!-- Search -->
                <form @submit="handleSearch" class="mb-12">
                    <div class="flex flex-col md:flex-row gap-4 max-w-3xl">
                        <div class="flex-1">
                            <div class="relative">
                                <input
                                    type="text"
                                    v-model="searchQuery"
                                    placeholder="Поиск мероприятий по названию..."
                                    class="w-full px-6 py-4 border border-gray-300 focus:border-black focus:ring-1 focus:ring-black outline-none transition-colors duration-200"
                                />
                                <button
                                    type="submit"
                                    class="absolute right-2 top-1/2 transform -translate-y-1/2 px-4 py-2 text-sm font-medium tracking-wide uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300"
                                >
                                    Найти
                                </button>
                            </div>
                        </div>
                        <button
                            type="button"
                            @click="resetSearch"
                            class="px-6 py-4 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300"
                        >
                            Сбросить
                        </button>
                    </div>
                </form>

                <!-- Events Grid -->
                <div v-if="events.data.length > 0">
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
                        <div
                            v-for="event in events.data"
                            :key="event.id"
                            class="group border border-gray-200 hover:border-black transition-colors duration-300"
                        >
                            <!-- Event Image -->
                            <div class="relative overflow-hidden bg-gray-50 aspect-video">
                                <img
                                    v-if="event.photo_path"
                                    :src="getImageUrl(event.photo_path)"
                                    :alt="event.name"
                                    class="w-full h-full object-cover"
                                />
                                <div v-else class="w-full h-full flex items-center justify-center">
                                    <div class="text-center">
                                        <div class="w-16 h-16 bg-black text-white flex items-center justify-center mx-auto mb-3">
                                            <span class="text-sm font-light">IAT</span>
                                        </div>
                                        <p class="text-xs font-light text-gray-500">Изображение мероприятия</p>
                                    </div>
                                </div>
                                <div v-if="event.user_registered" class="absolute top-4 right-4">
                                    <span class="text-xs font-medium tracking-wide uppercase px-3 py-1 bg-black text-white">
                                        Зарегистрирован
                                    </span>
                                </div>
                            </div>

                            <!-- Event Content -->
                            <div class="p-6">
                                <h3 class="text-lg font-medium mb-3 line-clamp-2">{{ event.name }}</h3>
                                <p class="text-gray-600 text-sm font-light mb-4 line-clamp-2">
                                    {{ event.description }}
                                </p>

                                <!-- Organizer -->
                                <div class="flex items-center mb-4">
                                    <div class="w-8 h-8 rounded-full overflow-hidden border border-gray-300 mr-3">
                                        <img
                                            v-if="event.organizer.profile_photo_path"
                                            :src="getImageUrl(event.organizer.profile_photo_path)"
                                            :alt="event.organizer.name"
                                            class="w-full h-full object-cover"
                                        />
                                        <div v-else class="w-full h-full bg-gray-100 flex items-center justify-center">
                                            <span class="text-xs font-medium text-black">
                                                {{ event.organizer.name.charAt(0).toUpperCase() }}
                                            </span>
                                        </div>
                                    </div>
                                    <span class="text-sm font-light text-gray-600">{{ event.organizer.name }}</span>
                                </div>

                                <!-- Event Details -->
                                <div class="flex justify-between text-sm mb-6">
                                    <div class="flex items-center">
                                        <span class="text-gray-500 font-light">
                                            {{ new Date(event.start_time).toLocaleDateString('ru-RU') }}
                                        </span>
                                    </div>
                                    <div class="flex items-center">
                                        <span class="text-gray-500 font-light">
                                            {{ event.duration }} мин
                                        </span>
                                    </div>
                                </div>

                                <!-- Actions -->
                                <div class="space-y-3">
                                    <Link
                                        :href="route('visitor.events.show', event.id)"
                                        class="block w-full px-4 py-3 text-sm font-medium tracking-wide uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300 text-center"
                                    >
                                        Подробнее
                                    </Link>

                                    <form
                                        v-if="event.user_registered && new Date(event.start_time) > new Date()"
                                        @submit.prevent="$event.target.submit()"
                                        :action="route('visitor.events.cancel-registration', event.id)"
                                        method="post"
                                    >
                                        <input type="hidden" name="_method" value="delete">
                                        <input type="hidden" name="_token" :value="$page.props.csrf_token">
                                        <button
                                            type="submit"
                                            class="w-full px-4 py-3 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300"
                                            onclick="return confirm('Вы уверены, что хотите отменить регистрацию на это мероприятие?')"
                                        >
                                            Отменить регистрацию
                                        </button>
                                    </form>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Pagination -->
                    <div class="flex justify-between items-center pt-8 border-t border-gray-200">
                        <div v-if="events.prev_page_url">
                            <Link
                                :href="events.prev_page_url"
                                class="px-6 py-3 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300"
                            >
                                ← Назад
                            </Link>
                        </div>
                        <div v-else>
                            <span class="px-6 py-3 text-sm font-medium tracking-wide uppercase border border-gray-200 text-gray-400">
                                ← Назад
                            </span>
                        </div>

                        <div class="text-sm font-light text-gray-500">
                            Страница {{ events.current_page }} из {{ events.last_page }}
                        </div>

                        <div v-if="events.next_page_url">
                            <Link
                                :href="events.next_page_url"
                                class="px-6 py-3 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300"
                            >
                                Вперед →
                            </Link>
                        </div>
                        <div v-else>
                            <span class="px-6 py-3 text-sm font-medium tracking-wide uppercase border border-gray-200 text-gray-400">
                                Вперед →
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Empty State -->
                <div v-else class="text-center py-20">
                    <div class="w-24 h-24 bg-gray-100 flex items-center justify-center mx-auto mb-6">
                        <span class="text-2xl font-light text-black">🔍</span>
                    </div>
                    <h3 class="text-2xl font-light mb-4">Мероприятия не найдены</h3>
                    <p class="text-gray-600 font-light mb-8 max-w-md mx-auto">
                        Попробуйте изменить параметры поиска или сбросить фильтры
                    </p>
                    <button
                        @click="resetSearch"
                        class="px-8 py-4 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300"
                    >
                        Сбросить поиск
                    </button>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
