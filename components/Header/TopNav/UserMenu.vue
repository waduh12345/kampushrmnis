<template>
  <nav class="user-menu">
    <v-btn
      v-if="isDesktop"
      href="/pmb"
      color="primary"
      variant="flat"
    >
      PMB
    </v-btn>
    <v-btn
      v-if="isDesktop"
      href="https://siakad.stiabayuangga.com/login"
      color="primary"
      variant="flat"
    >
      Login
    </v-btn>
  </nav>
</template>

<style lang="scss" scoped>
@import '../header-style.scss';
</style>

<script>
import link from '@/assets/text/link';
import Settings from './Settings';

export default {
  components: {
    'setting-menu': Settings,
  },
  data() {
    return {
      link,
      loaded: false,
    };
  },
  computed: {
    isDesktop() {
      const smUp = this.$vuetify.display.smAndUp;
      return smUp;
    },
  },
  mounted() {
    this.loaded = true;
  },
};
</script>
