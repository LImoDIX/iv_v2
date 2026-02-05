<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';

const props = defineProps({
    event: Object,
});

const form = useForm({
    rating: null,
});

const submit = () => {
    form.post(route('visitor.events.rate', props.event.id));
};
</script>

<template>
    <Head :title="`Оценка: ${event.name}`" />

    <AuthenticatedLayout>
        <div class="min-h-screen bg-white text-black pt-20">
            <div class="container mx-auto px-6 lg:px-8 py-12">
                <div class="max-w-2xl mx-auto">
                    <!-- Breadcrumbs -->
                    <div class="mb-8">
                        <nav class="text-sm">
                            <ol class="flex items-center space-x-2">
                                <li>
                                    <Link :href="route('dashboard.visitor')" class="text-gray-500 hover:text-black transition-colors duration-200">
                                        Главная
                                    </Link>
                                </li>
                                <li class="flex items-center space-x-2">
                                    <span class="text-gray-400">/</span>
                                    <Link :href="route('visitor.history')" class="text-gray-500 hover:text-black transition-colors duration-200">
                                        История
                                    </Link>
                                </li>
                                <li class="flex items-center space-x-2">
                                    <span class="text-gray-400">/</span>
                                    <Link :href="route('visitor.history.show', event.id)" class="text-gray-500 hover:text-black transition-colors duration-200 truncate max-w-xs">
                                        {{ event.name }}
                                    </Link>
                                </li>
                                <li class="flex items-center space-x-2">
                                    <span class="text-gray-400">/</span>
                                    <span class="text-black font-medium">Оценка</span>
                                </li>
                            </ol>
                        </nav>
                    </div>

                    <!-- Page Header -->
                    <div class="text-center mb-12">
                        <h1 class="text-4xl font-light tracking-tight mb-4">Оценка мероприятия</h1>
                        <div class="w-20 h-px bg-black mx-auto mb-6"></div>
                        <p class="text-gray-600 font-light">
                            Поделитесь своим мнением о мероприятии
                        </p>
                    </div>

                    <!-- Event Information -->
                    <div class="border border-gray-200 p-8 mb-12">
                        <div class="flex items-center mb-6">
                            <div class="w-12 h-12 bg-black text-white flex items-center justify-center mr-4">
                                <span class="text-sm font-light">EV</span>
                            </div>
                            <h2 class="text-lg font-medium">Мероприятие</h2>
                        </div>
                        <h3 class="text-2xl font-light mb-4">{{ event.name }}</h3>
                        <div class="text-sm text-gray-500 font-light">
                            {{ new Date(event.start_time).toLocaleString('ru-RU') }}
                        </div>
                    </div>

                    <!-- Rating Selection -->
                    <div class="border border-gray-200 p-8 mb-12">
                        <h3 class="text-xl font-light text-center mb-8">Как вам мероприятие?</h3>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-8">
                            <!-- Like -->
                            <button
                                type="button"
                                @click="form.rating = 1"
                                :class="[
                                    'py-8 px-6 border text-center transition-colors duration-300',
                                    form.rating === 1
                                        ? 'border-black bg-black text-white'
                                        : 'border-gray-300 text-gray-600 hover:border-black hover:text-black'
                                ]"
                            >
                                <div class="text-4xl mb-4">👍</div>
                                <div class="text-sm font-medium tracking-wide uppercase">Понравилось</div>
                            </button>

                            <!-- Dislike -->
                            <button
                                type="button"
                                @click="form.rating = -1"
                                :class="[
                                    'py-8 px-6 border text-center transition-colors duration-300',
                                    form.rating === -1
                                        ? 'border-black bg-black text-white'
                                        : 'border-gray-300 text-gray-600 hover:border-black hover:text-black'
                                ]"
                            >
                                <div class="text-4xl mb-4">👎</div>
                                <div class="text-sm font-medium tracking-wide uppercase">Не понравилось</div>
                            </button>
                        </div>

                        <!-- Selection Indicator -->
                        <div v-if="form.rating !== null" class="text-center">
                            <div class="inline-flex items-center gap-3 px-6 py-3 border border-black">
                                <div class="w-5 h-5 bg-black text-white flex items-center justify-center">
                                    <span class="text-xs font-light">✓</span>
                                </div>
                                <span class="text-sm font-medium">
                                    {{ form.rating === 1 ? 'Вы выбрали "Понравилось"' : 'Вы выбрали "Не понравилось"' }}
                                </span>
                            </div>
                        </div>
                    </div>

                    <!-- Action Buttons -->
                    <div class="space-y-4">
                        <button
                            @click="submit"
                            :disabled="form.rating === null"
                            :class="[
                                'w-full px-8 py-4 text-sm font-medium tracking-widest uppercase border transition-colors duration-300',
                                form.rating !== null
                                    ? 'border-black text-black hover:bg-black hover:text-white'
                                    : 'border-gray-300 text-gray-400 cursor-not-allowed'
                            ]"
                        >
                            Отправить оценку
                        </button>

                        <div class="pt-8 border-t border-gray-200">
                            <Link
                                :href="route('visitor.history')"
                                class="block w-full px-8 py-4 text-sm font-medium tracking-widest uppercase text-center border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300"
                            >
                                Назад к истории
                            </Link>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
