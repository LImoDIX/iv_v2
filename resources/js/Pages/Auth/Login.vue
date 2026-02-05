<script setup>
import Checkbox from '@/Components/Checkbox.vue';
import InputError from '@/Components/InputError.vue';
import InputLabel from '@/Components/InputLabel.vue';
import TextInput from '@/Components/TextInput.vue';
import { Head, Link, useForm } from '@inertiajs/vue3';

defineProps({
    status: String,
});

const form = useForm({
    username: '',
    password: '',
    remember: false,
});

const submit = () => {
    form.post(route('login'), {
        onFinish: () => form.reset('password'),
    });
};
</script>

<template>
    <Head title="Вход" />

    <div class="min-h-screen bg-white text-black">
        <!-- Header -->
        <header class="fixed top-0 left-0 right-0 z-50 bg-white border-b border-gray-100">
            <div class="container mx-auto px-6 lg:px-8">
                <div class="h-20 flex items-center justify-between">
                    <div class="flex items-center">
                        <Link href="/" class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-black flex items-center justify-center">
                                <span class="text-white font-light text-sm">IAT</span>
                            </div>
                            <div class="hidden md:block">
                                <div class="text-xs font-light tracking-widest uppercase text-gray-500 leading-none">
                                    ИРКУТСКИЙ АВИАТЕХНИКУМ
                                </div>
                                <div class="text-sm font-medium tracking-tight leading-none">Мероприятия</div>
                            </div>
                        </Link>
                    </div>

                    <Link href="/">
                        <button class="px-4 py-2 text-sm font-medium tracking-wide uppercase text-gray-700 border border-gray-300 hover:border-black hover:text-black transition-colors duration-200">
                            На главную
                        </button>
                    </Link>
                </div>
            </div>
        </header>

        <!-- Main Content -->
        <div class="pt-32 pb-12">
            <div class="container mx-auto px-6 lg:px-8">
                <div class="max-w-md mx-auto">
                    <!-- Status Message -->
                    <div v-if="status" class="mb-8 p-4 border border-gray-200 bg-gray-50">
                        <p class="text-sm font-light text-gray-700">{{ status }}</p>
                    </div>

                    <!-- Form Container -->
                    <div class="space-y-8">
                        <!-- Header -->
                        <div class="text-center">
                            <h1 class="text-3xl font-light tracking-tight mb-2">Вход в систему</h1>
                            <div class="w-12 h-px bg-black mx-auto mb-4"></div>
                            <p class="text-gray-600 text-sm font-light">Введите свои учетные данные</p>
                        </div>

                        <!-- Form -->
                        <form @submit.prevent="submit" class="space-y-6">
                            <!-- Username -->
                            <div class="space-y-2">
                                <InputLabel for="username" value="Логин" />
                                <TextInput
                                    id="username"
                                    type="text"
                                    v-model="form.username"
                                    required
                                    autofocus
                                    autocomplete="username"
                                    placeholder=""
                                    class="w-full"
                                />
                                <InputError :message="form.errors.username" />
                            </div>

                            <!-- Password -->
                            <div class="space-y-2">
                                <InputLabel for="password" value="Пароль" />
                                <TextInput
                                    id="password"
                                    type="password"
                                    v-model="form.password"
                                    required
                                    autocomplete="current-password"
                                    placeholder=""
                                    class="w-full"
                                />
                                <InputError :message="form.errors.password" />
                            </div>

                            <!-- Remember Me -->
                            <div class="flex items-center">
                                <label class="flex items-center space-x-3 text-sm font-light text-gray-700 cursor-pointer">
                                    <Checkbox
                                        name="remember"
                                        v-model:checked="form.remember"
                                        class="text-black border-gray-300"
                                    />
                                    <span>Запомнить меня</span>
                                </label>
                            </div>

                            <!-- Submit Button -->
                            <button
                                type="submit"
                                class="w-full px-6 py-4 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 focus:outline-none focus:ring-2 focus:ring-black focus:ring-offset-2 transition-colors duration-300 disabled:opacity-50 disabled:cursor-not-allowed"
                                :disabled="form.processing"
                            >
                                <div class="flex items-center justify-center">
                                    <svg
                                        v-if="form.processing"
                                        class="animate-spin h-4 w-4 mr-3 text-white"
                                        xmlns="http://www.w3.org/2000/svg"
                                        fill="none"
                                        viewBox="0 0 24 24"
                                    >
                                        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                                    </svg>
                                    <span>{{ form.processing ? 'Вход...' : 'Войти' }}</span>
                                </div>
                            </button>
                        </form>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&display=swap');

.font-sans {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}
</style>
