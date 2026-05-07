<template>
  <main class="container">
    <h1 v-once>Comunicación entre componentes</h1>
    <CounterComponent :step="5" @update="last = $event" />
    <CounterComponent :initial="5" :step="2" @update="last = $event" />
    <CounterComponent :initial="14" @update="last = $event" />
    <p>Último valor actualizado: {{ last }}</p>
  </main>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import CounterComponent from './components/CounterComponent.vue';
const last = ref<number>(0);
</script>
