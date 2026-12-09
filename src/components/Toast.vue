<script setup>

</script>

<template>
    <div class="toast">
        Palavra inválida
    </div>
</template>

<style scoped>
    .toast{
        font-family: cursive;
        position: fixed;
        top: 75px;
        transform: translateX(-50%) translateY(0%);
        left: 50%;
        background-color: var(--borda);
        color: var(--text-primary);
        padding: 1.25rem;
        border-radius: 0 10px 0 10px;
    }
</style>