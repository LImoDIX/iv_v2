<script setup>
import InputError from '@/Components/InputError.vue';
import InputLabel from '@/Components/InputLabel.vue';
import TextInput from '@/Components/TextInput.vue';
import { Link, useForm, usePage } from '@inertiajs/vue3';
import { ref } from 'vue';

const props = defineProps({
    mustVerifyEmail: {
        type: Boolean,
    },
    status: {
        type: String,
    },
    updateRoute: {
        type: String,
        default: 'profile.update'
    }
});

const user = usePage().props.auth.user;

// Функция для получения корректного URL изображения
const getImageUrl = (imagePath) => {
    if (!imagePath) return null;

    if (imagePath.startsWith('http')) {
        return imagePath;
    }

    if (imagePath.startsWith('storage/')) {
        return `/${imagePath}`;
    }

    return `/storage/${imagePath}`;
};

const form = useForm({
   name: user.name,
   email: user.email,
   profile_photo_path: user.profile_photo_path,
   profile_photo: null,
   profile_photo_preview: null,
});

const photoInput = ref(null);

const selectNewPhoto = () => {
    photoInput.value.click();
};

const updatePhotoPreview = (e) => {
   const file = e.target.files[0];

   if (!file) return;

   // Проверка размера файла (2MB максимум)
   if (file.size > 2048 * 1024) {
       alert('Размер файла превышает 2MB');
       return;
   }

   // Проверка типа файла
   if (!['image/jpeg', 'image/png', 'image/gif', 'image/webp'].includes(file.type)) {
       alert('Пожалуйста, выберите файл JPG, PNG, GIF или WebP');
       return;
   }

   // Сохраняем файл для отправки
   form.profile_photo = file;

   // Создание превью
   const reader = new FileReader();
   reader.onload = (e) => {
       form.profile_photo_preview = e.target.result;
   };
   reader.readAsDataURL(file);
};

const clearPhotoSelection = () => {
    if (photoInput.value) {
        photoInput.value.value = null;
    }
    form.profile_photo = null;
    form.profile_photo_preview = null;
};

const updateProfile = () => {
    // Для администраторов и организаторов разрешаем только обновление фото
    if (user.role === 'admin' || user.role === 'organizer') {
        if (form.profile_photo) {
            // Используем FormData для загрузки файла
            form.transform((data) => {
                const formData = new FormData();
                formData.append('profile_photo', data.profile_photo);
                formData.append('_method', 'PATCH');
                return formData;
            }).post(route(props.updateRoute), {
                forceFormData: true,
                preserveScroll: true,
                onSuccess: () => {
                    clearPhotoSelection();
                    window.dispatchEvent(new CustomEvent('profile-photo-updated', {
                        detail: { photoPath: user.profile_photo_path }
                    }));
                },
            });
        }
    } else {
        // Для других пользователей разрешаем обновление всех данных
        if (form.profile_photo) {
            // Используем FormData для загрузки файла
            form.transform((data) => {
                const formData = new FormData();
                formData.append('name', data.name);
                formData.append('email', data.email);
                formData.append('profile_photo', data.profile_photo);
                formData.append('_method', 'PATCH');
                return formData;
            }).post(route(props.updateRoute), {
                forceFormData: true,
                preserveScroll: true,
                onSuccess: () => {
                    clearPhotoSelection();
                    window.dispatchEvent(new CustomEvent('profile-photo-updated', {
                        detail: { photoPath: user.profile_photo_path }
                    }));
                },
            });
        } else {
            // Обычный запрос без файла
            form.patch(route(props.updateRoute), {
                preserveScroll: true,
                onSuccess: () => {
                    clearPhotoSelection();
                },
            });
        }
    }
};
</script>

<template>
    <section class="space-y-8">
        <form
           @submit.prevent="updateProfile"
           class="space-y-8"
           enctype="multipart/form-data"
       >
            <div v-if="user.role !== 'admin' && user.role !== 'organizer'" class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                    <InputLabel for="name" value="ИМЯ" />

                    <TextInput
                        id="name"
                        type="text"
                        class="mt-2"
                        v-model="form.name"
                        required
                        autocomplete="name"
                        :disabled="form.processing"
                    />

                    <InputError class="mt-2" :message="form.errors.name" />
                </div>

                <div>
                    <InputLabel for="email" value="ЭЛЕКТРОННАЯ ПОЧТА" />

                    <TextInput
                        id="email"
                        type="email"
                        class="mt-2"
                        v-model="form.email"
                        required
                        autocomplete="username"
                        :disabled="form.processing"
                    />

                    <InputError class="mt-2" :message="form.errors.email" />
                </div>
            </div>
            <div v-else class="bg-gray-50 border border-gray-200 p-4">
                <p class="text-sm text-gray-600 font-light">
                    Администраторы и организаторы не могут изменять имя и email.
                </p>
            </div>

            <!-- Поле для загрузки фотографии профиля -->
            <div>
                <InputLabel for="profile_photo" value="ФОТО ПРОФИЛЯ" />

                <div class="mt-4 flex flex-col sm:flex-row items-start gap-8">
                    <!-- Отображение текущей фотографии -->
                    <div class="flex-shrink-0">
                        <div class="relative">
                            <img
                               v-if="form.profile_photo_preview"
                               :src="form.profile_photo_preview"
                               class="h-32 w-32 object-cover border border-gray-300"
                               alt="Фото профиля"
                               @error="(e) => { e.target.style.display = 'none'; }"
                           />
                           <img
                               v-else-if="form.profile_photo_path"
                               :src="getImageUrl(form.profile_photo_path)"
                               class="h-32 w-32 object-cover border border-gray-300"
                               alt="Фото профиля"
                               @error="(e) => { e.target.style.display = 'none'; }"
                           />
                           <div
                               v-else
                               class="h-32 w-32 bg-gray-50 border border-gray-300 flex items-center justify-center"
                           >
                               <span class="text-2xl font-light text-gray-400">
                                   {{ form.name.charAt(0).toUpperCase() }}
                               </span>
                           </div>
                        </div>
                    </div>

                    <!-- Кнопка для выбора файла -->
                    <div class="flex flex-col sm:flex-row items-start sm:items-center gap-6">
                        <input
                            id="profile_photo"
                            type="file"
                            class="hidden"
                            @change="updatePhotoPreview"
                            ref="photoInput"
                            accept="image/jpeg,image/png,image/gif,image/webp"
                        />

                        <div class="flex flex-col sm:flex-row gap-4">
                            <button
                                type="button"
                                @click="selectNewPhoto"
                                class="inline-flex items-center justify-center px-6 py-3 text-sm font-medium tracking-widest uppercase text-black border border-gray-300 hover:bg-black hover:text-white transition-colors duration-300 disabled:opacity-50 disabled:cursor-not-allowed"
                                :disabled="form.processing"
                            >
                                <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                                </svg>
                                Выбрать новое фото
                            </button>

                            <button
                                v-if="form.profile_photo_preview"
                                type="button"
                                @click="clearPhotoSelection"
                                class="inline-flex items-center justify-center px-6 py-3 text-sm font-medium tracking-widest uppercase text-gray-500 border border-gray-300 hover:border-black hover:text-black transition-colors duration-300 disabled:opacity-50"
                                :disabled="form.processing"
                            >
                                <svg class="w-4 h-4 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M6 18L18 6M6 6l12 12"/>
                                </svg>
                                Отмена
                            </button>
                        </div>

                        <div class="text-sm text-gray-600 max-w-xs">
                            <p v-if="form.profile_photo_preview" class="text-black font-medium">
                                Новое фото выбрано. Нажмите "Сохранить изменения" для загрузки.
                            </p>
                            <p v-else class="font-light">
                                JPG, PNG, GIF или WebP до 2MB
                            </p>
                        </div>
                    </div>
                </div>

                <InputError class="mt-2" :message="form.errors.profile_photo" />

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
                        Профиль обновлен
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
                    Сохранить изменения
                </button>
            </div>

            <div v-if="mustVerifyEmail && user.email_verified_at === null" class="bg-gray-50 border border-gray-200 p-4">
                <div class="flex items-start">
                    <div class="flex-shrink-0">
                        <svg class="h-5 w-5 text-gray-600 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/>
                        </svg>
                    </div>
                    <div class="ml-3">
                        <h3 class="text-sm font-medium text-gray-900">Подтверждение электронной почты</h3>
                        <div class="mt-1 text-sm text-gray-600 font-light">
                            <p>
                                Ваш адрес электронной почты не подтвержден.
                                <Link
                                    :href="route('verification.send')"
                                    method="post"
                                    as="button"
                                    class="font-medium text-gray-900 hover:text-black underline focus:outline-none"
                                >
                                    Нажмите здесь, чтобы повторно отправить письмо с подтверждением.
                                </Link>
                            </p>
                        </div>
                        <div
                            v-show="status === 'verification-link-sent'"
                            class="mt-3 text-sm text-gray-600 bg-white border border-gray-200 p-3"
                        >
                            Новая ссылка для подтверждения была отправлена на ваш адрес электронной почты.
                        </div>
                    </div>
                </div>
            </div>
        </form>
    </section>
</template>
