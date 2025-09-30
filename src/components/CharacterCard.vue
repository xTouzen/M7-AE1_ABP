<template>
  <div class="col-md-6 col-lg-4 mb-4">
    <div class="card h-100 shadow-sm">
      <div class="card-body">
        <h5 class="card-title text-primary">{{ character.nombre }}</h5>
        <p class="card-text">{{ character.descripcion }}</p>
      </div>
      <div class="card-footer bg-transparent">
        <small class="text-muted">ID: {{ character.id }}</small>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CharacterCard',
  props: {
    character: {
      type: Object,
      required: true
    }
  }
}
</script>

<style scoped>
.card {
  transition: transform 0.2s;
  border: none;
  border-radius: 12px;
}

.card:hover {
  transform: translateY(-5px);
}
</style>