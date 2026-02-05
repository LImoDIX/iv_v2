<script setup>
import UpdateProfilePhotoForm from '@/Pages/Profile/Partials/UpdateProfilePhotoForm.vue';
import { Head, Link, usePage } from '@inertiajs/vue3';
import { ref, onMounted, onUnmounted } from 'vue';

const { props: pageProps } = usePage();

const props = defineProps({
    mustVerifyEmail: Boolean,
    status: String,
    registrations: { type: Object, default: () => ({}) },
    attendances: { type: Object, default: () => ({}) },
});

const getImageUrl = (imagePath) => {
    if (!imagePath) return null;
    if (imagePath.startsWith('http')) return imagePath;
    if (imagePath.startsWith('storage/')) return `/${imagePath}`;
    return `/storage/${imagePath}`;
};

const profilePhoto = ref(pageProps.auth?.user?.profile_photo_path || null);
const profilePhotoPreview = ref(null);

const handleProfilePhotoUpdate = (event) => {
    profilePhotoPreview.value = event.detail.photoPath;
    profilePhoto.value = event.detail.photoPath;
};

onMounted(() => {
    window.addEventListener('profile-photo-updated', handleProfilePhotoUpdate);
});
onUnmounted(() => {
    window.removeEventListener('profile-photo-updated', handleProfilePhotoUpdate);
});
</script>

<template>
    <Head title="Профиль" />

    <div class="min-h-screen bg-white text-black">
        <!-- Fixed Header -->
        <header class="fixed top-0 left-0 right-0 z-50 bg-white border-b border-gray-100">
            <div class="container mx-auto px-6 lg:px-8">
                <div class="h-20 flex items-center justify-between">
                    <!-- Logo -->
                    <div class="flex items-center">
                        <Link href="/dashboard.visitor" class="flex items-center gap-3">
                            <div class="w-10 h-10 bg-black flex items-center justify-center">
                                <span class="text-white font-light text-sm">IAT</span>
                            </div>
                            <div class="hidden md:block">
                                <div class="text-xs font-light tracking-widest uppercase text-gray-500 leading-none">
                                    ИРКУТСКИЙ АВИАТЕХНИКУМ
                                </div>
                                <div class="text-sm font-medium tracking-tight leading-none">Профиль</div>
                            </div>
                        </Link>
                    </div>

                    <!-- Back to Dashboard -->
                    <Link :href="route('dashboard.visitor')">
                        <button class="px-6 py-3 text-sm font-medium tracking-wide uppercase border border-gray-300 text-gray-600 hover:border-black hover:text-black transition-colors duration-200">
                            На главную
                        </button>
                    </Link>
                </div>
            </div>
        </header>

        <div class="flex pt-20">
            <!-- Sidebar -->
            <aside class="w-64 border-r border-gray-100 p-8">
                <!-- Profile Header -->
                <div class="mb-12">
                    <div class="mb-6">
                        <div class="w-20 h-20 rounded-full overflow-hidden border border-gray-300 mx-auto">
                            <img
                                v-if="profilePhotoPreview"
                                :src="getImageUrl(profilePhotoPreview)"
                                class="h-full w-full object-cover"
                                alt="Фото профиля"
                                @error="(e) => { e.target.style.display = 'none'; }"
                            />
                            <img
                                v-else-if="$page.props.auth.user.profile_photo_path"
                                :src="getImageUrl($page.props.auth.user.profile_photo_path)"
                                class="h-full w-full object-cover"
                                alt="Фото профиля"
                                @error="(e) => { e.target.style.display = 'none'; }"
                            />
                            <div
                                v-else
                                class="w-full h-full bg-black text-white flex items-center justify-center"
                            >
                                <span class="text-xl font-light">
                                    {{ $page.props.auth.user.name.split(" ").map((n) => n[0]).join("") }}
                                </span>
                            </div>
                        </div>
                    </div>

                    <div class="text-center">
                        <h2 class="text-xl font-light mb-1">{{ $page.props.auth.user.name }}</h2>
                        <p class="text-sm font-light text-gray-500 mb-3">@{{ $page.props.auth.user.username }}</p>

                        <div class="inline-block">
                            <span class="text-xs font-medium tracking-wide uppercase px-3 py-1 bg-black text-white">
                                Посетитель
                            </span>
                        </div>
                    </div>
                </div>

                <!-- Navigation -->
                <nav class="space-y-2 mb-12">
                    <Link
                        :href="route('visitor.history')"
                        class="flex items-center gap-3 px-4 py-3 text-sm font-medium tracking-wide uppercase text-gray-600 hover:text-black hover:bg-gray-50 transition-colors duration-200"
                    >
                        <div class="w-6 h-6 bg-gray-100 flex items-center justify-center">
                            <span class="text-xs font-light">H</span>
                        </div>
                        История
                    </Link>

                    <a
                        href="https://lk.irkat.ru/login"
                        target="_blank"
                        class="flex items-center gap-3 px-4 py-3 text-sm font-medium tracking-wide uppercase text-gray-600 hover:text-black hover:bg-gray-50 transition-colors duration-200"
                    >
                        <div class="w-6 h-6 bg-gray-100 flex items-center justify-center">
                            <span class="text-xs font-light">L</span>
                        </div>
                        ЛК ИАТ
                    </a>

                    <a
                        href="https://schedule.irkat.ru/"
                        target="_blank"
                        class="flex items-center gap-3 px-4 py-3 text-sm font-medium tracking-wide uppercase text-gray-600 hover:text-black hover:bg-gray-50 transition-colors duration-200"
                    >
                        <div class="w-6 h-6 bg-gray-100 flex items-center justify-center">
                            <span class="text-xs font-light">S</span>
                        </div>
                        Расписание
                    </a>
                </nav>

                <!-- Stats -->
                <div class="border border-gray-200 p-6">
                    <h3 class="text-sm font-medium tracking-wide uppercase mb-4">Активность</h3>
                    <div class="space-y-4">
                        <div class="flex justify-between items-center">
                            <span class="text-sm font-light text-gray-600">Регистраций</span>
                            <span class="text-sm font-medium">{{ registrations.data?.length || 0 }}</span>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-sm font-light text-gray-600">Посещений</span>
                            <span class="text-sm font-medium">{{ attendances.data?.length || 0 }}</span>
                        </div>
                    </div>
                </div>
            </aside>

            <!-- Main Content -->
            <main class="flex-1 p-12">
                <div class="max-w-3xl">
                    <!-- Page Header -->
                    <div class="mb-12">
                        <h1 class="text-4xl font-light tracking-tight mb-4">Настройки профиля</h1>
                        <div class="w-20 h-px bg-black mb-6"></div>
                        <p class="text-gray-600 font-light text-lg">
                            Управляйте вашей фотографией и информацией профиля
                        </p>
                    </div>

                    <!-- Profile Photo Form -->
                    <div class="border border-gray-200 p-8 mb-8">
                        <div class="mb-8">
                            <h3 class="text-lg font-medium mb-3">Фото профиля</h3>
                            <p class="text-gray-600 font-light">
                                Обновите фотографию вашего профиля для лучшего представления в системе
                            </p>
                        </div>

                        <UpdateProfilePhotoForm
                            update-route="profile.visitor.update"
                        />
                    </div>

                    <!-- User Info -->
                    <div class="border border-gray-200 p-8">
                        <h3 class="text-lg font-medium mb-6">Информация</h3>

                        <div class="space-y-6">
                            <div>
                                <label class="block text-sm font-medium tracking-wide uppercase text-gray-500 mb-2">
                                    Имя
                                </label>
                                <div class="text-lg font-light">{{ $page.props.auth.user.name }}</div>
                            </div>

                            <div>
                                <label class="block text-sm font-medium tracking-wide uppercase text-gray-500 mb-2">
                                    Email
                                </label>
                                <div class="text-lg font-light">{{ $page.props.auth.user.email }}</div>
                            </div>

                            <div>
                                <label class="block text-sm font-medium tracking-wide uppercase text-gray-500 mb-2">
                                    Логин
                                </label>
                                <div class="text-lg font-light">{{ $page.props.auth.user.username }}</div>
                            </div>
                        </div>
                    </div>
                </div>
            </main>
        </div>
    </div>
</template>
