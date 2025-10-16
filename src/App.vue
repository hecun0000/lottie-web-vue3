<template>
  <div>
    <h2 style="text-align:center">Lottie Web Vue3 Demo</h2>
    <LottiePlayer :path="'/json/animation.json'" style="display:flex;justify-content:center;"/>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import LottiePlayer from './components/LottiePlayer.vue'

export default defineComponent({
  components: { LottiePlayer }
})
</script>
