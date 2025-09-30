<template>
  <div class="container mt-4">
    <h2 class="text-center mb-4">Lista de Personajes</h2>
    <div class="row">
      <CharacterCard 
        v-for="personaje in personajes" 
        :key="personaje.id"
        :character="personaje"
      />
    </div>
  </div>
</template>

<script>
import CharacterCard from './CharacterCard.vue'

export default {
  name: 'CharacterList',
  components: {
    CharacterCard
  },
  props: {
    personajes: {
      type: Array,
      required: true
    }
  }
}
</script>