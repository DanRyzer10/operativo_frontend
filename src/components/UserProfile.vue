<script setup lang="ts">
    import { Avatar } from 'primevue';
import { inject } from 'vue';

    const {username,avatarUrl,size,shape} = defineProps<{
        username?: string;
        avatarUrl: string;
        size: 'small' | 'large' | 'xlarge';
        shape: 'circle' | 'square';
    }>();

    const initial = username? username.charAt(0).toUpperCase() : undefined
    const isLoading :any = inject('isLoading');

    const onClick = () => {
        isLoading!.value = !isLoading!.value;
    }

</script>
<template>
    <Avatar
    @click="onClick"
    :image="avatarUrl"
    :label="initial"
    class="mr-2 cursor-pointer"
    :size="size"
    :shape="shape"
    />
</template>