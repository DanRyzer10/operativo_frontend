<script setup lang="ts">
    import { Avatar } from 'primevue';

    const {username,avatarUrl,size,shape} = defineProps<{
        username?: string;
        avatarUrl: string;
        size: 'small' | 'large' | 'xlarge';
        shape: 'circle' | 'square';
    }>();

    const initial = username? username.charAt(0).toUpperCase() : undefined

</script>
<template>
    <Avatar
    :image="avatarUrl"
    :label="initial"
    class="mr-2 cursor-pointer"
    :size="size"
    :shape="shape"
    />
</template>