<script setup>
    defineProps({ resultado: [Number, String] })
</script>

<template>
    <h2 class="text-center mt-2"><b>{{ resultado }}</b></h2>
</template>