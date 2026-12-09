<script setup>
import { onMounted, ref } from 'vue';

defineProps({
    letras: Object
})

const letra = ref([])
const primeira_linha = ['Q', 'W', 'E', 'R', 'T', 'Y', 'U', 'I', 'O', 'P']
const segunda_linha = ['A', 'S', 'D', 'F', 'G', 'H', 'J', 'K', 'L']
const terceira_linha = ['Z', 'X', 'C', 'V', 'B', 'N', 'M']

const emit = defineEmits(['tecla'])

onMounted(()=>{
    letra.value.forEach(element => {
        element.addEventListener('click', (event)=>{
            emit('tecla', event.target.textContent)
        })
    });
})
</script>

<template>
    <footer>
        <div class="linha">
            <div class="letra" ref="letra" 
                v-for="value in primeira_linha" 
                :class="{ 
                    'bg-correto' : letras[value] == 'correto',
                    'bg-quase-correto' : letras[value] == 'quase-correto',
                    'bg-errado' : letras[value] == 'errado'
                }"
            >{{ value }}</div>
        </div>
        <div class="linha">
            <div class="letra" ref="letra"
                v-for="value in segunda_linha"
                :class="{ 
                    'bg-correto' : letras[value] == 'correto',
                    'bg-quase-correto' : letras[value] == 'quase-correto',
                    'bg-errado' : letras[value] == 'errado'
                }"
            >{{ value }}
            </div>
            <div class="letra" @click="$emit('tecla', 'Backspace')"><img src="data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjkwIiBoZWlnaHQ9IjI1NSIgdmlld0JveD0iMCAwIDI5MCAyNTUiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxwYXRoIGQ9Ik0xOS44OTE0IDEyNy4yNTFMMTAzLjA2OCA0MEgyNzVWMjE2SDEwMy4xM0wxOS44OTE0IDEyNy4yNTFaIiBzdHJva2U9IiNGQUZBRkYiIHN0cm9rZS13aWR0aD0iMjYiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz4KPGxpbmUgeDE9IjEzIiB5MT0iLTEzIiB4Mj0iMTMwLjk0NyIgeTI9Ii0xMyIgdHJhbnNmb3JtPSJtYXRyaXgoMC43MDcxMDcgMC43MDcxMDcgLTAuNzY1MzY3IDAuNjQzNTk0IDExNSA4NikiIHN0cm9rZT0iI0ZBRkFGRiIgc3Ryb2tlLXdpZHRoPSIyNiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIi8+CjxsaW5lIHgxPSIxMyIgeTE9Ii0xMyIgeDI9IjEzMC45NDciIHkyPSItMTMiIHRyYW5zZm9ybT0ibWF0cml4KDAuNzA3MTA3IC0wLjcwNzEwNyAwLjc2NTM2NyAwLjY0MzU5NCAxMzMuNDY1IDE4Ny43ODYpIiBzdHJva2U9IiNGQUZBRkYiIHN0cm9rZS13aWR0aD0iMjYiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIvPgo8L3N2Zz4K" alt=""></div>
        </div>
        <div class="linha">
            <div class="letra" ref="letra"
                v-for="value in terceira_linha"
                :class="{ 
                    'bg-correto' : letras[value] == 'correto',
                    'bg-quase-correto' : letras[value] == 'quase-correto',
                    'bg-errado' : letras[value] == 'errado'
                }"
            >{{ value }}</div>
            <div class="letra enter" @click="$emit('enviar')">ENTER</div>
        </div>
    </footer>
</template>

<style scoped>
    footer{
        font-family: Arial, Helvetica, sans-serif;
        font-weight: 700;
        color: var(--text-primary);
        width: 90%;
        margin-top: 20px;
        margin-bottom: 20px;
        width: 100%;
    }
    .linha{
        display: flex;
        gap: 5px;
        width: 100%;
        justify-content: center;
        margin-bottom: 5px;
    }
    .letra{
        height: 8dvh;
        aspect-ratio: 2/3;
        text-align: center;
        align-content: center;
        background-color: var(--surface);
        border-radius: 5px;
        font-size: 2rem;
        user-select: none;
        cursor: pointer;
    }
    footer p{
        text-wrap-mode: nowrap;
    }
    .letra img{
        object-fit: cover;
        height: 30%;
    }
    .enter{
        padding: 0 5px;
    }
    @media (max-width: 600px) {
        .letra{
            font-size: medium;
            height: 6dvh;
        }
    }
    @media (max-width: 300px) {
        .letra{
            font-size: small;
            height: 6dvh;
        }
    }
</style>