<script setup>
    import { reactive, computed } from 'vue';
    import Numeros from './Numeros.vue';
    import Operador from './Operador.vue';
    import Resultado from './Resultado.vue';

    const dados = reactive({
        number1: 0,
        number2: 0,
        operador: '+'
    })

    const resultado = computed(() => {
        switch (dados.operador) {
            case '+':
                return dados.number1 + dados.number2;
            case '-':
                return  dados.number1 - dados.number2;
            case '*':
                return  dados.number1 * dados.number2;
            case '/':
                return  dados.number2 !== 0
                ? (dados.number1 / dados.number2).toFixed(2)
                : 'Não é possível dividir por 0';
            default:
                return 0;
        }
    })
</script>

<template>
    <div class="calculadora">
        <h1 class="mb-4 text-center">Calculadora</h1>
        <Numeros :modelValue="dados.number1" @update:modelValue="val => dados.number1 = val"/>
        <Numeros :modelValue="dados.number2" @update:modelValue="val => dados.number2 = val"/>
        <br />
        <Operador :modelValue="dados.operador" @update:modelValue="val => dados.operador = val" />
        <Resultado :resultado="resultado" />
    </div>
</template>

<style scoped>
    .calculadora {
        color: white;
        margin: 4em auto;
        max-width: 440px;
        padding: 1rem;
        border-radius: 20px;
        background-color: rgb(7, 156, 156);
    }
</style>