<script setup>
import { ref } from 'vue';
import { usePage, router } from '@inertiajs/vue3';
import Dropdown from '@/Components/Dropdown.vue';
import DropdownLink from '@/Components/DropdownLink.vue';
import ApplicationLogo from '@/Components/ApplicationLogo.vue';

const showingNavigationDropdown = ref(false);
const page = usePage();
const route = window.route;

const getProfilePhotoUrl = (photoPath) => {
    if (!photoPath) return null;
    if (photoPath.startsWith('http')) return photoPath;
    if (photoPath.startsWith('storage/')) return `/storage/${photoPath.replace('storage/', '')}`;
    return `/storage/${photoPath}`;
};

const getProfileRoute = () => {
    const user = page.props.auth.user;
    if (user.role === 'admin' || user.role === 'organizer') {
        return route('profile.admin-organizer');
    } else if (user.role === 'visitor') {
        return route('profile.visitor');
    } else {
        return route('profile.edit');
    }
};

const logout = () => {
    router.post(route('logout'));
};
</script>

<template>
    <div class="min-h-screen bg-white text-black">
        <!-- Fixed Header -->
        <header class="fixed top-0 left-0 right-0 z-50 bg-white border-b border-gray-100">
            <div class="container mx-auto px-6 lg:px-8">
                <div class="h-20 flex items-center justify-between">
                    <!-- Logo -->
                    <div class="flex items-center">
                        <ApplicationLogo />
                    </div>

                    <!-- Desktop Navigation -->
                    <div class="hidden md:flex items-center space-x-6">
                        <!-- Profile Dropdown -->
                        <Dropdown align="right" width="48">
                            <template #trigger>
                                <button class="flex items-center space-x-2 px-3 py-2 text-sm font-medium tracking-wide uppercase text-gray-700 hover:text-black transition-colors duration-200">
                                    <div class="w-8 h-8 rounded-full overflow-hidden border border-gray-300">
                                        <img
                                            v-if="page.props.auth.user.profile_photo_path"
                                            :src="getProfilePhotoUrl(page.props.auth.user.profile_photo_path)"
                                            class="w-full h-full object-cover"
                                            alt="Фото профиля"
                                            @error="(e) => { e.target.style.display = 'none'; }"
                                        />
                                        <div
                                            v-else
                                            class="w-full h-full bg-gray-100 flex items-center justify-center"
                                        >
                                            <span class="text-xs font-medium text-black">{{ page.props.auth.user.name.charAt(0).toUpperCase() }}</span>
                                        </div>
                                    </div>
                                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M19 9l-7 7-7-7"/>
                                    </svg>
                                </button>
                            </template>

                            <template #content>
                                <div class="py-2">
                                    <div class="px-4 py-3 border-b border-gray-100">
                                        <p class="text-sm font-medium text-black">{{ page.props.auth.user.name }}</p>
                                        <p class="text-xs text-gray-500 mt-1">{{ page.props.auth.user.email }}</p>
                                    </div>
                                    <DropdownLink
                                        :href="getProfileRoute()"
                                        class="flex items-center space-x-3 px-4 py-3 text-sm hover:bg-gray-50 transition-colors duration-200"
                                    >
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                                        </svg>
                                        <span>Профиль</span>
                                    </DropdownLink>
                                    <button
                                        @click="logout"
                                        class="flex items-center space-x-3 w-full px-4 py-3 text-sm hover:bg-gray-50 transition-colors duration-200 text-left"
                                    >
                                        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>
                                        </svg>
                                        <span>Выйти</span>
                                    </button>
                                </div>
                            </template>
                        </Dropdown>
                    </div>

                    <!-- Mobile Menu Button -->
                    <button
                        @click="showingNavigationDropdown = !showingNavigationDropdown"
                        class="md:hidden p-2 text-gray-500 hover:text-black transition-colors duration-200"
                    >
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path
                                v-show="!showingNavigationDropdown"
                                stroke-linecap="round"
                                stroke-linejoin="round"
                                stroke-width="1.5"
                                d="M4 6h16M4 12h16M4 18h16"
                            />
                            <path
                                v-show="showingNavigationDropdown"
                                stroke-linecap="round"
                                stroke-linejoin="round"
                                stroke-width="1.5"
                                d="M6 18L18 6M6 6l12 12"
                            />
                        </svg>
                    </button>
                </div>
            </div>

            <!-- Mobile Menu -->
            <div
                v-show="showingNavigationDropdown"
                class="md:hidden border-t border-gray-100 bg-white"
            >
                <div class="px-6 py-4">
                    <div class="flex items-center space-x-4 mb-6">
                        <div class="w-12 h-12 rounded-full overflow-hidden border border-gray-300">
                            <img
                                v-if="page.props.auth.user.profile_photo_path"
                                :src="getProfilePhotoUrl(page.props.auth.user.profile_photo_path)"
                                class="w-full h-full object-cover"
                                alt="Фото профиля"
                                @error="(e) => { e.target.style.display = 'none'; }"
                            />
                            <div
                                v-else
                                class="w-full h-full bg-gray-100 flex items-center justify-center"
                            >
                                <span class="text-sm font-medium text-black">{{ page.props.auth.user.name.charAt(0).toUpperCase() }}</span>
                            </div>
                        </div>
                        <div>
                            <p class="text-sm font-medium text-black">{{ page.props.auth.user.name }}</p>
                            <p class="text-xs text-gray-500">{{ page.props.auth.user.email }}</p>
                        </div>
                    </div>

                    <div class="space-y-2">
                        <a
                            :href="getProfileRoute()"
                            class="flex items-center space-x-3 px-4 py-3 text-sm hover:bg-gray-50 transition-colors duration-200 rounded"
                        >
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
                            </svg>
                            <span>Профиль</span>
                        </a>
                        <button
                            @click="logout"
                            class="flex items-center space-x-3 w-full px-4 py-3 text-sm hover:bg-gray-50 transition-colors duration-200 rounded text-left"
                        >
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1"/>
                            </svg>
                            <span>Выйти</span>
                        </button>
                    </div>
                </div>
            </div>
        </header>

        <!-- Main Content -->
        <main class="pt-20">
            <div class="container mx-auto px-6 lg:px-8 py-8">
                <slot />
            </div>
        </main>
    </div>
</template>
