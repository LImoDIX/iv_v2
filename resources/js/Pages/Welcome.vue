<script setup>
import { Head, Link } from '@inertiajs/vue3';

defineProps({
    canLogin: Boolean,
    laravelVersion: { type: String, required: true },
    phpVersion: { type: String, required: true },
});
</script>

<template>
    <Head title="Добро пожаловать" />

    <div class="min-h-screen bg-white text-black font-sans antialiased">
        <!-- Minimal Header -->
        <header class="fixed top-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-sm border-b border-gray-100">
            <div class="container mx-auto px-6 lg:px-8">
                <div class="h-20 flex items-center justify-between">
                    <!-- Logo -->
                    <Link href="/" class="flex items-center space-x-3 group">
                        <div class="w-10 h-10 bg-black flex items-center justify-center rounded-sm overflow-hidden">
                            <span class="text-white font-bold text-lg tracking-tighter">IAT</span>
                        </div>
                        <div class="hidden md:block">
                            <div class="text-sm font-light tracking-widest uppercase text-gray-500">ИРКУТСКИЙ АВИАТЕХНИКУМ</div>
                            <div class="text-base font-medium tracking-tight">Мероприятия</div>
                        </div>
                    </Link>

                    <!-- Auth Buttons -->
                    <nav v-if="canLogin" class="flex items-center">
                        <template v-if="$page.props.auth.user">
                            <Link :href="route('dashboard.' + $page.props.auth.user.role)">
                                <button class="px-6 py-3 bg-black text-white text-sm font-medium tracking-wide uppercase hover:bg-gray-900 transition-colors duration-300">
                                    Кабинет
                                </button>
                            </Link>
                        </template>
                        <template v-else>
                            <Link :href="route('login')">
                                <button class="px-6 py-3 border border-black text-sm font-medium tracking-wide uppercase hover:bg-black hover:text-white transition-all duration-300">
                                    Войти
                                </button>
                            </Link>
                        </template>
                    </nav>
                </div>
            </div>
        </header>

        <!-- Hero Section -->
        <section class="pt-32 pb-24 relative overflow-hidden">
            <!-- Decorative lines -->
            <div class="absolute inset-0 pointer-events-none">
                <div class="absolute top-1/4 left-10 w-px h-32 bg-gray-200"></div>
                <div class="absolute bottom-1/4 right-10 w-px h-32 bg-gray-200"></div>
            </div>

            <div class="container mx-auto px-6 lg:px-8">
                <div class="max-w-3xl mx-auto text-center">
                    <!-- Badge -->
                    <div class="inline-block mb-8">
                        <span class="text-xs font-medium tracking-widest uppercase text-gray-500 border-b border-gray-300 pb-1">
                            Все мероприятия в одном месте
                        </span>
                    </div>

                    <!-- Main Heading -->
                    <h1 class="text-5xl md:text-7xl lg:text-8xl font-light tracking-tight mb-8 leading-none">
                        <span class="block">Студенческая</span>
                        <span class="block font-normal">жизнь</span>
                    </h1>
                    <!-- CTA Buttons -->
                    <div class="flex flex-col sm:flex-row gap-4 justify-center">
                        <Link :href="route('login')">
                            <button class="w-full sm:w-auto px-10 py-4 bg-black text-white text-sm font-medium tracking-widest uppercase hover:bg-gray-900 transition-colors duration-300">
                                Начать использовать
                            </button>
                        </Link>
                        <a href="#features" class="w-full sm:w-auto px-10 py-4 border border-black text-sm font-medium tracking-widest uppercase hover:bg-gray-50 transition-colors duration-300">
                            Узнать больше
                        </a>
                    </div>
                </div>
            </div>
        </section>
        <!-- How It Works -->
        <section class="py-24">
            <div class="container mx-auto px-6 lg:px-8">
                <div class="text-center mb-16">
                    <h2 class="text-3xl md:text-4xl font-light mb-4">Как это работает</h2>
                    <div class="w-20 h-px bg-black mx-auto"></div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-4 gap-8 max-w-6xl mx-auto">
                    <!-- Step 1 -->
                    <div class="text-center">
                        <div class="relative mb-6">
                            <div class="w-16 h-16 mx-auto bg-black text-white flex items-center justify-center text-2xl font-light">
                                1
                            </div>
                        </div>
                        <h3 class="text-lg font-medium mb-3">Авторизация</h3>
                        <p class="text-gray-600 text-sm font-light">
                            Войдите используя данные от ИАТ
                        </p>
                    </div>

                    <!-- Step 2 -->
                    <div class="text-center">
                        <div class="relative mb-6">
                            <div class="w-16 h-16 mx-auto bg-black text-white flex items-center justify-center text-2xl font-light">
                                2
                            </div>
                        </div>
                        <h3 class="text-lg font-medium mb-3">Выбор</h3>
                        <p class="text-gray-600 text-sm font-light">
                            Изучите афишу мероприятий
                        </p>
                    </div>

                    <!-- Step 3 -->
                    <div class="text-center">
                        <div class="relative mb-6">
                            <div class="w-16 h-16 mx-auto bg-black text-white flex items-center justify-center text-2xl font-light">
                                3
                            </div>
                        </div>
                        <h3 class="text-lg font-medium mb-3">Запись</h3>
                        <p class="text-gray-600 text-sm font-light">
                            Зарегистрируйтесь на интересующие события
                        </p>
                    </div>

                    <!-- Step 4 -->
                    <div class="text-center">
                        <div class="relative mb-6">
                            <div class="w-16 h-16 mx-auto bg-black text-white flex items-center justify-center text-2xl font-light">
                                4
                            </div>
                        </div>
                        <h3 class="text-lg font-medium mb-3">Участие</h3>
                        <p class="text-gray-600 text-sm font-light">
                            Посещайте и отмечайте мероприятия
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- CTA Section -->
        <section class="py-24 bg-black text-white">
            <div class="container mx-auto px-6 lg:px-8">
                <div class="max-w-3xl mx-auto text-center">
                    <h2 class="text-3xl md:text-4xl font-light mb-6">
                        Присоединяйтесь к сообществу
                    </h2>
                    <p class="text-gray-300 mb-8 text-lg font-light max-w-2xl mx-auto">
                        Станьте частью активной студенческой жизни Иркутского авиационного техникума
                    </p>
                    <Link :href="route('login')">
                        <button class="px-12 py-4 bg-white text-black text-sm font-medium tracking-widest uppercase hover:bg-gray-100 transition-colors duration-300">
                            Начать участие
                        </button>
                    </Link>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer class="bg-white border-t border-gray-100">
            <div class="container mx-auto px-6 lg:px-8 py-16">
                <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
                    <!-- Brand -->
                    <div>
                        <div class="mb-6">
                            <div class="w-10 h-10 bg-black flex items-center justify-center mb-3">
                                <span class="text-white font-bold text-lg">IAT</span>
                            </div>
                            <div class="text-sm font-light tracking-widest uppercase text-gray-500">Иркутский авиатехникум</div>
                        </div>
                    </div>

                    <!-- Contacts -->
                    <div>
                        <h4 class="text-sm font-medium tracking-widest uppercase mb-6">Контакты</h4>
                        <div class="space-y-3 text-sm text-gray-600 font-light">
                            <p>Иркутский авиационный техникум</p>
                            <p>г. Иркутск, ул. Ленина, 1</p>
                            <p>+7 (3952) 123-456</p>
                        </div>
                    </div>

                    <!-- Links -->
                    <div>
                        <h4 class="text-sm font-medium tracking-widest uppercase mb-6">Ссылки</h4>
                        <div class="space-y-3">
                            <a href="https://irkat.ru/" class="block text-gray-600 hover:text-black text-sm font-light transition-colors duration-300">
                                Официальный сайт ИАТ
                            </a>
                            <Link href="/support" class="block text-gray-600 hover:text-black text-sm font-light transition-colors duration-300">
                                Поддержка
                            </Link>
                            <Link href="/faq" class="block text-gray-600 hover:text-black text-sm font-light transition-colors duration-300">
                                FAQ
                            </Link>
                        </div>
                    </div>

                    <!-- Legal -->
                    <div>
                        <h4 class="text-sm font-medium tracking-widest uppercase mb-6">Правовая информация</h4>
                        <div class="space-y-3">
                            <Link href="/privacy" class="block text-gray-600 hover:text-black text-sm font-light transition-colors duration-300">
                                Конфиденциальность
                            </Link>
                        </div>
                    </div>
                </div>
            </div>
        </footer>
    </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap');

.font-sans {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}
</style>
