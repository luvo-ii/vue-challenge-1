<script setup>
    import { computed, onMounted, ref } from 'vue';
    import palavras from '@/assets/lexico.txt?raw'
    import Modal from './Modal.vue';
    import Toast from './Toast.vue';
    import Footer from '@/components/Footer.vue';

    const div_caractere = ref([])
    const div_index = ref(null)
    const palavra = ref('')
    const tentativa = ref(0)
    const letras = 5
    const espaco = ref(null)
    const acabou = ref(false)
    const invalido = ref(false)
    const mensagem = ref('')
    const palavra_inteira = ref('')
    const limite = 5
    const todas_letras = ref({
        'Q':'neutro','W':'neutro','E':'neutro','R':'neutro','T':'neutro','Y':'neutro','U':'neutro','I':'neutro','O':'neutro','P':'neutro',
        'A':'neutro','S':'neutro','D':'neutro','F':'neutro','G':'neutro','H':'neutro','J':'neutro','K':'neutro','L':'neutro',
        'Z':'neutro','X':'neutro','C':'neutro','V':'neutro','B':'neutro','N':'neutro','M':'neutro'
    })
    const inicio = computed(()=>{
        return tentativa.value * letras
    })
    const final = computed(()=>{
        return (inicio.value - 1) + letras
    })

    function editar(event){
        espaco.value = event.target

        div_caractere.value.forEach((el, index) => {
            // remove visualmente qual espaço é editado
            el.classList.remove('edit')

            // pra ver o index de qual clicou
            if(el == espaco.value && index >= inicio.value && index <= final.value){
                div_index.value = index
            }
        })

        // mostra qual espaço vai ser editado
        div_caractere.value[div_index.value].classList.add('edit')

        // remove e recria o evento
        div_caractere.value[div_index.value].removeEventListener('keydown', selecionarLetra)
        div_caractere.value[div_index.value].addEventListener('keydown', selecionarLetra)
    }

    function selecionarLetra(event){
        const apenasLetra = /^[a-zA-Z]$/

        // escrever
        const tecla = event.key || event
        if(apenasLetra.test(tecla)){
            div_caractere.value[div_index.value].textContent = tecla.toUpperCase()

            if(div_index.value != final.value && div_index != null){
                div_caractere.value[div_index.value].classList.remove('edit')
                div_index.value += 1
                div_caractere.value[div_index.value].classList.add('edit')
            }
        }

        // apagar
        if(tecla == 'Backspace' || tecla == 'Delete'){
            if(div_caractere.value[div_index.value].textContent != ''){
                div_caractere.value[div_index.value].textContent = ''
            }

            else if(div_index.value != inicio.value && div_index != null){
                div_caractere.value[div_index.value].classList.remove('edit')
                div_index.value -= 1
                div_caractere.value[div_index.value].textContent = ''
                div_caractere.value[div_index.value].classList.add('edit')
            }
        }
    }  

    function enviar(){
        const termo = div_caractere.value.filter((caracter, index) =>
            index >= inicio.value && index <= final.value && caracter.textContent !== ''
        )
        const termo_junto = termo.map(caracter => {
            return caracter.textContent.normalize("NFD").replace(/[\u0300-\u036f]/g, "")
        })

        // verificando se há espaços vazios
        if(termo.length != 5) return

        // palavra existe?
        let palavra_existe = false
        palavras.split(/\n/).forEach((palavra_com_acento, i) => {
            const palavra_sem_acento = palavra_com_acento.normalize("NFD").replace(/[\u0300-\u036f]/g, "").toUpperCase()
            if(
                termo_junto.join("") == palavra_sem_acento ||
                termo_junto.join("") == palavra_com_acento.toUpperCase()
            ){
                palavra_existe = true
            }
        })

        if(palavra_existe == false){
            invalido.value = true
            setTimeout(()=>{
                invalido.value = false
            }, 2000)
        }
        if(invalido.value == true){
            return
        }

        let letras = {}
        palavra.value.forEach(el => {
            const letra_sem_acento = el.normalize("NFD").replace(/[\u0300-\u036f]/g, "").toUpperCase()
            if(!(letra_sem_acento in letras)){
                letras[letra_sem_acento] = 1
            }else{
                letras[letra_sem_acento] = letras[letra_sem_acento] + 1
            }
        })
        
        // loop para os verdes
        termo.forEach((el, index) => {
            el.classList.remove('edit')
            const letra = palavra.value[index].normalize("NFD").toUpperCase()
            // deixando as letras sem acento
            const letra_enviada = el.textContent.normalize("NFD").toUpperCase()
            if(
                letra_enviada.replace(/[\u0300-\u036f]/g, "") === letra.replace(/[\u0300-\u036f]/g, "")
            ){
                div_caractere.value[inicio.value + index].classList.add('bg-correto')
                letras[letra_enviada] = letras[letra_enviada] - 1
                todas_letras.value[letra_enviada] = 'correto'
            }
        })

        // loop para os amarelos e errados
        termo.forEach((el, index) => {
            const letra_enviada = el.textContent.normalize("NFD").replace(/[\u0300-\u036f]/g, "").toUpperCase()

            if (letra_enviada in letras && !div_caractere.value[inicio.value + index].classList.contains('bg-correto')){
                if(letras[letra_enviada] > 0){
                    div_caractere.value[inicio.value + index].classList.add('bg-quase-correto')
                    letras[letra_enviada] = letras[letra_enviada] - 1
                    todas_letras.value[letra_enviada] = 'quase-correto'
                }else{
                    div_caractere.value[inicio.value + index].classList.add('bg-errado')
                    todas_letras.value[letra_enviada] = 'errado'
                }
            }else if(!(letra_enviada in letras)){
                div_caractere.value[inicio.value + index].classList.add('bg-errado')
                todas_letras.value[letra_enviada] = 'errado'
            }            
        })

        acabouOuNao(termo)
    }

    function acabouOuNao(termo){
        if(tentativa.value > limite){
            document.removeEventListener('keydown', escutarTeclas)
        }

        let letras_certas = 0
        termo.forEach(el => {
            if(el.classList.contains('bg-correto')){
                letras_certas += 1
            }
        })

        if(letras_certas == 5){
            acabou.value = true
            vitoria()
        }else if(tentativa.value < limite){
            // fez uma tentativa
            tentativa.value += 1

            // reiniciar linha
            div_index.value = inicio.value
            div_caractere.value[div_index.value].removeEventListener('keydown', selecionarLetra)
            div_caractere.value[div_index.value].addEventListener('keydown', selecionarLetra)
        }else{
            acabou.value = true
            derrota()
        }
    }

    function vitoria(){
        mensagem.value = 'Parabéns Ray!'
    }

    function derrota(){
        mensagem.value = 'Que pena, a palavra correta era ' + palavra_inteira.value
    }

    function escutarTeclas(event){
        if(event.key == 'ArrowLeft' && div_index.value > inicio.value){
            div_caractere.value[div_index.value].classList.remove('edit')
            div_index.value -= 1
            div_caractere.value[div_index.value].classList.add('edit')
        }
        else if(event.key == 'ArrowRight' && div_index.value < final.value){
            div_caractere.value[div_index.value].classList.remove('edit')
            div_index.value += 1
            div_caractere.value[div_index.value].classList.add('edit')
        }

        if(event.key == 'Enter'){
            enviar()
        }
    }

    onMounted(()=>{
        // lógica das setas
        document.addEventListener('keydown', escutarTeclas)

        const palavras_separadas = palavras.split(/\n/)
        const int_aleatorio = Math.ceil(Math.random() * (palavras_separadas.length))
        palavra.value = palavras_separadas[int_aleatorio]
        palavra.value = palavra.value.split("")
        palavra.value = ['t', 'e', 'r', 'm', 'o']
        palavra_inteira.value = palavras_separadas[int_aleatorio]
        console.log(palavra_inteira.value)
    })
</script>

<template>
    <main>
        <div class="div-caracteres">
            <div 
                v-for="(index) in 5"
                :key="index"
                ref="div_caractere" 
                @click="editar" 
                class="div-caracter"
                tabindex="0"
            ></div>
            <div 
                v-for="(index) in 5"
                :class="{ 'bg-desativado' : tentativa < 1 }"
                :key="index"
                ref="div_caractere" 
                @click="editar" 
                class="div-caracter"
                tabindex="0"
            ></div>
            <div 
                v-for="(index) in 5"
                :class="{ 'bg-desativado' : tentativa < 2 }"
                :key="index"
                ref="div_caractere" 
                @click="editar" 
                class="div-caracter"
                tabindex="0"
            ></div>
            <div 
                v-for="(index) in 5"
                :class="{ 'bg-desativado' : tentativa < 3 }"
                :key="index"
                ref="div_caractere" 
                @click="editar" 
                class="div-caracter"
                tabindex="0"
            ></div>
            <div 
                v-for="(index) in 5"
                :class="{ 'bg-desativado' : tentativa < 4 }"
                :key="index"
                ref="div_caractere" 
                @click="editar" 
                class="div-caracter"
                tabindex="0"
            ></div>
            <div 
                v-for="(index) in 5"
                :class="{ 'bg-desativado' : tentativa < 5 }"
                :key="index"
                ref="div_caractere" 
                @click="editar" 
                class="div-caracter"
                tabindex="0"
            ></div>
        </div>   
        <Modal v-if="acabou" :mensagem />
        <Transition name="toast">
            <Toast v-if="invalido" />
        </Transition>
    </main>
    <Footer v-on:tecla="selecionarLetra" v-on:enviar="enviar" :letras="todas_letras" />
</template>

<style scoped>
    main{
        width: 80vw;
        margin-top: 10vh;
        margin-inline: 10vw;
    }
    .div-caracteres{
        display: grid;
        gap: 5px;
        grid-template-columns: repeat(5, minmax(40px, 79px));
        justify-content: center;
        height: auto;
    }
    .div-caracter{
        flex: 1;
        background-color: transparent;
        border-color: #aaa;
        user-select: none;
        cursor: pointer;
        font-size: 3rem;
        font-weight: 800;
    }
    .div-caracter:focus{
        outline: none;
    }
    .edit{
        border-bottom: 6px solid;
    }

    /* transition */
    .toast-enter-from,
    .toast-leave-to{
        top: 0px;
        transform: translateX(-50%) translateY(-200%);
    }
    .toast-enter-to,
    .toast-leave-from{
        top: 75px;
        transform: translateX(-50%) translateY(0%);
    }
    .toast-enter-active,
    .toast-leave-active{
        transition: all .4s ease;
    }

    @media (max-width: 600px) {
        .div-caracter{
            font-size: 1.5rem;
        }
    }
</style>