<script setup>
import HelloWorld from "./components/HelloWorld.vue";
</script>

<template>
  <div class="env-banner env-prod">PRODUCTION Environment</div>
  <HelloWorld />
</template>

<style scoped>
.env-banner {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 9999;
  text-align: center;
  padding: 6px 0;
  font-size: 14px;
  font-weight: bold;
  letter-spacing: 2px;
  text-transform: uppercase;
}
.env-prod {
  background: #2d8cf0;
  color: #fff;
}
</style>
