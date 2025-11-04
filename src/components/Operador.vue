<script setup>
    defineProps({ modelValue: String })
    const emit = defineEmits(['update:modelValue'])
</script>

<template>
    <select class="p-1 mt-2 text-center" :value="modelValue" @change="event => emit('update:modelValue', event.target.value)">
        <option value="+">Somar</option>
        <option value="-">Subtrair</option>
        <option value="/">Dividir</option>
        <option value="*">Multiplicar</option>
    </select>
</template>