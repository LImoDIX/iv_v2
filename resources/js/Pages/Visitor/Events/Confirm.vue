<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';

const props = defineProps({
    event: Object,
    user: Object,
});

const form = useForm({
    confirmed: false,
});
</script>

<template>
    <Head :title="`Подтверждение: ${event.name}`" />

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
                                    <Link :href="route('visitor.events.index')" class="text-gray-500 hover:text-black transition-colors duration-200">
                                        Мероприятия
                                    </Link>
                                </li>
                                <li class="flex items-center space-x-2">
                                    <span class="text-gray-400">/</span>
                                    <Link :href="route('visitor.events.show', event.id)" class="text-gray-500 hover:text-black transition-colors duration-200 truncate max-w-xs">
                                        {{ event.name }}
                                    </Link>
                                </li>
                                <li class="flex items-center space-x-2">
                                    <span class="text-gray-400">/</span>
                                    <span class="text-black font-medium">Подтверждение</span>
                                </li>
                            </ol>
                        </nav>
                    </div>

                    <!-- Page Header -->
                    <div class="text-center mb-12">
                        <h1 class="text-4xl font-light tracking-tight mb-4">Подтверждение регистрации</h1>
                        <div class="w-20 h-px bg-black mx-auto mb-6"></div>
                        <p class="text-gray-600 font-light">
                            Пожалуйста, подтвердите ваши данные для завершения регистрации
                        </p>
                    </div>

                    <!-- Event Information -->
                    <div class="border border-gray-200 p-8 mb-8">
                        <div class="flex items-center mb-6">
                            <div class="w-12 h-12 bg-black text-white flex items-center justify-center mr-4">
                                <span class="text-sm font-light">EV</span>
                            </div>
                            <h2 class="text-lg font-medium">Мероприятие</h2>
                        </div>
                        <h3 class="text-2xl font-light mb-4">{{ event.name }}</h3>
                        <div class="text-sm text-gray-500 font-light">
                            {{ new Date(event.start_time).toLocaleString('ru-RU') }} • {{ event.duration }} минут
                        </div>
                    </div>

                    <!-- User Information -->
                    <div class="border border-gray-200 p-8 mb-8">
                        <div class="flex items-center mb-6">
                            <div class="w-12 h-12 bg-black text-white flex items-center justify-center mr-4">
                                <span class="text-sm font-light">US</span>
                            </div>
                            <h2 class="text-lg font-medium">Ваши данные</h2>
                        </div>
                        <div class="space-y-2">
                            <p class="text-xl font-light">{{ user.name }}</p>
                            <p class="text-gray-600 font-light">{{ user.email }}</p>
                        </div>
                    </div>

                    <!-- Confirmation Checkbox -->
                    <div class="border border-gray-200 p-8 mb-8">
                        <label class="flex items-start gap-4 cursor-pointer group">
                            <input
                                type="checkbox"
                                v-model="form.confirmed"
                                class="mt-1 w-5 h-5 border border-gray-300 focus:ring-black focus:ring-2 focus:ring-offset-0 transition-colors duration-200 group-hover:border-black"
                            />
                            <div class="flex-1">
                                <span class="text-lg font-medium block mb-2">Подтверждение данных</span>
                                <p class="text-gray-600 font-light">
                                    Я подтверждаю свои данные и хочу зарегистрироваться на мероприятие "{{ event.name }}"
                                </p>
                            </div>
                        </label>
                    </div>

                    <!-- Confirmation Status -->
                    <div v-if="form.confirmed" class="border border-black p-6 mb-8">
                        <div class="flex items-center">
                            <div class="w-8 h-8 bg-black text-white flex items-center justify-center mr-4">
                                <span class="text-sm font-light">✓</span>
                            </div>
                            <div>
                                <p class="text-sm font-medium">Данные подтверждены</p>
                                <p class="text-sm font-light text-gray-600">Готово к регистрации</p>
                            </div>
                        </div>
                    </div>

                    <!-- Action Buttons -->
                    <div class="space-y-4">
                        <form
                            @submit.prevent="form.post(route('visitor.events.confirm-registration', event.id))"
                        >
                            <button
                                type="submit"
                                :disabled="!form.confirmed"
                                class="w-full px-8 py-4 text-sm font-medium tracking-widest uppercase border transition-colors duration-300"
                                :class="form.confirmed
                                    ? 'border-black text-black hover:bg-black hover:text-white'
                                    : 'border-gray-300 text-gray-400 cursor-not-allowed'"
                            >
                                Подтвердить регистрацию
                            </button>
                        </form>

                        <div class="pt-8 border-t border-gray-200">
                            <Link
                                :href="route('visitor.events.show', event.id)"
                                class="block w-full px-8 py-4 text-sm font-medium tracking-widest uppercase text-center border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-300"
                            >
                                Назад к мероприятию
                            </Link>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
