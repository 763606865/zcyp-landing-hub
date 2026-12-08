<script setup lang="ts">
// 合从在线客服：放在 </body> 前。渠道 ID 来自 NUXT_PUBLIC_HECONG_CHANNEL_ID。
const hecongChannelId = useRuntimeConfig().public.hecongChannelId

useHead({
  script: hecongChannelId
    ? [
        {
          src: 'https://assets.aihecong.com/sdk/hecong.js',
          async: true,
          tagPosition: 'bodyClose',
          'data-channel-id': hecongChannelId,
        },
      ]
    : [],
})
</script>

<template>
  <div class="app-root">
    <NuxtRouteAnnouncer />
    <SiteHeader />
    <main>
      <NuxtPage />
    </main>
    <!-- 旧版宣传页页脚，注释保留备用；现统一使用 zcyp-web 的 PortalFooter 页脚 -->
    <!-- <SiteFooter /> -->
    <PortalFooter />
    <FloatingActions />
  </div>
</template>
