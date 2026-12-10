<script lang="ts" setup>
import { Button } from '@/components/ui/button'
import MaterialSymbolsErrorOutline from '~icons/material-symbols/error-outline'
import MaterialSymbolsForwardMediaRounded from '~icons/material-symbols/forward-media-rounded'
import type { PropType } from 'vue'

defineProps({
  error: {
    type: Error as PropType<Error>,
    default: () => new Error('Unknown error')
  }
})

// Purga lo que JS puede purgar y recarga desde la red, no desde caché
const reload = async () => {
  try {
    const regs = (await navigator.serviceWorker?.getRegistrations()) ?? []
    const keys = (await window.caches?.keys()) ?? []
    await Promise.allSettled([
      ...regs.map((r) => r.unregister()),
      ...keys.map((k) => window.caches.delete(k)),
      // trae index.html de github.io y pisa la copia del caché HTTP
      fetch(import.meta.env.BASE_URL, { cache: 'reload', signal: AbortSignal.timeout(5000) })
    ])
  } finally {
    location.reload()
  }
}
</script>
<template>
  <div
    class="m-auto flex w-full max-w-[30rem] flex-col gap-4 rounded-lg p-4 outline-dashed outline-offset-4 outline-destructive @container"
  >
    <div
      class="flex w-full flex-col-reverse justify-between text-destructive @sm:flex-row @sm:items-end @sm:gap-4"
    >
      <div>
        <h1 class="break-all text-2xl">{{ error.name ?? 'Error' }}</h1>
      </div>
      <MaterialSymbolsErrorOutline class="h-12 w-12 shrink-0 self-end @sm:self-center" />
    </div>
    <p>{{ error.message ?? 'An unknown error occurred.' }}</p>
    <div class="flex flex-col-reverse justify-end gap-2 @sm:flex-row">
      <RouterLink :to="{ name: 'home' }">
        <Button variant="ghost">Return to home</Button>
      </RouterLink>
      <Button variant="destructive" class="gap-2" @click="reload">
        <MaterialSymbolsForwardMediaRounded />
        <span>Reload page</span>
      </Button>
    </div>
  </div>
</template>
