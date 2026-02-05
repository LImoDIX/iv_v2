<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link } from '@inertiajs/vue3';
import NewsBanner from '@/Components/NewsBanner.vue';

const props = defineProps({
    events: Object,
    registrations: Object,
    attendances: Object,
    news: Array,
});

const getImageUrl = (imagePath) => {
    if (!imagePath) return null;
    if (imagePath.startsWith('http')) return imagePath;
    if (imagePath.startsWith('storage/')) return `/${imagePath}`;
    return `/storage/${imagePath}`;
};

const daysUntilEvent = (eventDate) => {
    const today = new Date();
    const eventDay = new Date(eventDate);
    const diffTime = eventDay - today;
    const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
    return diffDays > 0 ? diffDays : 0;
};
</script>

<template>
    <Head title="Главная" />

    <AuthenticatedLayout>
        <div class="min-h-screen bg-white text-black pt-20">
            <div class="container mx-auto px-6 lg:px-8 py-8">
                <!-- News Banner -->
                <NewsBanner v-if="news && news.length > 0" :news="news" class="mb-12" />

                <!-- Welcome Section -->
                <div class="text-center mb-16">
                    <div class="inline-block mb-6">
                        <span class="text-xs font-medium tracking-widest uppercase text-gray-500 border-b border-gray-300 pb-1">
                            Добро пожаловать
                        </span>
                    </div>
                    <h1 class="text-5xl md:text-6xl font-light tracking-tight mb-6">
                        <span class="block">Привет,</span>
                        <span class="block font-normal">{{ $page.props.auth.user.name }}</span>
                    </h1>
                    <p class="text-gray-600 text-lg font-light max-w-2xl mx-auto mb-12">
                        Открывайте новые возможности и становитесь частью событий техникума
                    </p>

                    <!-- Statistics -->
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 max-w-3xl mx-auto mb-12">
                        <div class="border border-gray-200 p-6 text-center">
                            <div class="text-3xl font-light mb-2">{{ registrations.data.length }}</div>
                            <div class="text-sm font-light text-gray-500 tracking-wide uppercase">Мои регистрации</div>
                        </div>
                        <div class="border border-gray-200 p-6 text-center">
                            <div class="text-3xl font-light mb-2">{{ attendances?.length || 0 }}</div>
                            <div class="text-sm font-light text-gray-500 tracking-wide uppercase">Посещено событий</div>
                        </div>
                        <div class="border border-gray-200 p-6 text-center">
                            <div class="text-3xl font-light mb-2">{{ events.data.length }}</div>
                            <div class="text-sm font-light text-gray-500 tracking-wide uppercase">Доступно сейчас</div>
                        </div>
                    </div>
                </div>

                <!-- My Events Section -->
                <div v-if="registrations.data.length > 0" class="mb-16">
                    <div class="flex flex-col md:flex-row md:items-center justify-between gap-6 mb-8">
                        <div class="flex items-center gap-4">
                            <div class="w-12 h-12 bg-black text-white flex items-center justify-center">
                                <span class="text-sm font-light">ME</span>
                            </div>
                            <div>
                                <h2 class="text-2xl font-light">Мои мероприятия</h2>
                                <p class="text-gray-600 text-sm font-light">События, на которые вы зарегистрированы</p>
                            </div>
                        </div>
                        <Link
                            :href="route('visitor.events.index')"
                            class="px-6 py-3 text-sm font-medium tracking-wide uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300"
                        >
                            Все мероприятия →
                        </Link>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                        <div
                            v-for="registration in registrations.data.slice(0, 3)"
                            :key="registration.id"
                            class="group border border-gray-200 hover:border-black transition-colors duration-300"
                        >
                            <!-- Event Image -->
                            <div class="relative overflow-hidden bg-gray-50 aspect-video">
                                <img
                                    v-if="registration.event.photo_path"
                                    :src="getImageUrl(registration.event.photo_path)"
                                    :alt="registration.event.name"
                                    class="w-full h-full object-cover"
                                />
                                <div class="absolute top-4 right-4">
                                    <span class="text-xs font-medium tracking-wide uppercase px-3 py-1 bg-black text-white">
                                        Зарегистрирован
                                    </span>
                                </div>
                            </div>

                            <!-- Event Content -->
                            <div class="p-6">
                                <h3 class="text-lg font-medium mb-3 line-clamp-2">{{ registration.event.name }}</h3>
                                <p class="text-gray-600 text-sm font-light mb-4 line-clamp-2">
                                    {{ registration.event.description }}
                                </p>

                                <!-- Organizer -->
                                <div class="flex items-center mb-4">
                                    <div class="w-8 h-8 rounded-full overflow-hidden border border-gray-300 mr-3">
                                        <img
                                            v-if="registration.event.organizer.profile_photo_path"
                                            :src="getImageUrl(registration.event.organizer.profile_photo_path)"
                                            :alt="registration.event.organizer.name"
                                            class="w-full h-full object-cover"
                                        />
                                        <div v-else class="w-full h-full bg-gray-100 flex items-center justify-center">
                                            <span class="text-xs font-medium text-black">
                                                {{ registration.event.organizer.name.charAt(0).toUpperCase() }}
                                            </span>
                                        </div>
                                    </div>
                                    <span class="text-sm font-light text-gray-600">{{ registration.event.organizer.name }}</span>
                                </div>

                                <!-- Date & Days -->
                                <div class="flex justify-between text-sm mb-6">
                                    <div class="flex items-center">
                                        <span class="text-gray-500 font-light">
                                            {{ new Date(registration.event.start_time).toLocaleDateString('ru-RU') }}
                                        </span>
                                    </div>
                                    <div class="flex items-center">
                                        <span class="text-gray-500 font-light">
                                            Через {{ daysUntilEvent(registration.event.start_time) }} дней
                                        </span>
                                    </div>
                                </div>

                                <!-- Actions -->
                                <div class="flex gap-3">
                                    <Link
                                        :href="route('visitor.events.show', registration.event.id)"
                                        class="flex-1 px-4 py-2 text-sm font-medium tracking-wide uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300 text-center"
                                    >
                                        Подробнее
                                    </Link>

                                    <form
                                        v-if="new Date(registration.event.start_time) > new Date()"
                                        @submit.prevent="$event.target.submit()"
                                        :action="route('visitor.events.cancel-registration', registration.event.id)"
                                        method="post"
                                        class="flex-1"
                                    >
                                        <input type="hidden" name="_method" value="delete">
                                        <input type="hidden" name="_token" :value="$page.props.csrf_token">
                                        <button
                                            type="submit"
                                            class="w-full px-4 py-2 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300"
                                            onclick="return confirm('Вы уверены, что хотите отменить регистрацию на это мероприятие?')"
                                        >
                                            Отменить
                                        </button>
                                    </form>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- New Events Section -->
                <div class="mb-16">
                    <div class="flex flex-col md:flex-row md:items-center justify-between gap-6 mb-8">
                        <div class="flex items-center gap-4">
                            <div class="w-12 h-12 bg-black text-white flex items-center justify-center">
                                <span class="text-sm font-light">NE</span>
                            </div>
                            <div>
                                <h2 class="text-2xl font-light">Новые мероприятия</h2>
                                <p class="text-gray-600 text-sm font-light">Откройте для себя интересные события</p>
                            </div>
                        </div>
                    </div>

                    <div v-if="events.data.length > 0" class="grid grid-cols-1 md:grid-cols-3 gap-8">
                        <div
                            v-for="event in events.data.slice(0, 3)"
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
                                <div v-if="event.user_registered" class="absolute top-4 right-4">
                                    <span class="text-xs font-medium tracking-wide uppercase px-3 py-1 bg-black text-white">
                                        Вы записаны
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

                                <!-- Date & Duration -->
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
                                <div class="flex gap-3">
                                    <Link
                                        :href="route('visitor.events.show', event.id)"
                                        class="flex-1 px-4 py-2 text-sm font-medium tracking-wide uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300 text-center"
                                    >
                                        Подробнее
                                    </Link>

                                    <form
                                        v-if="event.user_registered && new Date(event.start_time) > new Date()"
                                        @submit.prevent="$event.target.submit()"
                                        :action="route('visitor.events.cancel-registration', event.id)"
                                        method="post"
                                        class="flex-1"
                                    >
                                        <input type="hidden" name="_method" value="delete">
                                        <input type="hidden" name="_token" :value="$page.props.csrf_token">
                                        <button
                                            type="submit"
                                            class="w-full px-4 py-2 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300"
                                            onclick="return confirm('Вы уверены, что хотите отменить регистрацию на это мероприятие?')"
                                        >
                                            Отменить
                                        </button>
                                    </form>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- View All Button -->
                    <div class="text-center mt-8">
                        <Link
                            :href="route('visitor.events.index')"
                            class="inline-block px-8 py-4 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300"
                        >
                            Посмотреть все мероприятия
                        </Link>
                    </div>
                </div>

                <!-- Empty State -->
                <div v-if="registrations.data.length === 0" class="text-center py-16">
                    <div class="w-24 h-24 bg-gray-100 flex items-center justify-center mx-auto mb-6">
                        <span class="text-2xl font-light text-black">+</span>
                    </div>
                    <h3 class="text-2xl font-light mb-4">Начните участвовать!</h3>
                    <p class="text-gray-600 font-light mb-8 max-w-md mx-auto">
                        Зарегистрируйтесь на мероприятия, чтобы увидеть их здесь
                    </p>
                    <Link
                        :href="route('visitor.events.index')"
                        class="inline-block px-8 py-4 text-sm font-medium tracking-widest uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300"
                    >
                        Найти мероприятия
                    </Link>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
