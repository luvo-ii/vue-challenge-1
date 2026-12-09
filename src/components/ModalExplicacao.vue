<script setup>
    import { ref } from 'vue';

    const fundo_modal = ref(null)

    function hidden(){
        fundo_modal.value.hidden = true
        fundo_modal.value.classList.add('escondido')
    }
    function show(){
        fundo_modal.value.hidden = false
        fundo_modal.value.classList.remove('escondido')
    }
</script>

<template>
    <div @click="show" class="div-dica div-caracter">
        ?
    </div>
    <div @click="hidden" ref="fundo_modal" class="fundo-modal">
        <div class="modal">
            <p>
                O <span class="correto">"Bo?"</span> é um jogo de advinhar a palavra certa com 6 tentativas.
                As peças mostram o quão perto você está da <span class="correto">solução</span>.
            </p>
            <div class="div-caracteres">
                <div class="div-caracter div-caracter-junto bg-correto">A</div>
                <div class="div-caracter div-caracter-junto">N</div>
                <div class="div-caracter div-caracter-junto">I</div>
                <div class="div-caracter div-caracter-junto">M</div>
                <div class="div-caracter div-caracter-junto">E</div>
            </div>
            <div class="div-caracteres-letras">
                <p>
                    A letra
                    <span class="div-caracter div-caracter-sozinho bg-correto">A</span>
                    faz parte da palavra e está na posição correta.
                </p>
            </div>
            <div class="div-caracteres">
                <div class="div-caracter div-caracter-junto">P</div>
                <div class="div-caracter div-caracter-junto">U</div>
                <div class="div-caracter div-caracter-junto bg-quase-correto">R</div>
                <div class="div-caracter div-caracter-junto">O</div>
                <div class="div-caracter div-caracter-junto">S</div>
            </div>   
            <p>
                A letra
                <span class="div-caracter div-caracter-sozinho bg-quase-correto">R</span>
                faz parte da palavra mas em outra posição.
            </p>
            <div class="div-caracteres">
                <div class="div-caracter div-caracter-junto">P</div>
                <div class="div-caracter div-caracter-junto">U</div>
                <div class="div-caracter div-caracter-junto bg-errado">T</div>
                <div class="div-caracter div-caracter-junto">O</div>
                <div class="div-caracter div-caracter-junto">S</div>
            </div>   
            <p>
                A letra
                <span class="div-caracter div-caracter-sozinho bg-errado">R</span>
                não faz parte da palavra.
            </p>
            <p>Os acentos são preenchidos automaticamente, e não são considerados nas dicas.</p>
            <p>As palavras podem possuir letras repetidas.</p>
            <p>&copy; Este jogo é baseado no <a href="https://term.ooo/" target="_blank" class="quase-correto">Termo</a></p>        
        </div>
    </div>
</template>

<style scoped>
    .div-caracteres{
        display: flex;
        gap: 5px;
        height: 2rem;
    }
    .div-caracteres-letras{
        display: flex;
        gap: 5px;
        align-items: end;
    }
    .div-caracteres-letras p{
        text-wrap-mode: wrap;
    }
    .div-caracteres p{
        height: 1rem;
        line-height: 1rem;
    }
    .div-dica{
        font-size: 1.5rem;
        position: fixed;
        left: 20px;
        top: 20px;
        color: var(--text-primary);
        background-color: transparent;
        width: 35px;
        height: 35px;
        user-select: none;
        cursor: pointer;
    }
    .div-caracter-junto{
        font-size: 1.5rem;
        height: 40px;
        width: 40px;
        min-width: 40px;
    }
    .div-caracter-sozinho{
        height: 35px;
        width: 35px;
        min-width: 35px;
        font-size: 1.25rem;
        display: inline-flex;
        justify-content: center;
        align-items: center;
    }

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
        min-height: 50%;
        width: 70%;
        max-width: 600px;
        border-radius: 10px 0 10px 0;
        border-left: 4px solid #025A8D;
        border-bottom: 4px solid #025A8D;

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

    @media (max-width: 600px) {
        .div-caracter-junto{
            font-size: 1rem;
            height: 25px;
            width: 25px;
            min-width: 25px;            
        }
        .div-caracter-sozinho{
            font-size: 0.75rem;
            height: 20px;
            width: 20px;
            min-width: 20px;            
        }
        .modal p{
            font-size: 0.75rem;
        }
    }

    @media (max-width: 350px) {
        .modal{
            gap: 10px;
            padding: 1.5rem 1rem;
            width: 90%;
        }
        .modal p{
            font-size: 0.5rem;
        }
    }
</style>