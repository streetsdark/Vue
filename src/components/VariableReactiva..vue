<script setup> 
import { ref } from 'vue'; // IMPORTANTE importamos ref para crear variable reactiva
                        // ref es una funcion que nos permite crear variables reactivas
let number = ref(0);

setInterval(() => {
    number.value++;
},1000);

</script>

<template>
    <h1>Variable Reactiva</h1>
    <h2>{{ number }}</h2>
</template>

<style>
    
</style>