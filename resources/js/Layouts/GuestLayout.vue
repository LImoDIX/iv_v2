<script setup>
import ApplicationLogo from '@/Components/ApplicationLogo.vue';
import { Link } from '@inertiajs/vue3';
</script>

<template>
    <div class="min-h-screen bg-white text-black">
        <div class="flex min-h-screen">
            <!-- Left Panel - Decorative -->
            <div class="hidden lg:block lg:w-1/2 bg-gray-50 relative">
                <div class="absolute inset-0 flex items-center justify-center p-12">
                    <div class="max-w-md">
                        <div class="mb-12">
                            <ApplicationLogo class="w-16 h-16 mb-6" />
                            <h2 class="text-4xl font-light tracking-tight mb-4">
                                ИАТ Мероприятия
                            </h2>
                            <p class="text-gray-600 text-lg font-light">
                                Элегантная платформа для управления мероприятиями Иркутского авиационного техникума
                            </p>
                        </div>
                        <div class="space-y-4">
                            <div class="flex items-center space-x-3">
                                <div class="w-3 h-px bg-black"></div>
                                <span class="text-sm font-light text-gray-500">Минимализм</span>
                            </div>
                            <div class="flex items-center space-x-3">
                                <div class="w-3 h-px bg-black"></div>
                                <span class="text-sm font-light text-gray-500">Функциональность</span>
                            </div>
                            <div class="flex items-center space-x-3">
                                <div class="w-3 h-px bg-black"></div>
                                <span class="text-sm font-light text-gray-500">Стиль</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Right Panel - Content -->
            <div class="w-full lg:w-1/2 flex items-center justify-center p-6 lg:p-12">
                <div class="w-full max-w-md">
                    <!-- Mobile Logo -->
                    <div class="lg:hidden mb-12 text-center">
                        <Link href="/" class="inline-block">
                            <ApplicationLogo class="w-12 h-12 mx-auto mb-4" />
                        </Link>
                        <h1 class="text-2xl font-light">ИАТ Мероприятия</h1>
                    </div>

                    <!-- Form Container -->
                    <div class="space-y-8">
                        <div class="text-center lg:text-left">
                            <h2 class="text-2xl font-light mb-2">
                                <slot name="title" />
                            </h2>
                            <p v-if="$slots.description" class="text-gray-600 text-sm font-light">
                                <slot name="description" />
                            </p>
                        </div>

                        <div>
                            <slot />
                        </div>
                    </div>

                    <!-- Footer -->
                    <div class="mt-12 pt-8 border-t border-gray-100">
                        <p class="text-xs text-gray-500 text-center lg:text-left font-light">
                            © 2025 Иркутский авиационный техникум
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>
