<template>
  <div class="home">
    <CharacterList :personajes="personajes" />
  </div>
</template>

<script>
import CharacterList from '@/components/CharacterList.vue'

export default {
  name: 'HomeView',
  components: {
    CharacterList
  },
  data() {
    return {
      personajes: []
    }
  },
  async mounted() {
    try {
      const response = await fetch('http://localhost:4000/Personajes')
      this.personajes = await response.json()
    } catch (error) {
      console.error('Error cargando personajes:', error)
    }
  }
}
</script>

<style>
.home {
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 100vh;
  padding: 20px 0;
}
</style>