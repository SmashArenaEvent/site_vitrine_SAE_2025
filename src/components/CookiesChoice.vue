<template>
  <div
    v-if="visible"
    class="top-0 w-full h-screen fixed z-50 bg-[rgba(0,0,0,0.5)]"
  >
    <div class="relative h-full w-full flex justify-center">
      <section
        class="py-5 px-10 bg-Noir border-2 border-Tonic text-Blanc absolute w-full max-w-[800px] bottom-0 text-sm lg:text-base"
      >
        <p class="mb-4">
          Avec votre accord, nous utilisons des cookies...
          <RouterLink
            to="/PolitiqueDeConfidentialite"
            class="text-Tonic underline-offset-2 underline"
          >
            politique de confidentialité
          </RouterLink> .
        </p>

        <div class="flex mt-4 gap-5 -mx-3 lg:mx-0">
          <button @click="acceptCookies(true)" class="bg-Tonic h-8 text-Noir px-3">
            Tout accepter
          </button>

          <RouterLink to="/CookiesPersonalisation">
            <button @click="acceptCookies(false)" class="bg-Blanc h-8 text-Noir px-3">
              Personnaliser
            </button>
          </RouterLink>

          <button @click="acceptCookies(false)" class="h-8">
            Tout refuser
          </button>
        </div>
      </section>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const visible = ref(false)

function acceptCookies(all: boolean) {
  const preferences = {
    necessary: true,
    analytics: all,
    marketing: all
  }

  localStorage.setItem('cookiePreferences', JSON.stringify(preferences))
  visible.value = false
}

onMounted(() => {
  if (!localStorage.getItem('cookiePreferences')) {
    visible.value = true
  }
})
</script>
