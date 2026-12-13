<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  card: { type: Object, required: true },
  chapitre: { type: Object, default: null }
})

const emit = defineEmits([
  'valider-acquise',
  'reinitialiser',
  'toggle-favori',
  'supprimer'
])

const isFlipped = ref(false)
const menuOuvert = ref(false)
const reponseDevoir = ref('')
const devoirValide = ref(false)
const resultatDevoir = ref(null) // null | { ok: boolean, message: string }

const STOP_WORDS = new Set([
  'le', 'la', 'les', 'un', 'une', 'des', 'du', 'de', 'd', 'l',
  'et', 'ou', 'mais', 'donc', 'or', 'ni', 'car',
  'est', 'sont', 'etre', 'avoir', 'a', 'ont', 'qui', 'que', 'quoi',
  'pour', 'par', 'sur', 'dans', 'avec', 'sans', 'en', 'au', 'aux',
  'ce', 'cet', 'cette', 'ces', 'son', 'sa', 'ses', 'leur', 'leurs'
])

function normaliser(texte) {
  return (texte || '')
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .replace(/[^a-z0-9\s]/g, ' ')
    .replace(/\s+/g, ' ')
    .trim()
}

function motsCles(texte) {
  return normaliser(texte)
    .split(' ')
    .filter(mot => mot.length > 1 && !STOP_WORDS.has(mot))
}

// Tant que le devoir n'est pas validé après saisie, la carte ne peut pas se retourner
const peutRetournerCarte = computed(() => devoirValide.value)

function basculerCarte() {
  if (!peutRetournerCarte.value) return
  isFlipped.value = !isFlipped.value
}

function validerDevoir() {
  const saisie = reponseDevoir.value.trim()
  if (!saisie) return

  devoirValide.value = true

  const attendus = [...new Set(motsCles(props.card.answer))]
  const donnes = new Set(motsCles(saisie))

  if (attendus.length === 0) {
    const ok = normaliser(saisie) === normaliser(props.card.answer)
    resultatDevoir.value = {
      ok,
      message: ok
        ? 'Réponse correcte ! Carte automatiquement acquise. Vous pouvez maintenant consulter la réponse.'
        : 'Réponse incomplète. Vous pouvez maintenant consulter la réponse et réessayer.'
    }
    if (ok) emit('valider-acquise', props.card.id)
    return
  }

  let trouves = 0
  for (const mot of attendus) {
    if (donnes.has(mot)) trouves++
  }

  const ratio = trouves / attendus.length
  const pourcentage = Math.round(ratio * 100)
  const estCorrecte = ratio >= 0.6

  resultatDevoir.value = {
    ok: estCorrecte,
    message: estCorrecte
      ? `Réponse correcte (${pourcentage}% des notions clés trouvées) — Carte acquise ! Bouton "Voir la réponse" débloqué.`
      : `Réponse incomplète (${pourcentage}% des notions clés trouvées) — Bouton "Voir la réponse" débloqué.`
  }

  if (estCorrecte) {
    emit('valider-acquise', props.card.id)
  }
}

watch(() => props.card.id, () => {
  isFlipped.value = false
  menuOuvert.value = false
  reponseDevoir.value = ''
  devoirValide.value = false
  resultatDevoir.value = null
})

function onKeydown(e) {
  const tag = e.target?.tagName?.toLowerCase()
  if (tag === 'input' || tag === 'textarea' || tag === 'select') return
  if ((e.key === 'f' || e.key === 'F') && peutRetournerCarte.value) {
    isFlipped.value = !isFlipped.value
  }
}

onMounted(() => window.addEventListener('keydown', onKeydown))
onUnmounted(() => window.removeEventListener('keydown', onKeydown))
</script>

<template>
  <div class="card-container">
    <div
      class="flip-card"
      :class="{ 'is-flipped': isFlipped }"
      :style="{ cursor: peutRetournerCarte ? 'pointer' : 'default' }"
      @click="basculerCarte"
    >
      <div class="flip-card-inner">
        <!-- Recto -->
        <div class="flip-card-front">
          <div class="card-top-bar" @click.stop>
            <span class="fav-tag">
              {{ card.isFavorite ? '★ Favori' : '' }}
              <span v-if="chapitre" style="color: #64748b; font-size: 0.78rem; margin-left: 6px;">
                {{ chapitre.matiere }} — {{ chapitre.chapitre }}
              </span>
            </span>

            <div class="menu-container">
              <button
                type="button"
                class="btn-dots"
                @click="menuOuvert = !menuOuvert"
              >
                ⋮
              </button>
              <div v-if="menuOuvert" class="dropdown-menu">
                <button
                  type="button"
                  @click="emit('toggle-favori', card.id); menuOuvert = false"
                >
                  {{ card.isFavorite ? 'Retirer des favoris' : 'Ajouter aux favoris' }}
                </button>
                <button
                  type="button"
                  class="btn-delete-opt"
                  @click="emit('supprimer', card.id); menuOuvert = false"
                >
                  Supprimer la carte
                </button>
              </div>
            </div>
          </div>

          <span class="card-label">QUESTION (DEVOIR)</span>
          <p style="font-size: 1.15rem; font-weight: bold; margin: 0;">{{ card.question }}</p>
          <span class="hint-text">
            {{
              peutRetournerCarte
                ? 'Cliquez (ou appuyez sur F) pour retourner la carte'
                : 'Écrivez et validez votre réponse ci-dessous pour débloquer la réponse'
            }}
          </span>
        </div>

        <!-- Verso -->
        <div class="flip-card-back">
          <span class="card-label">RÉPONSE</span>
          <p class="answer-text">{{ card.answer }}</p>
          <span class="hint-text">Cliquez pour revenir à la question</span>
        </div>
      </div>
    </div>

    <!-- Formulaire de devoir -->
    <div class="form-section" style="width: 100%; margin-top: 1.2rem;">
      <form @submit.prevent="validerDevoir">
        <div class="form-group" style="margin-bottom: 0.6rem;">
          <label>Votre réponse au devoir</label>
          <input
            v-model="reponseDevoir"
            type="text"
            placeholder="Saisissez votre réponse puis cliquez sur Valider..."
            required
          />
        </div>

        <div class="form-actions" style="margin-top: 0.5rem;">
          <button type="submit" class="btn-primary">Valider</button>

          <button
            type="button"
            class="btn-secondary"
            :disabled="!devoirValide"
            :style="{ opacity: devoirValide ? 1 : 0.45, cursor: devoirValide ? 'pointer' : 'not-allowed' }"
            @click="basculerCarte"
          >
            {{ isFlipped ? 'Voir la question' : 'Voir la réponse' }}
          </button>

          <button
            v-if="card.acquise"
            type="button"
            class="btn-danger"
            style="border: none; border-radius: 8px; padding: 0.65rem 1rem; font-weight: bold; cursor: pointer;"
            @click="emit('reinitialiser', card.id); devoirValide = false; isFlipped = false; resultatDevoir = null; reponseDevoir = ''"
          >
            Refaire le devoir
          </button>
        </div>
      </form>

      <p
        v-if="resultatDevoir"
        :class="resultatDevoir.ok ? 'feedback-ok' : 'feedback-ko'"
      >
        {{ resultatDevoir.message }}
      </p>

      <p style="margin: 0.7rem 0 0; font-size: 0.9rem;">
        Statut de la carte :
        <strong :style="{ color: card.acquise ? '#16a34a' : '#f59e0b' }">
          {{ card.acquise ? '✓ Acquise' : 'Non acquise' }}
        </strong>
      </p>
    </div>
  </div>
</template>