<template>
  <a
    href="https://elixir-denmark.org/"
    target="_blank"
    @click="trackClick"
  >
    <div class="logo"></div>
  </a>
</template>

<script lang="ts">
import Vue from 'vue';

export default Vue.extend({
  name: "ElixirLogo",
  methods: {
    trackClick() {
      window.plausible("elixir-logo-click", { props: { location: "header" } });
    }
  }
})
</script>


<style scoped>
.logo {
  background: url("~/assets/images/elixir-dk-logo/elixir-logo-white.svg") no-repeat top center;
  width: 100%;
  height: 100%;
  background-size: contain;
  transition: all 0.1s ease-in;
}

.logo:hover {
  opacity: 0.3;
}
</style>
