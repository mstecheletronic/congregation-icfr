<script setup lang="ts">
definePageMeta({
  layout: 'admin',
  middleware: ['auth'],
})

useSeoMeta({
  title: 'Estúdio ICFR — Transmissão ao Vivo',
})

// ==========================================
// CONFIGURAÇÃO AGORA.IO (Use um App ID em "Testing mode: APP ID only" para salas dinâmicas)
// ==========================================
const AGORA_APP_ID = 'f2e2d3710a954cac835aadd35b969bac'

interface AgoraTrack {
  play: (el?: HTMLElement | string) => void
  stop: () => void
  close: () => void
  setEnabled: (enabled: boolean) => Promise<void>
  setDevice?: (deviceId: string) => Promise<void>
}

interface AgoraClient {
  setClientRole: (role: 'host' | 'audience') => Promise<void>
  join: (appId: string, channel: string, token: string | null, uid: number | null) => Promise<number>
  publish: (tracks: AgoraTrack[]) => Promise<void>
  leave: () => Promise<void>
}

interface AgoraSDK {
  createClient: (config: { mode: string; codec: string }) => AgoraClient
  createMicrophoneAndCameraTracks: (
    audioConfig?: Record<string, unknown>,
    videoConfig?: Record<string, unknown>
  ) => Promise<[AgoraTrack, AgoraTrack]>
}

const route = useRoute()
const store = usePublicLiveStreamStore()
const { setHeader } = usePageHeader()

const videoContainer = ref<HTMLElement | null>(null)
const isStreaming = ref(false)
const cameraEnabled = ref(true)
const microphoneEnabled = ref(true)
const cameraTraseira = ref(true)

const mediaError = ref('')
const activating = ref(false)

let agoraClient: AgoraClient | null = null
let audioTrack: AgoraTrack | null = null
let videoTrack: AgoraTrack | null = null

const streamId = computed(() => String(route.params.id))

const live = computed(() => {
  if (store.currentStream?.id === streamId.value) {
    return store.currentStream
  }
  return null
})

const channelName = computed(() => live.value?.roomName || 'icfr-ao-vivo')

function carregarSdkAgora(): Promise<AgoraSDK> {
  return new Promise((resolve, reject) => {
    const win = window as unknown as { AgoraRTC?: AgoraSDK }
    if (win.AgoraRTC) {
      return resolve(win.AgoraRTC)
    }
    const script = document.createElement('script')
    script.src = 'https://' + 'download.agora.io' + '/sdk/release/AgoraRTC_N-4.22.0.js'
    script.onload = () => {
      if (win.AgoraRTC) resolve(win.AgoraRTC)
      else reject(new Error('SDK da Agora não inicializado.'))
    }
    script.onerror = () => reject(new Error('Falha ao carregar o servidor de vídeo.'))
    document.head.appendChild(script)
  })
}

onMounted(async () => {
  setHeader('Estúdio ICFR', 'Transmita o culto ao vivo diretamente para os membros')
  await store.load(true)
})

async function enableCamera() {
  mediaError.value = ''
  activating.value = true

  try {
    const AgoraRTC = await carregarSdkAgora()
    agoraClient = AgoraRTC.createClient({ mode: 'live', codec: 'vp8' })
    await agoraClient.setClientRole('host')

    // Conecta na sala da transmissão (sem token se o projeto estiver em Testing Mode)
    await agoraClient.join(AGORA_APP_ID, channelName.value, null, null)

    const tracks = await AgoraRTC.createMicrophoneAndCameraTracks(
      {},
      { facingMode: cameraTraseira.value ? 'environment' : 'user' }
    )
    audioTrack = tracks[0]
    videoTrack = tracks[1]

    isStreaming.value = true
    cameraEnabled.value = true
    microphoneEnabled.value = true

    await nextTick()
    if (videoContainer.value) {
      videoTrack.play(videoContainer.value)
    }

    await agoraClient.publish([audioTrack, videoTrack])
  } catch (error: unknown) {
    console.error(error)
    const msg = error instanceof Error ? error.message : String(error)
    mediaError.value =
      'Não foi possível iniciar a transmissão: ' +
      msg +
      '. Verifique as permissões de câmera/microfone e se o App ID está em Testing Mode.'
  } finally {
    activating.value = false
  }
}

async function toggleCamera() {
  if (!videoTrack) return
  const nextState = !cameraEnabled.value
  await videoTrack.setEnabled(nextState)
  cameraEnabled.value = nextState
}

async function toggleMicrophone() {
  if (!audioTrack) return
  const nextState = !microphoneEnabled.value
  await audioTrack.setEnabled(nextState)
  microphoneEnabled.value = nextState
}

async function switchCamera() {
  if (!videoTrack || !videoTrack.setDevice) return
  try {
    cameraTraseira.value = !cameraTraseira.value
    await videoTrack.setDevice(cameraTraseira.value ? 'environment' : 'user')
  } catch {
    mediaError.value = 'Não foi possível alternar a câmera neste dispositivo.'
  }
}

async function stopMedia() {
  if (audioTrack) {
    audioTrack.stop()
    audioTrack.close()
    audioTrack = null
  }
  if (videoTrack) {
    videoTrack.stop()
    videoTrack.close()
    videoTrack = null
  }
  if (agoraClient) {
    await agoraClient.leave()
    agoraClient = null
  }
  isStreaming.value = false
}

onBeforeUnmount(() => {
  stopMedia()
})
</script>
<template>
  <div class="flex flex-col gap-6">
    <Card v-if="store.loading">
      <LoadingState title="Abrindo Estúdio ICFR..." />
    </Card>

    <Card v-else-if="!live">
      <EmptyState
        icon="mdi:video-off-outline"
        title="Transmissão não encontrada"
        description="Esta transmissão não está mais ativa."
      />
    </Card>

    <template v-else>
      <!-- Informações -->
      <Card>
        <div class="flex flex-col gap-4 lg:flex-row lg:items-center lg:justify-between">
          <div>
            <div
              class="mb-2 inline-flex items-center gap-2 rounded-full bg-red-50 px-3 py-1 text-xs font-bold text-red-600"
            >
              <span class="h-2 w-2 animate-pulse rounded-full bg-red-500"></span>
              {{ isStreaming ? 'NO AR — TRANSMITINDO PARA OS MEMBROS' : 'ESTÚDIO PRONTO' }}
            </div>

            <h1 class="text-xl font-bold text-gray-900">
              {{ live.title }}
            </h1>

            <p class="mt-1 text-sm text-gray-500">
              {{ live.preacher }} · {{ live.congregation }}
            </p>

            <p class="mt-2 text-xs text-gray-400">Sala conectada: {{ channelName }}</p>
          </div>

          <NuxtLink
            to="/admin/live-streams"
            class="text-sm font-medium text-blue-600 hover:underline"
          >
            ← Voltar às transmissões
          </NuxtLink>
        </div>
      </Card>

      <!-- Estúdio -->
      <div class="grid gap-6 xl:grid-cols-[1fr_340px]">
        <Card>
          <div class="relative aspect-video overflow-hidden rounded-2xl bg-[#07111f]">
            <div ref="videoContainer" class="h-full w-full"></div>

            <div
              v-if="!isStreaming"
              class="absolute inset-0 flex flex-col items-center justify-center p-8 text-center"
            >
              <div class="mb-5 flex h-20 w-20 items-center justify-center rounded-full bg-white/10">
                <Icon icon="mdi:video-outline" class="h-10 w-10 text-white" />
              </div>

              <h2 class="text-xl font-bold text-white">Iniciar Transmissão ao Vivo</h2>

              <p class="mt-2 max-w-md text-sm leading-relaxed text-white/60">
                Ao ativar a câmera e o microfone, os membros já poderão assistir ao culto em tempo
                real na página Cultos ao Vivo.
              </p>

              <button
                class="mt-6 inline-flex items-center gap-2 rounded-xl bg-red-600 px-5 py-3 text-sm font-semibold text-white transition hover:bg-red-700 disabled:opacity-60"
                :disabled="activating"
                @click="enableCamera"
              >
                <Icon
                  :icon="activating ? 'mdi:loading' : 'mdi:broadcast'"
                  :class="['h-5 w-5', activating && 'animate-spin']"
                />
                {{ activating ? 'Conectando ao servidor...' : 'Entrar Ao Vivo Agora' }}
              </button>
            </div>
          </div>

          <p v-if="mediaError" class="mt-3 rounded-lg bg-red-50 p-3 text-sm text-red-600">
            {{ mediaError }}
          </p>

          <!-- Controles -->
          <div v-if="isStreaming" class="mt-5 flex flex-wrap items-center justify-center gap-3">
            <button
              class="flex h-12 w-12 items-center justify-center rounded-full bg-gray-100 text-gray-700 transition hover:bg-gray-200"
              :title="microphoneEnabled ? 'Desligar microfone' : 'Ligar microfone'"
              @click="toggleMicrophone"
            >
              <Icon
                :icon="microphoneEnabled ? 'mdi:microphone' : 'mdi:microphone-off'"
                class="h-6 w-6"
              />
            </button>

            <button
              class="flex h-12 w-12 items-center justify-center rounded-full bg-gray-100 text-gray-700 transition hover:bg-gray-200"
              :title="cameraEnabled ? 'Desligar câmera' : 'Ligar câmera'"
              @click="toggleCamera"
            >
              <Icon :icon="cameraEnabled ? 'mdi:video' : 'mdi:video-off'" class="h-6 w-6" />
            </button>

            <button
              class="flex h-12 w-12 items-center justify-center rounded-full bg-gray-100 text-gray-700 transition hover:bg-gray-200"
              title="Virar câmera (frontal / traseira)"
              @click="switchCamera"
            >
              <Icon icon="mdi:camera-flip-outline" class="h-6 w-6" />
            </button>

            <button
              class="flex h-12 items-center gap-2 rounded-full bg-red-600 px-5 text-sm font-semibold text-white transition hover:bg-red-700"
              @click="stopMedia"
            >
              <Icon icon="mdi:phone-hangup" class="h-5 w-5" />
              Encerrar live
            </button>
          </div>
        </Card>

        <!-- Painel lateral -->
        <Card>
          <h2 class="font-semibold text-gray-900">Estado da transmissão</h2>

          <div class="mt-5 space-y-4">
            <div class="flex items-center justify-between rounded-xl bg-gray-50 p-3">
              <span class="text-sm text-gray-600"> Câmera </span>
              <span
                :class="cameraEnabled && isStreaming ? 'text-green-600' : 'text-gray-400'"
                class="text-xs font-semibold"
              >
                {{ cameraEnabled && isStreaming ? 'Ativa' : 'Desligada' }}
              </span>
            </div>

            <div class="flex items-center justify-between rounded-xl bg-gray-50 p-3">
              <span class="text-sm text-gray-600"> Microfone </span>
              <span
                :class="microphoneEnabled && isStreaming ? 'text-green-600' : 'text-gray-400'"
                class="text-xs font-semibold"
              >
                {{ microphoneEnabled && isStreaming ? 'Ativo' : 'Desligado' }}
              </span>
            </div>

            <div class="flex items-center justify-between rounded-xl bg-gray-50 p-3">
              <span class="text-sm text-gray-600"> Servidor Ao Vivo </span>
              <span
                :class="isStreaming ? 'text-green-600' : 'text-blue-600'"
                class="text-xs font-semibold"
              >
                {{ isStreaming ? 'Transmitindo (Agora)' : 'Pronto' }}
              </span>
            </div>
          </div>

          <div
            :class="[
              'mt-6 rounded-xl border p-4',
              isStreaming
                ? 'border-green-200 bg-green-50 text-green-800'
                : 'border-blue-200 bg-blue-50 text-blue-800',
            ]"
          >
            <div class="flex gap-3">
              <Icon
                :icon="isStreaming ? 'mdi:check-circle-outline' : 'mdi:broadcast'"
                class="mt-0.5 h-5 w-5 shrink-0"
              />
              <p class="text-xs leading-relaxed">
                {{
                  isStreaming
                    ? 'Transmissão ativa! Os membros já podem assistir em tempo real na aba Cultos ao Vivo.'
                    : 'Toque em "Entrar Ao Vivo Agora" para conectar esta sala ao servidor e iniciar a transmissão.'
                }}
              </p>
            </div>
          </div>
        </Card>
      </div>
    </template>
  </div>
</template>

