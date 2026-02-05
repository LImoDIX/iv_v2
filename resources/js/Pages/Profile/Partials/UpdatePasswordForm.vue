<script setup>
import InputError from '@/Components/InputError.vue';
import InputLabel from '@/Components/InputLabel.vue';
import TextInput from '@/Components/TextInput.vue';
import { useForm } from '@inertiajs/vue3';
import { ref } from 'vue';

const passwordInput = ref(null);
const currentPasswordInput = ref(null);

const props = defineProps({
    updateRoute: {
        type: String,
        default: 'password.update'
    }
});

const form = useForm({
    current_password: '',
    password: '',
    password_confirmation: '',
});

const updatePassword = () => {
    form.put(route(props.updateRoute), {
        preserveScroll: true,
        onSuccess: () => form.reset(),
        onError: () => {
            if (form.errors.password) {
                form.reset('password', 'password_confirmation');
                passwordInput.value.focus();
            }
            if (form.errors.current_password) {
                form.reset('current_password');
                currentPasswordInput.value.focus();
            }
        },
    });
};
</script>

<template>
    <section class="space-y-8">
        <form @submit.prevent="updatePassword" class="space-y-8">
            <!-- Скрытое поле имени пользователя для улучшения доступности -->
            <input
                type="text"
                :value="$page.props.auth.user.email"
                class="sr-only"
                tabindex="-1"
                aria-hidden="true"
                autocomplete="username"
            />

            <div class="space-y-6">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div>
                        <InputLabel for="current_password" value="Текущий пароль" />

                        <TextInput
                            id="current_password"
                            ref="currentPasswordInput"
                            v-model="form.current_password"
                            type="password"
                            class="mt-2"
                            autocomplete="current-password"
                        />

                        <InputError
                            :message="form.errors.current_password"
                            class="mt-2"
                        />
                    </div>

                    <div></div>

                    <div>
                        <InputLabel for="password" value="Новый пароль" />

                        <TextInput
                            id="password"
                            ref="passwordInput"
                            v-model="form.password"
                            type="password"
                            class="mt-2"
                            autocomplete="new-password"
                        />

                        <InputError :message="form.errors.password" class="mt-2" />
                    </div>

                    <div>
                        <InputLabel
                            for="password_confirmation"
                            value="Подтвердите пароль"
                        />

                        <TextInput
                            id="password_confirmation"
                            v-model="form.password_confirmation"
                            type="password"
                            class="mt-2"
                            autocomplete="new-password"
                        />

                        <InputError
                            :message="form.errors.password_confirmation"
                            class="mt-2"
                            />
                    </div>
                </div>
            </div>

            <div class="flex items-center justify-end gap-4 pt-6 border-t border-gray-200">
                <Transition
                    enter-active-class="transition ease-in-out duration-300"
                    enter-from-class="opacity-0"
                    enter-to-class="opacity-100"
                    leave-active-class="transition ease-in-out duration-300"
                    leave-to-class="opacity-0"
                >
                    <p
                        v-if="form.recentlySuccessful"
                        class="text-sm text-gray-600 font-light"
                    >
                        Сохранено
                    </p>
                </Transition>

                <button
                    type="submit"
                    :class="[
                        'px-8 py-3 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 focus:outline-none focus:ring-2 focus:ring-black focus:ring-offset-2 transition-colors duration-300 disabled:opacity-50 disabled:cursor-not-allowed',
                        { 'opacity-75 cursor-not-allowed': form.processing }
                    ]"
                    :disabled="form.processing"
                >
                    <span v-if="form.processing" class="flex items-center">
                        <svg class="animate-spin h-4 w-4 text-white mr-3" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                        </svg>
                    </span>
                    Обновить пароль
                </button>
            </div>
        </form>
    </section>
</template>
