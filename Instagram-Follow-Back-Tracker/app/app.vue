<script setup lang="ts">
// 每一頁都補上 canonical，指向正式網址(含子路徑與結尾斜線)，避免搜尋引擎把不同網址視為重複內容
const route = useRoute()
const siteUrl = useSiteUrl()

useHead({
  link: [
    {
      rel: 'canonical',
      // route.path 不含 baseURL；首頁為 '/'，其餘頁面補上結尾斜線以對應 generate 輸出的 /about/ 形式
      href: computed(() => {
        const path = route.path.replace(/^\//, '').replace(/\/?$/, '/')
        return siteUrl.absolute(path === '/' ? '' : path)
      }),
    },
  ],
})
</script>

<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
