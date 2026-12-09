<script setup>
    import { ref } from 'vue';

    const fundo_modal = ref(null)

    defineProps({
        mensagem : String
    })

    function hidden(){
        fundo_modal.value.hidden = true
        fundo_modal.value.classList.add('escondido')
    }
</script>

<template>
    <div @click="hidden" ref="fundo_modal" class="fundo-modal">
        <div class="modal">
            <p>
                {{ mensagem }}
            </p>
        </div>
    </div>
</template>

<style scoped>
    .fundo-modal{
        height: 100dvh;
        width: 100vw;
        position: absolute;
        backdrop-filter: blur(5px);
        background-color: #025a8d23;
        align-content: center;
        top: 0;
        left: 0;
    }

    .modal{
        height: auto;
        width: 70%;
        max-width: 600px;
        border-radius: 10px 0 10px 0;
        border-left: 4px solid var(--borda);
        border-bottom: 4px solid var(--borda);

        font-family: cursive;
        background-color: var(--surface);
        padding: 1.5rem;
        color: var(--text-secondary);

        margin-left: auto;
        margin-right: auto;

        display: flex;
        flex-direction: column;
        gap: 20px;
    }
    .modal p{
        font-size: larger;
    }

    .escondido{
        display: none;
    }
</style>