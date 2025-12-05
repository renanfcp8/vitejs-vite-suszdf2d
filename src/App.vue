<script setup lang="ts"></script>

<template>
  <div class="app">
    <h1>Pokédex Vue 3</h1>

    <p v-if="loading">Carregando Pokémon...</p>
    <p v-if="error" class="erro">{{ error }}</p>

    <div class="lista" v-if="!loading && !error">
      <div
        class="pokemon-card"
        v-for="pokemon in pokemons"
        :key="pokemon.name"
        @click="buscarDetalhes(pokemon.url)"
      >
        <p>{{ pokemon.name.toUpperCase() }}</p>
      </div>
    </div>

    <div class="detalhes" v-if="detalhe">
      <h2>{{ detalhe.name.toUpperCase() }}</h2>
      <img :src="detalhe.sprites.front_default" />

      <h3>Tipos:</h3>
      <ul>
        <li v-for="t in detalhe.types" :key="t.type.name">
          {{ t.type.name }}
        </li>
      </ul>

      <h3>Habilidades:</h3>
      <ul>
        <li v-for="h in detalhe.abilities" :key="h.ability.name">
          {{ h.ability.name }}
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const pokemons = ref([]);
const detalhe = ref(null);
const loading = ref(false);
const error = ref(null);

async function carregarPokemons() {
  loading.value = true;
  try {
    const response = await fetch('https://pokeapi.co/api/v2/pokemon?limit=50');
    if (!response.ok) throw new Error('Erro ao carregar Pokémon');
    const data = await response.json();
    pokemons.value = data.results;
  } catch (err) {
    error.value = err.message;
  } finally {
    loading.value = false;
  }
}

async function buscarDetalhes(url) {
  try {
    detalhe.value = null;
    const response = await fetch(url);
    if (!response.ok) throw new Error('Erro ao carregar detalhes');
    detalhe.value = await response.json();
  } catch (err) {
    error.value = err.message;
  }
}

onMounted(() => {
  carregarPokemons();
});
</script>

<style>
.app {
  max-width: 900px;
  margin: auto;
  font-family: Arial;
  padding: 20px;
}
.lista {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}
.pokemon-card {
  padding: 10px;
  background: #eee;
  border-radius: 10px;
  text-align: center;
  cursor: pointer;
  transition: 0.2s;
}
.pokemon-card:hover {
  background: #d4d4ff;
}
.detalhes {
  margin-top: 30px;
  padding: 15px;
  background: #fafafa;
  border-radius: 12px;
}
.erro {
  color: red;
  font-weight: bold;
}
</style>
