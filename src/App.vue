<script setup>
import HeaderComponents from './components/HeaderComponents.vue' //importamos el componente desde aca y luego lo mostramos en el template
import VarianbleReactiva from './components/VariableReactiva..vue' //importamos el componente desde aca y luego lo mostramos en el template
import EventosVue from './components/EventosVue.vue'  //importamos el componente desde aca y luego lo mostramos en el template
import VBinds from './components/VBinds.vue' //V-Bind componente
import Vmodels from './components/Vmodels.vue'
import ClasesDinamicas from './components/ClasesDinamicas.vue' //importamos el componente desde aca y luego lo mostramos en el template
import Vif from './components/Vif.vue' //importamos el componente desde aca y luego lo mostramos en el template

// el setup es version nueva y manera de organizar codigo es diferente

</script>

<template>
  <h1 class="title">Hola a Todos</h1>

  <HeaderComponents />

  <VarianbleReactiva />

  <EventosVue />

  <VBinds />

  <Vmodels />

  <ClasesDinamicas />

  <Vif />




</template>



<!--el scoped hace que los estilos solo apliquen a este componente si lo quitamos es mejor-->
<style scoped>
.title {
  color: red;
  background-color:blue ;
} 
</style>

