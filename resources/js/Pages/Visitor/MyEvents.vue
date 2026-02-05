<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link } from '@inertiajs/vue3';

const props = defineProps({
    registrations: Object,
});

const getImageUrl = (imagePath) => {
    if (!imagePath) return null;
    if (imagePath.startsWith('http')) return imagePath;
    if (imagePath.startsWith('storage/')) return `/${imagePath}`;
    return `/storage/${imagePath}`;
};
</script>

<template>
    <Head title="Мои мероприятия" />

    <AuthenticatedLayout>
        <div class="min-h-screen bg-white text-black pt-20">
            <div class="container mx-auto px-6 lg:px-8 py-8">
                <!-- Header -->
                <div class="text-center mb-12">
                    <div class="inline-block mb-6">
                        <span class="text-xs font-medium tracking-widest uppercase text-gray-500 border-b border-gray-300 pb-1">
                            Мои мероприятия
                        </span>
                    </div>
                    <h1 class="text-4xl md:text-5xl font-light tracking-tight mb-6">
                        Ваши регистрации
                    </h1>
                    <p class="text-gray-600 text-lg font-light max-w-2xl mx-auto mb-8">
                        Все мероприятия, на которые вы зарегистрированы в Иркутском авиационном техникуме
                    </p>

                    <!-- Statistics -->
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 max-w-3xl mx-auto mb-8">
                        <div class="border border-gray-200 p-6 text-center">
                            <div class="text-3xl font-light mb-2">{{ registrations.data?.length || 0 }}</div>
                            <div class="text-sm font-light text-gray-500 tracking-wide uppercase">Всего регистраций</div>
                        </div>
                        <div class="border border-gray-200 p-6 text-center">
                            <div class="text-3xl font-light mb-2">{{ registrations.data?.filter(r => new Date(r.event.start_time) > new Date())?.length || 0 }}</div>
                            <div class="text-sm font-light text-gray-500 tracking-wide uppercase">Предстоящих</div>
                        </div>
                        <div class="border border-gray-200 p-6 text-center">
                            <div class="text-3xl font-light mb-2">{{ registrations.data?.filter(r => new Date(r.event.start_time) <= new Date())?.length || 0 }}</div>
                            <div class="text-sm font-light text-gray-500 tracking-wide uppercase">Прошедших</div>
                        </div>
                    </div>

                    <!-- Dashboard Button -->
                    <div class="flex justify-center">
                        <Link
                            :href="route('dashboard.visitor')"
                            class="px-6 py-3 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300"
                        >
                            На главную →
                        </Link>
                    </div>
                </div>

                <!-- Events Grid -->
                <div v-if="registrations.data.length > 0">
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
                        <div
                            v-for="registration in registrations.data"
                            :key="registration.id"
                            class="border border-gray-200 group hover:border-black transition-colors duration-300"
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

                                <!-- Date & Duration -->
                                <div class="flex justify-between text-sm mb-6">
                                    <div class="flex items-center">
                                        <span class="text-gray-500 font-light">
                                            {{ new Date(registration.event.start_time).toLocaleDateString('ru-RU') }}
                                        </span>
                                    </div>
                                    <div class="flex items-center">
                                        <span class="text-gray-500 font-light">
                                            {{ registration.event.duration }} мин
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

                    <!-- Pagination -->
                    <div class="flex justify-between items-center pt-8 border-t border-gray-200">
                        <div v-if="registrations.prev_page_url">
                            <Link
                                :href="registrations.prev_page_url"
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
                            Страница {{ registrations.current_page }} из {{ registrations.last_page }}
                        </div>

                        <div v-if="registrations.next_page_url">
                            <Link
                                :href="registrations.next_page_url"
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
                <div v-else class="text-center py-16">
                    <div class="w-24 h-24 bg-gray-100 flex items-center justify-center mx-auto mb-6">
                        <span class="text-2xl font-light text-black">✗</span>
                    </div>
                    <h3 class="text-2xl font-light mb-4">Регистраций нет</h3>
                    <p class="text-gray-600 font-light mb-8 max-w-md mx-auto">
                        Вы не зарегистрированы ни на одно мероприятие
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
