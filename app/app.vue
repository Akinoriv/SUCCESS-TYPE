<template>
  <div>
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>

<script setup>
// Глобальные meta теги для всего приложения
useHead({
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' },
    { charset: 'utf-8' },
    { name: 'format-detection', content: 'telephone=no' }
  ],
  htmlAttrs: {
    lang: 'ru'
  }
})
</script>
