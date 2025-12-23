<script setup lang="ts">
    import UserProfile from '@/components/UserProfile.vue';
    import { ProgressBar } from 'primevue';
import { provide, ref } from 'vue';
    const menuOpen = ref(false);
    const isLoading = ref(false);
    provide('isLoading', isLoading);
</script>


<template>
    <div class="flex flex-col w-full h-screen">
        <header class="w-full h-16 bg-gray-800 shadow-md flex items-center px-4 justify-between">
            <button 
                @click="menuOpen = !menuOpen"
                class="md:hidden text-white mr-4"
            >
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                </svg>
            </button>
            <div>
                Bienvenido Usuario
            </div>
            <div class="flex items-center gap-3 ">
                <Button icon="pi pi-bell" severity="warn" rounded aria-label="Notification" />
                <UserProfile
                avatar-url="https://static.wikia.nocookie.net/personajes-de-ficcion-database/images/6/64/Goku_Base.png/revision/latest/scale-to-width-down/421?cb=20191013160430&path-prefix=es"
                size="large"
                shape="circle"
                            />
            </div>
            
        </header>
        <ProgressBar v-if="isLoading" class="bg-background" mode="indeterminate" style="height: 6px;"></ProgressBar>

        <div class="flex flex-1 overflow-hidden relative">
            <div 
                v-if="menuOpen" 
                @click="menuOpen = false"
                class="fixed inset-0 bg-black bg-opacity-50 z-10 md:hidden"
            ></div>
            <aside 
                :class="[
                    'w-64 bg-gray-900 shadow-lg overflow-y-auto transition-transform duration-300 z-20',
                    'md:relative md:translate-x-0',
                    menuOpen ? 'fixed inset-y-0 left-0 translate-x-0' : 'fixed inset-y-0 left-0 -translate-x-full'
                ]"
            >
            </aside>

            <main class="flex-1 overflow-y-auto bg-gray-100 p-6">
            </main>
        </div>
    </div>
</template>