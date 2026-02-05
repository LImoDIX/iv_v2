<script setup>
import { ref, onMounted } from 'vue';
import { Link, router, useForm } from '@inertiajs/vue3';
import AdminOrganizerLayout from '@/Layouts/AdminOrganizerLayout.vue';

const props = defineProps({
    news: Object,
});

const form = useForm({
    title: props.news.title,
    description: props.news.description,
    photo: null,
    is_active: props.news.is_active,
});

const photoPreview = ref(props.news.photo_url || null);

const handlePhotoChange = (e) => {
    const file = e.target.files[0];
    if (file) {
        form.photo = file;

        // Создаем превью изображения
        const reader = new FileReader();
        reader.onload = (e) => {
            photoPreview.value = e.target.result;
        };
        reader.readAsDataURL(file);
    }
};

const submit = () => {
    form.post(route('admin.news.update', props.news.id), {
        method: 'put',
        forceFormData: true,
    });
};

const deleteNews = () => {
    if (confirm('Вы уверены, что хотите удалить эту новость?')) {
        router.delete(route('admin.news.destroy', props.news.id));
    }
};
</script>

<template>
    <Head title="Редактировать новость" />

    <AdminOrganizerLayout>
        <div class="py-8 bg-white min-h-screen">
            <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Header -->
                <div class="mb-8">
                    <h1 class="text-3xl font-light tracking-tight text-black mb-2">Редактировать новость</h1>
                    <p class="text-gray-600 text-sm font-light">Измените данные новости</p>
                </div>

                <!-- Form -->
                <div class="border border-gray-200 p-8">
                    <form @submit.prevent="submit" class="space-y-8">
                        <!-- Title -->
                        <div>
                            <label for="title" class="block text-sm font-medium tracking-widest uppercase text-gray-500 mb-3">
                                Заголовок новости
                            </label>
                            <input
                                id="title"
                                v-model="form.title"
                                type="text"
                                required
                                placeholder="Введите заголовок новости"
                                class="block w-full px-4 py-3 text-sm bg-white border border-gray-300 focus:border-black focus:ring-1 focus:ring-black outline-none transition-colors duration-200 placeholder-gray-400"
                            />
                            <div v-if="form.errors.title" class="mt-2 text-sm text-gray-600">
                                {{ form.errors.title }}
                            </div>
                        </div>

                        <!-- Description -->
                        <div>
                            <label for="description" class="block text-sm font-medium tracking-widest uppercase text-gray-500 mb-3">
                                Описание новости
                            </label>
                            <textarea
                                id="description"
                                v-model="form.description"
                                rows="5"
                                placeholder="Введите описание новости"
                                class="block w-full px-4 py-3 text-sm bg-white border border-gray-300 focus:border-black focus:ring-1 focus:ring-black outline-none transition-colors duration-200 placeholder-gray-400"
                            ></textarea>
                            <div v-if="form.errors.description" class="mt-2 text-sm text-gray-600">
                                {{ form.errors.description }}
                            </div>
                        </div>

                        <!-- Photo -->
                        <div>
                            <label class="block text-sm font-medium tracking-widest uppercase text-gray-500 mb-3">
                                Изображение новости
                            </label>
                            <div class="flex items-start gap-8">
                                <!-- Preview -->
                                <div class="flex-shrink-0">
                                    <div class="w-32 h-32 overflow-hidden border border-gray-200 flex items-center justify-center bg-white">
                                        <img
                                            v-if="photoPreview"
                                            :src="photoPreview"
                                            alt="Предпросмотр"
                                            class="w-full h-full object-cover"
                                        />
                                        <svg
                                            v-else
                                            class="w-8 h-8 text-gray-400"
                                            fill="none"
                                            stroke="currentColor"
                                            viewBox="0 0 24 24"
                                        >
                                            <path
                                                stroke-linecap="round"
                                                stroke-linejoin="round"
                                                stroke-width="1.5"
                                                d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"
                                            />
                                        </svg>
                                    </div>
                                </div>

                                <!-- Upload -->
                                <div class="flex-1">
                                    <div class="flex items-center justify-center w-full">
                                        <label
                                            for="photo"
                                            class="flex flex-col items-center justify-center w-full h-32 border border-gray-300 border-dashed cursor-pointer bg-white hover:bg-gray-50 transition-colors"
                                        >
                                            <div class="flex flex-col items-center justify-center pt-5 pb-6">
                                                <svg
                                                    class="w-6 h-6 mb-4 text-gray-400"
                                                    fill="none"
                                                    stroke="currentColor"
                                                    viewBox="0 0 24 24"
                                                >
                                                    <path
                                                        stroke-linecap="round"
                                                        stroke-linejoin="round"
                                                        stroke-width="1.5"
                                                        d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"
                                                    />
                                                </svg>
                                                <p class="text-sm text-gray-600">
                                                    <span class="font-medium">Нажмите для загрузки</span> или перетащите
                                                </p>
                                                <p class="text-xs text-gray-500 mt-1">
                                                    PNG, JPG, GIF до 2MB
                                                </p>
                                            </div>
                                            <input
                                                id="photo"
                                                type="file"
                                                class="hidden"
                                                @change="handlePhotoChange"
                                                accept="image/*"
                                            />
                                        </label>
                                    </div>
                                    <div v-if="form.errors.photo" class="mt-2 text-sm text-gray-600">
                                        {{ form.errors.photo }}
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Status -->
                        <div>
                            <label class="block text-sm font-medium tracking-widest uppercase text-gray-500 mb-3">
                                Статус новости
                            </label>
                            <div class="flex items-center">
                                <label class="flex items-center cursor-pointer">
                                    <input
                                        type="checkbox"
                                        v-model="form.is_active"
                                        class="sr-only peer"
                                    />
                                    <div class="relative w-11 h-6 bg-gray-300 peer-focus:outline-none peer-focus:ring-1 peer-focus:ring-black rounded-full peer peer-checked:after:translate-x-full peer-checked:after:border-white after:content-[''] after:absolute after:top-[2px] after:left-[2px] after:bg-white after:border-gray-300 after:border after:rounded-full after:h-5 after:w-5 after:transition-all peer-checked:bg-black"></div>
                                    <span class="ml-3 text-sm text-gray-700">
                                        {{ form.is_active ? 'Активна' : 'Неактивна' }}
                                    </span>
                                </label>
                            </div>
                        </div>

                        <!-- Actions -->
                        <div class="flex items-center justify-between pt-6 border-t border-gray-200">
                            <button
                                type="button"
                                @click="deleteNews"
                                class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 transition-colors duration-300"
                            >
                                <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                                    <path fill-rule="evenodd" d="M9 2a1 1 0 00-.894.553L7.382 4H4a1 1 0 000 2v10a2 2 0 002 2h8a2 2 0 002-2V6a1 1 0 100-2h-3.382l-.724-1.447A1 1 0 0011 2H9zM7 8a1 1 0 012 0v6a1 1 0 11-2 0V8zm5-1a1 1 0 00-1 1v6a1 1 0 102 0V8a1 1 0 00-1-1z" clip-rule="evenodd"/>
                                </svg>
                                Удалить новость
                            </button>

                            <div class="flex items-center gap-4">
                                <Link
                                    :href="route('admin.news.index')"
                                    class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-gray-600 hover:text-black border border-gray-300 hover:border-black transition-colors duration-300"
                                >
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M10 19l-7-7m0 0l7-7m-7 7h18"></path>
                                    </svg>
                                    Отмена
                                </Link>
                                <button
                                    type="submit"
                                    :disabled="form.processing"
                                    class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium tracking-widest uppercase text-white bg-black border border-black hover:bg-gray-900 focus:outline-none focus:ring-1 focus:ring-black transition-colors duration-300 disabled:opacity-50 disabled:cursor-not-allowed"
                                >
                                    <svg
                                        v-if="form.processing"
                                        class="animate-spin h-4 w-4 text-white"
                                        xmlns="http://www.w3.org/2000/svg"
                                        fill="none"
                                        viewBox="0 0 24 24"
                                    >
                                        <circle
                                            class="opacity-25"
                                            cx="12"
                                            cy="12"
                                            r="10"
                                            stroke="currentColor"
                                            stroke-width="4"
                                        ></circle>
                                        <path
                                            class="opacity-75"
                                            fill="currentColor"
                                            d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
                                        ></path>
                                    </svg>
                                    <svg v-else class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
                                        <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/>
                                    </svg>
                                    {{ form.processing ? 'Сохранение...' : 'Сохранить изменения' }}
                                </button>
                            </div>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </AdminOrganizerLayout>
</template>
