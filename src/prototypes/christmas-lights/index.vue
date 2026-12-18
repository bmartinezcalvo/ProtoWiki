<script setup lang="ts">
definePage({
  meta: {
    platform: 'web',
  },
})

import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

import ArticleLive from '@/components/article/ArticleLive.vue'
import ChromeWrapper from '@/components/chrome/ChromeWrapper.vue'
import ChristmasLights from './ChristmasLights.vue'

const editing = ref(false)
const article = computed(() => 'Christmas')

/** Lights on whenever the Visual Editor's suggestions toggle (lightbulb) is on. */
const lightsOn = ref(false)
let observer: MutationObserver | null = null

onMounted(() => {
  const check = () => {
    lightsOn.value = !!document.querySelector('.ve-editor--suggestions')
  }
  observer = new MutationObserver(check)
  observer.observe(document.body, { subtree: true, childList: true, attributes: true, attributeFilter: ['class'] })
  check()
})
onBeforeUnmount(() => observer?.disconnect())
</script>

<template>
  <ChromeWrapper>
    <ArticleLive v-model:editing="editing" editable start-in-edit-mode :article="article" />
  </ChromeWrapper>
  <Teleport to="body">
    <ChristmasLights v-if="editing && lightsOn" />
  </Teleport>
</template>
