<script setup>
let myCondition = true;
</script>


<!-- en v-bind podemos usar objetos para agregar o quitar clases dinamicamente -->
<!-- :class seguido de la condicion, para agg mas clases una coma seguido del nombre de la clase mas la condicion -->
<template>
    <h1>Clases Dinamicas</h1>
    <h2 :class="{highlight:myCondition, red:false}">Hola Soy una Clase Dinamica Puedo ser Amarillo Verdadero o Falso Rojo </h2>
</template>

<style>
.highlight {
    background-color: yellow;
}

.red {
    background-color: red;
}
</style>