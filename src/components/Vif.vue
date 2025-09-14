<script setup>
    const condition = false;
    const condition2 = false;
</script>
<!-- en v-if podemos usar v-else-if y v-else para crear condiciones multiples -->
<!-- v-if es una directiva que nos permite renderizar un elemento si se cumple una condicion -->

<template>
    <h1>Directiva V-IF, V-ELSEIF, V-ELSE</h1>
    <h2 v-if="condition">La Condicion se Cumple</h2> <!-- si se cumple la condicion -->
    <h2 v-else-if="condition2">La Condicion No se Cumple</h2>   <!-- si no se cumple la primera condicion pero si la segunda -->
    <h2 v-else>La Condicion No se Cumple</h2> <!-- si no se cumple ninguna condicion -->
</template>

<style>

</style>