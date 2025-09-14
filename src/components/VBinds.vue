<script setup>

import { ref } from 'vue'; // IMPORTANTE importamos ref para crear variable reactiva
                        // ref es una funcion que nos permite crear variables reactivas

const myId = ("patata"); //creamos variable reactiva
const myValue = ref("VALUE REACTIVO ACA"); //creamos variable reactiva con ref                   

</script>

<template>

    <h1>Directiva v-Bind</h1>
    <input type="text" :id="myId" :value="myValue"> <!-- vinculamos el id y value con v-bind o los dos puntos : -->

</template>

<style> 

</style>