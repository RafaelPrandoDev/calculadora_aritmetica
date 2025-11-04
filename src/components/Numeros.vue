<script setup>
    defineProps({ modelValue: Number, placeholder: String })
    const emit = defineEmits(['update:modelValue'])

    function updateValue(event) {
        emit('update:modelValue', Number(event.target.value))
    }
</script>

<template>
    <input class="m-1 p-1 text-center" type="number" :value="modelValue" @input="updateValue" :placeholder="placeholder" />
</template>