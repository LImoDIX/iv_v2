<script setup>
import { Head, Link, useForm } from '@inertiajs/vue3';
import InputError from '@/Components/InputError.vue';
import InputLabel from '@/Components/InputLabel.vue';
import TextInput from '@/Components/TextInput.vue';
import PrimaryButton from '@/Components/PrimaryButton.vue';
import { ref } from 'vue';
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';

const form = useForm({
    name: '',
    description: '',
    photo: null,
    photoPreview: null,
    start_time: '',
    duration: '',
    max_attendees: '',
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
    if (!['image/jpeg', 'image/png', 'image/gif'].includes(file.type)) {
        alert('Пожалуйста, выберите файл JPG, PNG или GIF');
        return;
    }

    // Сохраняем файл для отправки
    form.photo = file;

    // Создание превью
    const reader = new FileReader();
    reader.onload = (e) => {
        form.photoPreview = e.target.result;
    };
    reader.readAsDataURL(file);
};

const submit = () => {
    // Создаем FormData для отправки файла
    const formData = new FormData();
    formData.append('name', form.name);
    formData.append('description', form.description);
    formData.append('start_time', form.start_time);
    formData.append('duration', form.duration);
    formData.append('max_attendees', form.max_attendees);
    if (form.photo) {
        formData.append('photo', form.photo);
    }

    // Отправляем форму
    form.post(route('organizer.events.store'), {
        data: formData,
        onFinish: () => form.reset(),
    });
};
</script>

<template>
    <Head title="Создать мероприятие" />

    <AdminOrganizerLayout>
        <div class="min-h-screen bg-white text-black">
            <div class="container mx-auto px-6 lg:px-8 py-12">
                <!-- Навигация -->
                <div class="mb-8">
                    <Link
                        :href="route('organizer.events.index')"
                        class="inline-flex items-center gap-2 text-sm font-medium tracking-wide uppercase text-gray-500 hover:text-black transition-colors duration-200 group"
                    >
                        <svg class="w-4 h-4 transform transition-transform group-hover:-translate-x-1" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
                        </svg>
                        <span>Назад к мероприятиям</span>
                    </Link>
                </div>

                <!-- Заголовок -->
                <div class="mb-12">
                    <h1 class="text-4xl font-light tracking-tight mb-3">Создать мероприятие</h1>
                    <div class="w-16 h-px bg-black mb-4"></div>
                    <p class="text-gray-600 text-lg font-light">Заполните информацию о новом мероприятии</p>
                </div>

                <form @submit.prevent="submit" enctype="multipart/form-data" class="max-w-3xl mx-auto space-y-8">
                    <!-- Название мероприятия -->
                    <div>
                        <InputLabel for="name" value="Название мероприятия" />
                        <TextInput
                            id="name"
                            type="text"
                            v-model="form.name"
                            required
                            autofocus
                            placeholder="Введите название мероприятия"
                        />
                        <InputError :message="form.errors.name" />
                    </div>

                    <!-- Описание мероприятия -->
                    <div>
                        <InputLabel for="description" value="Описание" />
                        <textarea
                            id="description"
                            class="mt-2 block w-full px-4 py-3 bg-white border border-gray-300 focus:border-black focus:ring-1 focus:ring-black outline-none transition-colors duration-200 placeholder-gray-400"
                            v-model="form.description"
                            rows="5"
                            placeholder="Опишите ваше мероприятие..."
                        ></textarea>
                        <InputError :message="form.errors.description" />
                    </div>

                    <!-- Фото мероприятия -->
                    <div>
                        <InputLabel for="photo" value="Фото мероприятия" />

                        <div class="mt-4 flex items-start gap-6">
                            <!-- Превью фотографии -->
                            <div class="flex-shrink-0">
                                <div v-if="form.photoPreview" class="h-32 w-32 bg-gray-100 overflow-hidden border border-gray-300">
                                    <img
                                        :src="form.photoPreview"
                                        class="h-full w-full object-cover"
                                        alt="Превью фото мероприятия"
                                    />
                                </div>
                                <div v-else class="h-32 w-32 bg-gray-100 border border-gray-300 flex items-center justify-center">
                                    <svg class="w-12 h-12 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                                    </svg>
                                </div>
                            </div>

                            <!-- Кнопка выбора файла -->
                            <div class="flex-1">
                                <input
                                    id="photo"
                                    type="file"
                                    class="hidden"
                                    @change="updatePhotoPreview"
                                    ref="photoInput"
                                    accept="image/*"
                                />

                                <button
                                    type="button"
                                    @click="selectNewPhoto"
                                    class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-gray-300 text-gray-700 hover:border-black hover:text-black transition-colors duration-200"
                                >
                                    Выбрать фото
                                </button>

                                <p class="mt-3 text-gray-600 text-sm font-light">
                                    JPG, PNG или GIF. Максимальный размер 2MB.
                                </p>
                                <InputError :message="form.errors.photo" />
                            </div>
                        </div>
                    </div>

                    <!-- Дата и время начала -->
                    <div>
                        <InputLabel for="start_time" value="Дата и время начала" />
                        <TextInput
                            id="start_time"
                            type="datetime-local"
                            v-model="form.start_time"
                            required
                        />
                        <InputError :message="form.errors.start_time" />
                    </div>

                    <!-- Продолжительность -->
                    <div>
                        <InputLabel for="duration" value="Продолжительность (в минутах)" />
                        <TextInput
                            id="duration"
                            type="number"
                            v-model="form.duration"
                            required
                            min="1"
                            placeholder="120"
                        />
                        <InputError :message="form.errors.duration" />
                    </div>

                    <!-- Максимум участников -->
                    <div>
                        <InputLabel for="max_attendees" value="Максимум участников" />
                        <TextInput
                            id="max_attendees"
                            type="number"
                            v-model="form.max_attendees"
                            required
                            min="1"
                            placeholder="50"
                        />
                        <InputError :message="form.errors.max_attendees" />
                    </div>

                    <!-- Кнопки действий -->
                    <div class="flex items-center justify-end gap-6 pt-8 border-t border-gray-200">
                        <Link
                            :href="route('organizer.events.index')"
                            class="px-6 py-3 text-sm font-medium tracking-widest uppercase border border-gray-300 text-gray-700 hover:border-black hover:text-black transition-colors duration-200"
                        >
                            Отмена
                        </Link>

                        <button
                            :class="[
                                'px-8 py-4 text-sm font-medium tracking-widest uppercase border border-black text-white bg-black hover:bg-gray-900 transition-colors duration-200',
                                { 'opacity-75 cursor-not-allowed': form.processing }
                            ]"
                            :disabled="form.processing"
                        >
                            <span v-if="form.processing" class="flex items-center gap-3">
                                <svg class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                                </svg>
                                Создание...
                            </span>
                            <span v-else class="flex items-center gap-3">
                                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M12 4v16m8-8H4" />
                                </svg>
                                Создать мероприятие
                            </span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </AdminOrganizerLayout>
</template>
