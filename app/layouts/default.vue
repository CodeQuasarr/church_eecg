<script setup lang="ts">
import {fr} from "#ui/locale";
import TheHeader from "~/components/TheHeader.vue";
</script>

<template>
  <UApp :locale="fr">
    <TheHeader />
    <slot />
    <Footer />
  </UApp>
</template>

<style scoped>

</style>