<script setup>
import { ref } from "vue"
import CameraHands from "./components/CameraHands.vue"
import PictogramView from "./components/PictogramView.vue"

const detected = ref("")
</script>

<template>
  <div>
    <h1>Sign2Pic</h1>

    <CameraHands @gesture="detected = $event" />

    <PictogramView :word="detected" />
  </div>
</template>