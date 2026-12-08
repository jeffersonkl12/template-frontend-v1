<script setup lang="ts">
import { lenisOptions } from '@boot/lenis.boot'
import HelloWorld from '@components/HelloWorld.vue'
import { VueLenis } from 'lenis/vue'
</script>

<template>
  <VueLenis root :options="lenisOptions" />
  <HelloWorld />
</template>
