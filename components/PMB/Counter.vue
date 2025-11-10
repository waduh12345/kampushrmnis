<script setup>
import CountUp from 'vue-countup-v3';
import { ref, onMounted, onUnmounted } from 'vue';

const props = defineProps({
  dark: {
    type: Boolean,
    default: false,
  },
});

const visible = ref(false);
const wrapper = ref(null);
const offset = 500;

const counters = [
  { icon: 'mdi-account-group', endVal: 123, subtitle: 'Total Pendaftar' },
  { icon: 'mdi-account-convert', endVal: 456, subtitle: 'Total Proses' },
  { icon: 'mdi-account-check', endVal: 456, subtitle: 'Total Diterima' },
  { icon: 'mdi-account-remove', endVal: 456, subtitle: 'Total Ditolak' },
];

function runCounter() {
  const scrollPosition =
    document.documentElement.scrollTop || document.body.scrollTop;
  const topPosition = scrollPosition + offset;

  if (topPosition > wrapper.value.offsetTop) {
    visible.value = true;
  }
}

onMounted(() => {
  runCounter();
});
</script>

<template>
  <div
    ref="wrapper"
    v-scroll="runCounter"
    :class="{ dark: dark }"
    class="counter-wrap"
  >
    <v-container class="max-md">
      <v-row align="center" justify="center" class="root">
        <v-col v-for="(counter, index) in counters" :key="index" sm="3">
          <div class="counter-item">
            <v-icon class="icon">{{ counter.icon }}</v-icon>
            <div class="text">
              <p class="text-h6">
                {{ !visible ? 0 : '' }}
                <count-up
                  v-if="visible"
                  :start-val="0"
                  :end-val="counter.endVal"
                />
              </p>
              <p class="counter-subtitle">{{ counter.subtitle }}</p>
            </div>
          </div>
        </v-col>
      </v-row>
    </v-container>
  </div>
</template>

<style scoped lang="scss">
.counter-wrap {
  margin-bottom: 2rem;
  position: relative;
  &.dark {
    background: $palette-primary-main;
    .counter-item {
      color: $palette-common-white;
      .icon {
        color: $palette-common-white;
      }
    }
  }
}

.counter-item {
  align-items: center;
  justify-content: center;
  gap: 2rem;
  @include breakpoints-up(md) {
    display: flex;
  }
  @include breakpoints-down(sm) {
    text-align: center;
  }
  @include breakpoints-down(xs) {
    display: flex;
    text-align: left;
    margin-bottom: $spacing2;
  }
  .counter-subtitle {
    font-size: 16px;
  }

  .icon {
    width: 20px;
    height: 20px;
    font-size: 40px;
    // line-height: 40px;
    color: $palette-primary-main;
    margin-bottom: 1rem;
  }
  .text {
    h4 {
      @include use-theme(color, $palette-primary-dark, $palette-primary-light);
      font-weight: bold;
    }
  }
}
</style>
