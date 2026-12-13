<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import './style.css'
import AppHeader from './components/AppHeader.vue'
import RevisionManager from './components/RevisionManager.vue'
import FlashCard from './components/FlashCard.vue'
import AppFooter from './components/AppFooter.vue'

const KEY_CHAPITRES = 'flashvue_chapitres_v4'
const KEY_CARDS = 'flashvue_cards_v4'

// 'revisions' | 'flashcards' | 'favoris'
const vueActive = ref('revisions')
const chapitres = ref([])
const cards = ref([])

const chapitreFiltreId = ref('tous')
const indexCarteCourante = ref(0)
const afficherFormCarte = ref(false)

const nouvelleQuestion = ref('')
const nouvelleReponse = ref('')
const chapitreCibleId = ref('')

onMounted(() => {
  try {
    const savedChap = localStorage.getItem(KEY_CHAPITRES)
    const savedCards = localStorage.getItem(KEY_CARDS)
    if (savedChap) chapitres.value = JSON.parse(savedChap)
    if (savedCards) cards.value = JSON.parse(savedCards)
  } catch (err) {
    console.error('Erreur lecture localStorage:', err)
  }

  if (chapitres.value.length > 0) {
    chapitreCibleId.value = chapitres.value[0].id
  }
})

watch(chapitres, (val) => {
  localStorage.setItem(KEY_CHAPITRES, JSON.stringify(val))
}, { deep: true })

watch(cards, (val) => {
  localStorage.setItem(KEY_CARDS, JSON.stringify(val))
}, { deep: true })

watch(chapitreFiltreId, () => {
  indexCarteCourante.value = 0
})

function ajouterChapitre({ matiere, chapitre }) {
  const nouveau = {
    id: Date.now(),
    matiere,
    chapitre
  }
  chapitres.value.push(nouveau)
  if (!chapitreCibleId.value) {
    chapitreCibleId.value = nouveau.id
  }
}

function supprimerChapitre(id) {
  chapitres.value = chapitres.value.filter(c => c.id !== id)
  cards.value = cards.value.filter(card => card.chapitreId !== id)
  if (chapitreFiltreId.value === id) chapitreFiltreId.value = 'tous'
  if (chapitreCibleId.value === id) chapitreCibleId.value = chapitres.value[0]?.id || ''
  indexCarteCourante.value = 0
}

function ouvrirFormCarte(idChapitre = null) {
  if (chapitres.value.length === 0) {
    vueActive.value = 'revisions'
    return
  }
  chapitreCibleId.value = idChapitre || chapitreCibleId.value || chapitres.value[0].id
  nouvelleQuestion.value = ''
  nouvelleReponse.value = ''
  afficherFormCarte.value = true
}

function enregistrerCarte() {
  const q = nouvelleQuestion.value.trim()
  const r = nouvelleReponse.value.trim()
  const cId = Number(chapitreCibleId.value)
  if (!q || !r || !cId) return

  cards.value.push({
    id: Date.now(),
    chapitreId: cId,
    question: q,
    answer: r,
    acquise: false,
    isFavorite: false
  })

  nouvelleQuestion.value = ''
  nouvelleReponse.value = ''
  afficherFormCarte.value = false
  chapitreFiltreId.value = cId
  vueActive.value = 'flashcards'
  indexCarteCourante.value = Math.max(0, cartesSelectionnees.value.length - 1)
}

function marquerAcquise(cardId, etat = true) {
  const card = cards.value.find(c => c.id === cardId)
  if (card) card.acquise = etat
}

function toggleFavori(cardId) {
  const card = cards.value.find(c => c.id === cardId)
  if (card) card.isFavorite = !card.isFavorite
}

function supprimerCarte(cardId) {
  cards.value = cards.value.filter(c => c.id !== cardId)
  if (indexCarteCourante.value >= cartesSelectionnees.value.length) {
    indexCarteCourante.value = Math.max(0, cartesSelectionnees.value.length - 1)
  }
}

function ouvrirChapitreDansFlashcards(chapitreId) {
  chapitreFiltreId.value = chapitreId
  indexCarteCourante.value = 0
  vueActive.value = 'flashcards'
}

function estChapitreTermine(chapitreId) {
  const cartesChap = cards.value.filter(c => c.chapitreId === chapitreId)
  return cartesChap.length > 0 && cartesChap.every(c => c.acquise)
}

const cartesSelectionnees = computed(() => {
  let liste = cards.value
  if (vueActive.value === 'favoris') {
    liste = liste.filter(c => c.isFavorite)
  }
  if (chapitreFiltreId.value !== 'tous') {
    liste = liste.filter(c => c.chapitreId === Number(chapitreFiltreId.value))
  }
  return liste
})

const carteCourante = computed(() => {
  return cartesSelectionnees.value[indexCarteCourante.value] || null
})

const totalAcquises = computed(() => cards.value.filter(c => c.acquise).length)
const totalFavoris = computed(() => cards.value.filter(c => c.isFavorite).length)
</script>

<template>
  <div>
    <AppHeader
      :vue-active="vueActive"
      :total-favoris="totalFavoris"
      :peut-ajouter-carte="chapitres.length > 0"
      @changer-vue="vueActive = $event"
      @ouvrir-ajout="ouvrirFormCarte()"
    />

    <main class="main-content container">
      <nav class="paliers-nav">
        <span class="nav-label">Navigation :</span>
        <button
          type="button"
          class="btn-palier-tab"
          :class="{ active: vueActive === 'revisions' }"
          @click="vueActive = 'revisions'"
        >
          Matières &amp; Chapitres
        </button>
        <button
          type="button"
          class="btn-palier-tab"
          :class="{ active: vueActive === 'flashcards' }"
          @click="vueActive = 'flashcards'"
        >
          Flashcards ({{ totalAcquises }}/{{ cards.length }})
        </button>
        <button
          type="button"
          class="btn-palier-tab"
          :class="{ active: vueActive === 'favoris' }"
          @click="vueActive = 'favoris'"
        >
          ★ Favoris ({{ totalFavoris }})
        </button>
      </nav>

      <section v-if="afficherFormCarte" class="form-section">
        <h2>Nouvelle Flashcard</h2>
        <form @submit.prevent="enregistrerCarte">
          <div class="form-group">
            <label>Matière &amp; Chapitre</label>
            <select v-model="chapitreCibleId" required>
              <option v-for="chap in chapitres" :key="chap.id" :value="chap.id">
                {{ chap.matiere }} — {{ chap.chapitre }}
              </option>
            </select>
          </div>

          <div class="form-group">
            <label>Question</label>
            <textarea
              v-model="nouvelleQuestion"
              rows="2"
              placeholder="Saisissez votre question..."
              required
            ></textarea>
          </div>

          <div class="form-group">
            <label>Réponse attendue</label>
            <textarea
              v-model="nouvelleReponse"
              rows="3"
              placeholder="Saisissez la réponse..."
              required
            ></textarea>
          </div>

          <div class="form-actions">
            <button type="submit" class="btn-primary">Enregistrer</button>
            <button type="button" class="btn-secondary" @click="afficherFormCarte = false">
              Annuler
            </button>
          </div>
        </form>
      </section>

      <RevisionManager
        v-if="vueActive === 'revisions'"
        :chapitres="chapitres"
        :cards="cards"
        @ajouter-chapitre="ajouterChapitre"
        @supprimer-chapitre="supprimerChapitre"
        @ouvrir-chapitre="ouvrirChapitreDansFlashcards"
        @ajouter-carte="ouvrirFormCarte"
      />

      <section v-else>
        <div class="palier-header">
          <div class="form-group" style="margin: 0; min-width: 220px;">
            <select v-model="chapitreFiltreId">
              <option value="tous">Tous les chapitres</option>
              <option v-for="chap in chapitres" :key="chap.id" :value="chap.id">
                {{ chap.matiere }} — {{ chap.chapitre }}
                {{ estChapitreTermine(chap.id) ? '✓ Terminé' : '' }}
              </option>
            </select>
          </div>

          <span
            class="badge-palier"
            :class="cartesSelectionnees.length > 0 ? 'quota-ok' : 'quota-warning'"
          >
            {{ cartesSelectionnees.length }} carte(s)
          </span>
        </div>

        <div v-if="cartesSelectionnees.length > 0" class="stepper-wrapper">
          <div
            v-for="(c, idx) in cartesSelectionnees"
            :key="c.id"
            class="step-item"
          >
            <button
              type="button"
              class="step-circle"
              :class="{
                active: idx === indexCarteCourante,
                completed: c.acquise
              }"
              @click="indexCarteCourante = idx"
            >
              {{ idx + 1 }}
            </button>
            <div
              v-if="idx < cartesSelectionnees.length - 1"
              class="step-line"
              :class="{ completed: c.acquise }"
            ></div>
          </div>
        </div>

        <FlashCard
          v-if="carteCourante"
          :card="carteCourante"
          :chapitre="chapitres.find(c => c.id === carteCourante.chapitreId)"
          @valider-acquise="marquerAcquise($event, true)"
          @reinitialiser="marquerAcquise($event, false)"
          @toggle-favori="toggleFavori"
          @supprimer="supprimerCarte"
        />

        <div v-else class="empty-state">
          <p v-if="chapitres.length === 0">
            Ajoutez d'abord une matière et un chapitre dans <strong>Matières &amp; Chapitres</strong>.
          </p>
          <p v-else>
            Aucune flashcard dans cette sélection pour le moment.
          </p>
          <button
            v-if="chapitres.length > 0"
            type="button"
            class="btn-primary"
            @click="ouvrirFormCarte(chapitreFiltreId !== 'tous' ? chapitreFiltreId : null)"
          >
            + Créer une flashcard
          </button>
        </div>
      </section>
    </main>

    <AppFooter />
  </div>
</template>