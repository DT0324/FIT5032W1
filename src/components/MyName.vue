<template>
    <p
        @click="handleClick"
        :class="['name', { active: isActive }]"
    >
        Jiahui Qing 
    </p>
</template>

<script setup>
import { ref } from 'vue'

const isActive = ref(false)

function handleClick() {
    isActive.value = !isActive.value
    alert('你好，我是Jiahui Qing！')
}
</script>

<style scoped>
.name {
    font-size: 1.5rem;
    color: var(--color-text);
    cursor: pointer;
    text-align: center;
    transition: color 0.3s;
}

.name:hover {
    color: #42b983; 
    text-decoration: underline;
}
</style>