<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link } from '@inertiajs/vue3';

defineProps({
    attendances: {
        type: Object,
        default: () => ({})
    }
});
</script>

<template>
    <Head title="История посещений" />

    <AuthenticatedLayout>
        <div class="min-h-screen bg-white text-black pt-20">
            <div class="container mx-auto px-6 lg:px-8 py-8">
                <!-- Header -->
                <div class="text-center mb-12">
                    <div class="inline-block mb-6">
                        <span class="text-xs font-medium tracking-widest uppercase text-gray-500 border-b border-gray-300 pb-1">
                            История посещений
                        </span>
                    </div>
                    <h1 class="text-4xl md:text-5xl font-light tracking-tight mb-6">
                        Ваша история
                    </h1>
                    <p class="text-gray-600 text-lg font-light max-w-2xl mx-auto mb-8">
                        Все мероприятия, которые вы уже посетили в Иркутском авиационном техникуме
                    </p>

                    <!-- Statistics -->
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 max-w-3xl mx-auto mb-8">
                        <div class="border border-gray-200 p-6 text-center">
                            <div class="text-3xl font-light mb-2">{{ attendances.data?.length || 0 }}</div>
                            <div class="text-sm font-light text-gray-500 tracking-wide uppercase">Всего посещений</div>
                        </div>
                        <div class="border border-gray-200 p-6 text-center">
                            <div class="text-3xl font-light mb-2">{{ attendances.data?.filter(a => a.has_rating)?.length || 0 }}</div>
                            <div class="text-sm font-light text-gray-500 tracking-wide uppercase">Оценено</div>
                        </div>
                        <div class="border border-gray-200 p-6 text-center">
                            <div class="text-3xl font-light mb-2">{{ attendances.data?.filter(a => !a.has_rating && a.event.is_completed)?.length || 0 }}</div>
                            <div class="text-sm font-light text-gray-500 tracking-wide uppercase">Ждут оценки</div>
                        </div>
                    </div>
                </div>

                <!-- Profile Button -->
                <div class="flex justify-end mb-8">
                    <Link
                        :href="route('profile.visitor')"
                        class="px-6 py-3 text-sm font-medium tracking-wide uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300"
                    >
                        Перейти в профиль →
                    </Link>
                </div>

                <!-- Attendance Cards -->
                <div v-if="attendances.data && attendances.data.length > 0" class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <div
                        v-for="attendance in attendances.data"
                        :key="attendance.id"
                        class="border border-gray-200 group hover:border-black transition-colors duration-300"
                    >
                        <!-- Header -->
                        <div class="p-6 border-b border-gray-200">
                            <div class="flex justify-between items-start mb-4">
                                <h3 class="text-lg font-medium flex-1 pr-4 line-clamp-2">
                                    {{ attendance.event.name }}
                                </h3>
                                <span
                                    class="text-xs font-medium tracking-wide uppercase px-3 py-1"
                                    :class="attendance.has_rating
                                        ? 'bg-black text-white'
                                        : 'bg-gray-100 text-gray-600'"
                                >
                                    {{ attendance.has_rating ? 'Оценено' : 'Завершено' }}
                                </span>
                            </div>
                        </div>

                        <!-- Dates -->
                        <div class="p-6">
                            <div class="space-y-4 mb-6">
                                <div class="flex items-center">
                                    <div class="w-8 h-8 bg-gray-100 flex items-center justify-center mr-3">
                                        <span class="text-xs font-light">DT</span>
                                    </div>
                                    <div>
                                        <div class="text-xs font-light text-gray-500 uppercase">Дата события</div>
                                        <div class="text-sm font-light">{{ new Date(attendance.event.start_time).toLocaleString('ru-RU') }}</div>
                                    </div>
                                </div>
                                <div class="flex items-center">
                                    <div class="w-8 h-8 bg-gray-100 flex items-center justify-center mr-3">
                                        <span class="text-xs font-light">AT</span>
                                    </div>
                                    <div>
                                        <div class="text-xs font-light text-gray-500 uppercase">Посещение</div>
                                        <div class="text-sm font-light">{{ new Date(attendance.attended_at).toLocaleString('ru-RU') }}</div>
                                    </div>
                                </div>
                            </div>

                            <!-- Buttons -->
                            <div class="flex gap-3">
                                <Link
                                    :href="route('visitor.history.show', attendance.event.id)"
                                    class="flex-1 px-4 py-2 text-sm font-medium tracking-wide uppercase border border-black text-black hover:bg-black hover:text-white transition-colors duration-300 text-center"
                                >
                                    Подробнее
                                </Link>

                                <Link
                                    v-if="!attendance.has_rating && attendance.event.is_completed"
                                    :href="route('visitor.events.rate', attendance.event.id)"
                                    class="flex-1 px-4 py-2 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300 text-center"
                                >
                                    Оценить
                                </Link>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Empty State -->
                <div v-else class="text-center py-16">
                    <div class="w-24 h-24 bg-gray-100 flex items-center justify-center mx-auto mb-6">
                        <span class="text-2xl font-light text-black">∅</span>
                    </div>
                    <h3 class="text-2xl font-light mb-4">История пуста</h3>
                    <p class="text-gray-600 font-light mb-8 max-w-md mx-auto">
                        Вы еще не посетили ни одного мероприятия. Самое время начать!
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
