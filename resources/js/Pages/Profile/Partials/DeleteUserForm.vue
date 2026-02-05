<script setup>
import Modal from '@/Components/Modal.vue';
import TextInput from '@/Components/TextInput.vue';
import InputError from '@/Components/InputError.vue';
import InputLabel from '@/Components/InputLabel.vue';
import { useForm } from '@inertiajs/vue3';
import { nextTick, ref } from 'vue';

const confirmingUserDeletion = ref(false);
const passwordInput = ref(null);

const form = useForm({
    password: '',
});

const confirmUserDeletion = () => {
    confirmingUserDeletion.value = true;

    nextTick(() => passwordInput.value.focus());
};

const deleteUser = () => {
    form.delete(route('profile.destroy'), {
        preserveScroll: true,
        onSuccess: () => closeModal(),
        onError: () => passwordInput.value.focus(),
        onFinish: () => form.reset(),
    });
};

const closeModal = () => {
    confirmingUserDeletion.value = false;

    form.clearErrors();
    form.reset();
};
</script>

<template>
    <section class="space-y-8">
        <div class="bg-white border border-gray-200 p-6">
            <div class="flex items-start">
                <div class="flex-shrink-0">
                    <svg class="h-6 w-6 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/>
                    </svg>
                </div>
                <div class="ml-4">
                    <h3 class="text-lg font-light text-black">Удаление аккаунта</h3>
                    <div class="mt-2 text-sm text-gray-600 font-light leading-relaxed">
                        <p>
                            После удаления вашей учетной записи все ее ресурсы и данные будут
                            удалены без возможности восстановления. Перед удалением учетной записи
                            загрузите все данные или информацию, которые вы хотите сохранить.
                        </p>
                    </div>
                </div>
            </div>
        </div>

        <div class="flex justify-end">
            <button
                @click="confirmUserDeletion"
                class="px-8 py-3 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 transition-colors duration-300"
            >
                Удалить аккаунт
            </button>
        </div>

        <Modal :show="confirmingUserDeletion" @close="closeModal" max-width="lg">
            <div class="p-8 bg-white">
                <div class="flex items-center mb-6">
                    <div class="flex-shrink-0">
                        <svg class="h-6 w-6 text-gray-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/>
                        </svg>
                    </div>
                    <div class="ml-3">
                        <h2 class="text-xl font-light text-black">
                            Вы уверены?
                        </h2>
                    </div>
                </div>

                <p class="mt-4 text-gray-600 text-sm font-light leading-relaxed mb-6">
                    После удаления вашей учетной записи все ее ресурсы и данные
                    будут удалены без возможности восстановления. Пожалуйста, введите
                    свой пароль, чтобы подтвердить, что вы хотите навсегда удалить
                    свою учетную запись.
                </p>

                <div class="space-y-4">
                    <div>
                        <InputLabel
                            for="password"
                            value="ПАРОЛЬ"
                        />

                        <TextInput
                            id="password"
                            ref="passwordInput"
                            v-model="form.password"
                            type="password"
                            class="mt-2"
                            placeholder="Введите ваш пароль"
                            @keyup.enter="deleteUser"
                        />

                        <InputError :message="form.errors.password" class="mt-2" />
                    </div>

                    <div class="flex justify-end gap-4 pt-6 border-t border-gray-200">
                        <button
                            @click="closeModal"
                            class="px-6 py-3 text-sm font-medium tracking-widest uppercase text-gray-500 border border-gray-300 hover:border-black hover:text-black transition-colors duration-300"
                        >
                            Отмена
                        </button>

                        <button
                            class="px-8 py-3 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 transition-colors duration-300 disabled:opacity-50 disabled:cursor-not-allowed"
                            :class="{ 'opacity-75 cursor-not-allowed': form.processing }"
                            :disabled="form.processing"
                            @click="deleteUser"
                        >
                            <span v-if="form.processing" class="flex items-center">
                                <svg class="animate-spin h-4 w-4 text-white mr-3" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                                </svg>
                            </span>
                            Удалить аккаунт
                        </button>
                    </div>
                </div>
            </div>
        </Modal>
    </section>
</template>
