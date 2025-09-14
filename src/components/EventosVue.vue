<script setup> 
import { ref } from 'vue'; // IMPORTANTE importamos ref para crear variable reactiva
                        // ref es una funcion que nos permite crear variables reactivas
let number = ref(0);

// creamos una funcion que sume 1 al numero siempre que se haga click y la vinculamos al h2, tambien podemos usar @click="number++" directamente
//cuando usamos ref para crear variable reactiva debemos usar .value para acceder o modificar su valor
const addOne = () => {
    number.value++;
}

</script>

<template>
    <h1 class="eventos">Eventos en Vue</h1> 
    <h2 @click="addOne">{{ number }}</h2>
</template>

<style>
.eventos{
    color: gold;
}
</style>