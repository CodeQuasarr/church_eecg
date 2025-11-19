<script setup lang="ts">

import TheHome from "~/components/TheHome.vue";
import TheAbout from "~/components/TheAbout.vue";
import TheService from "~/components/TheService.vue";

definePageMeta({
  layout: 'default',
  title: 'Sanctuaire - Accueil',
  meta: [
    {
      name: 'description',
      content: 'Bienvenue au Sanctuaire, une communauté de foi vivante dédiée à partager l\'amour de Dieu avec tous ceux qui cherchent la paix et la spiritualité.'
    },
    {
      name: 'keywords',
      content: 'église, sanctuaire, foi, spiritualité, communauté, services religieux, ministères, événements religieux, Paris'
    }
  ]
})

</script>

<template>
  <div>
    <TheHome />
    <TheAbout />
    <TheService />
    <div class="html p-16 w-2xl mb-28"><div class="pt-6">pt-6</div></div>
  </div>
</template>

<style scoped>

</style>