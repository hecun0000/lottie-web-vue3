<!--
 * @author: JiangYuan 1639568328@qq.com
 * @date: Do not edit
 * @lastEditors: JiangYuan
 * @lastEditTime: Do not edit
-->
<template>
  <div ref="container" :style="containerStyle"></div>
</template>

<script lang="ts">
import { defineComponent, onMounted, ref, PropType } from 'vue'

export default defineComponent({
  props: {
    path: { type: String as PropType<string>, required: true },
    loop: { type: Boolean as PropType<boolean>, default: true },
    autoplay: { type: Boolean as PropType<boolean>, default: true },
    containerStyle: { type: Object as PropType<Record<string,any>>, default: () => ({ width: '100%', height: '400px' }) }
  },
  setup(props) {
    const container = ref<HTMLElement | null>(null)

    onMounted(async () => {
      const lottieModule = await import('lottie-web')
      const lottie = lottieModule.default
      if (container.value) {
        lottie.loadAnimation({
          container: container.value,
          renderer: 'svg',
          loop: props.loop,
          autoplay: props.autoplay,
          path: props.path
        })
      }
    })

    return { container }
  }
})
</script>
