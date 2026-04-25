<template>
  <div class="pictogram-container">
    
    <div v-if="loading">
      <p>Cargando pictograma...</p>
    </div>

    <div v-else-if="word" class="content">
      <img v-if="imageUrl && !loading" :src="imageUrl" />
      <p class="label">{{ word }}</p>
    </div>

    <div v-else class="empty">
      <p>Haz un gesto 👋</p>
    </div>

  </div>
</template>

<script setup>
import { ref, watch } from "vue"

const props = defineProps({
  word: String
})

const imageUrl = ref("")
const loading = ref(false)

const ids = {
  hola: 6522,
  si: 5584,
  no: 5526
}

const getPictogram = (id) =>
  `https://static.arasaac.org/pictograms/${id}/${id}_300.png`

watch(() => props.word, async (word) => {
  imageUrl.value = ""

  if (!word) return

  const id = ids[word]
  if (!id) return

  loading.value = true

  try {
    const url = await getPictogram(id)
    imageUrl.value = url
  } catch (e) {
    console.error("Error ARASAAC:", e)
  } finally {
    loading.value = false
  }
})
</script>

<style>
.pictogram-container {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 20px;
}

.content {
  text-align: center;
}

img {
  width: 180px;
  height: 180px;
  object-fit: contain;
}

.label {
  font-size: 24px;
  margin-top: 10px;
}

.empty {
  font-size: 18px;
  color: gray;
}
</style>