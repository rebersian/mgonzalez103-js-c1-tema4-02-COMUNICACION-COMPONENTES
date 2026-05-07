<template>
  <main class="container">
    <section class="card">
      <h2>Contador</h2>
      <p :class="{ big: count >= 10 }">Valor: {{ count }}</p>

      <div class="row">
        <button class="btn" @click="decrement">-{{ step }}</button>
        <button class="btn" @click="increment">+{{ step }}</button>
      </div>
      <hr />

      <h3>Operaciones:</h3>
      <p>Cuadrado: {{ square }}</p>
      <p>Factorial: {{ factorial }}</p>
    </section>
  </main>
</template>

<script setup lang="ts">
import { useCounterMath } from '@/composables/useCounterMath.ts';
import type { CounterProps } from '@/models/counter-props.interface.ts';
import { ref, watch } from 'vue';

const props = withDefaults(defineProps<CounterProps>(), { initial: 0, step: 1 });

const emit = defineEmits<{ (e: 'update', value: number): void }>();

const count = ref<number>(props.initial);

function increment() {
  count.value += props.step;
}
function decrement() {
  count.value -= props.step;
}

watch(count, (v) => {
  emit('update', v);
});

const { square, factorial } = useCounterMath(count);
</script>
