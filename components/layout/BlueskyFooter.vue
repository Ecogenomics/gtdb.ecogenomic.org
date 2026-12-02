<template>
  <div class="social-footer d-flex fill-height justify-center align-center">
    <span class="footer-label mr-3">Find us on:</span>

    <a
      href="https://bsky.app/profile/ace-gtdb.bsky.social"
      target="_blank"
      rel="noopener noreferrer"
      class="social-link d-flex align-center"
    >
      <img src="@/assets/images/bluesky.svg" alt="Bluesky Logo" class="social-icon" />
      <span class="ml-1">@ace-gtdb.bsky.social</span>
    </a>

    <span class="divider mx-3">|</span>

    <a
      href="https://www.linkedin.com/company/genome-taxonomy-database"
      target="_blank"
      rel="noopener noreferrer"
      class="social-link d-flex align-center"
    >
      <img src="@/assets/images/linkedin-logo.png" alt="LinkedIn Logo" class="social-icon" />
      <span class="ml-1">LinkedIn</span>
    </a>

    <span v-if="isDecember" class="ml-3">🦌🛷</span>
  </div>
</template>

<script lang="ts">
import Vue from 'vue';

export default Vue.extend({
  data: () => ({
    isDecember: false,
  }),
  mounted() {
    this.isDecember = new Date().getMonth() === 11;
  },
});
</script>

<style scoped>
.social-footer {
  background-color: #1E1E1E;
  color: #b7b7b7;
  font-size: 0.9rem;
}

.footer-label {
  color: #888888;
}

.divider {
  color: #4a4a4a;
}

.social-link {
  color: #b7b7b7;
  text-decoration: none;
  transition: color 0.2s ease;
}

.social-link:hover {
  color: #ffffff;
}

.social-icon {
  width: 20px;
  height: 20px;
  object-fit: contain;
}
</style>
