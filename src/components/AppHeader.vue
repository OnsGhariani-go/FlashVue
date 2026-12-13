<script setup>
import logoFlashVue from './FlashVue.jpg'

defineProps({
  vueActive: { type: String, required: true },
  totalFavoris: { type: Number, required: true },
  peutAjouterCarte: { type: Boolean, required: true }
})

const emit = defineEmits(['changer-vue', 'ouvrir-ajout'])
</script>

<template>
  <header class="site-header">
    <div class="container header-flex">
      <div class="brand-section">
        <img :src="logoFlashVue" alt="Logo FlashVue" class="logo-img" />
        <div>
          <p class="eyebrow">APPLICATION DE RÉVISION</p>
          <h1>FlashVue</h1>
        </div>
      </div>

      <div class="header-buttons">
        <button
          type="button"
          class="btn-fav-toggle"
          @click="emit('changer-vue', vueActive === 'favoris' ? 'flashcards' : 'favoris')"
        >
          ★ Favoris ({{ totalFavoris }})
        </button>

        <button
          type="button"
          class="btn-add"
          :disabled="!peutAjouterCarte"
          @click="emit('ouvrir-ajout')"
        >
          + Nouvelle Carte
        </button>
      </div>
    </div>
  </header>
</template>