<script setup lang="ts">
import { ref, defineAsyncComponent } from 'vue'

const HotFloatingContainer = defineAsyncComponent(() =>
  import('@fkupme/hot-components').then(m => m.HotFloatingContainer)
)

const isOpen = ref(false)
</script>

<template>
  <div>
    <ClientOnly>
      <HotFloatingContainer
        :visible="isOpen"
        :default-x="20"
        :default-y="20"
        :default-width="520"
        :default-height="860"
        :closable="true"
        title="Звонилка"
        @close="isOpen = false"
      >
        <iframe
          src="http://localhost:58259/"
          title="Flutter App"
          width="100%"
          height="100%"
          frameborder="0"
          allow="camera; microphone; fullscreen; display-capture"
          style="display: block;"
        />
      </HotFloatingContainer>
    </ClientOnly>

    <UPageHero
      title="Звонилка"
      description="Звони прямо из браузера."
      :links="[{
        label: 'Открыть звонилку',
        icon: 'i-lucide-phone',
        size: 'xl',
        onClick: () => isOpen = true
      }]"
    />
  </div>
</template>

