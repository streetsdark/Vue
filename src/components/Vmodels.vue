<script setup>

import { ref } from 'vue'; // IMPORTANTE importamos ref para crear variable reactiva
                        // ref es una funcion que nos permite crear variables reactivas

const myId = ("patata"); //creamos variable reactiva
const myValue = ref("VALUE REACTIVO ACA"); //creamos variable reactiva con ref                   

</script>

<!-- en v-model no es necesario usar :value ni @input, ya que v-model hace ambas cosas automaticamente -->
<!-- v-model es una directiva que nos permite crear un enlace bidireccional entre el valor de un input y una variable -->
<template>

    <h1>Directiva v-Model</h1>
    <input type="text" :id="myId" v-model="myValue"> <!-- vinculamos el value con v-model -->
    <h2>{{ myValue }}</h2>
</template>

<style> 

</style>