<template>
  <div class="camera-container">
    <video ref="video" class="video" autoplay playsinline></video>
    <canvas ref="canvas" class="canvas"></canvas>
  </div>
</template>

<script setup>
import { onMounted, ref } from "vue"

const video = ref(null)
const canvas = ref(null)

const emit = defineEmits(["gesture"])

onMounted(() => {
  const hands = new window.Hands({
    locateFile: (file) =>
      `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
  })

  let lastGesture = ""
  let stableCount = 0

  hands.setOptions({
    maxNumHands: 1,
    modelComplexity: 1,
    minDetectionConfidence: 0.7,
    minTrackingConfidence: 0.7
  })

  hands.onResults((results) => {
    const ctx = canvas.value.getContext("2d")

    const drawConnectors = window.drawConnectors
    const drawLandmarks = window.drawLandmarks

    canvas.value.width = video.value.videoWidth
    canvas.value.height = video.value.videoHeight

    ctx.clearRect(0, 0, canvas.value.width, canvas.value.height)
    ctx.drawImage(results.image, 0, 0)

    if (!results.multiHandLandmarks || results.multiHandLandmarks.length === 0) return

    const landmarks = results.multiHandLandmarks[0]

    if (!landmarks || landmarks.length < 21) return

    // 🎯 ZONA MUERTA
    if (
      Math.abs(landmarks[8].y - landmarks[6].y) < 0.02 &&
      Math.abs(landmarks[12].y - landmarks[10].y) < 0.02
    ) {
      return
    }

    for (const handLandmarks of results.multiHandLandmarks) {
      drawConnectors(ctx, handLandmarks, window.HAND_CONNECTIONS)
      drawLandmarks(ctx, handLandmarks)
    }

    const fingers = {
      thumb: Math.abs(landmarks[4].x - landmarks[0].x) > 0.1,
      index: landmarks[8].y < landmarks[6].y,
      middle: landmarks[12].y < landmarks[10].y,
      ring: landmarks[16].y < landmarks[14].y,
      pinky: landmarks[20].y < landmarks[18].y,
    }

    let gesture = ""

    if (fingers.thumb && !fingers.index && !fingers.middle && !fingers.ring && !fingers.pinky) {
      gesture = "si"
    }

    if (!fingers.thumb && !fingers.index && !fingers.middle && !fingers.ring && !fingers.pinky) {
      gesture = "no"
    }

    if (fingers.thumb && fingers.index && fingers.middle && fingers.ring && fingers.pinky) {
      gesture = "hola"
    }

    // 🔁 estabilidad
    if (gesture === lastGesture) {
      stableCount++
    } else {
      stableCount = 0
      lastGesture = gesture
    }

    if (stableCount < 5) return

    if (gesture) {
      console.log("Gesto estable:", gesture)
      emit("gesture", gesture)
    }
  })

  const camera = new window.Camera(video.value, {
    onFrame: async () => {
      await hands.send({ image: video.value })
    },
    width: 640,
    height: 480
  })

  camera.start()
})
</script>

<style>
.camera-container {
  position: relative;
  width: 640px;
}

.video {
  display: none;
}

.canvas {
  width: 100%;
  border-radius: 12px;
}
</style>