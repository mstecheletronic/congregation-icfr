<script setup lang="ts">
import type { RecordedStream } from '~/types/public'

definePageMeta({
  layout: 'default',
})

// ==========================================
// CONFIGURAÇÃO DA TRANSMISSÃO AO VIVO (AGORA)
// ==========================================
const AGORA_APP_ID = 'f2e2d3710a954cac835aadd35b969bac'
const AGORA_CHANNEL = 'icfr-ao-vivo'
const AGORA_TOKEN =
  '007eJxTYJjc/HFLvaBrWc0RpgLLqTe+LrvIeOXcTcMy1uXz7D7WeasqMKQZpRqlGJsbGiRampokJyZbGJsmJqakGJsmWZpZJiUmG67SyG4IZGQQ3Z3AzMTACIYgPg9DZnJakW5ivm5ZZlk+AwMTXIaFwdDAwBAA1IgkYw=='
const AGORA_UID = 1001

const liveStatus = ref<'idle' | 'transmissor' | 'espectador'>('idle')
const videoContainer = ref<HTMLElement | null>(null)
const senhaTransmissao = ref('')
const mostrarSenha = ref(false)
const carregandoLive = ref(false)
const cameraTraseira = ref(true)

let agoraClient: any = null
let localTracks: any[] = []

function carregarSdkAgora(): Promise<any> {
  return new Promise((resolve, reject) => {
    if ((window as any).AgoraRTC) {
      return resolve((window as any).AgoraRTC)
    }
    const script = document.createElement('script')
    script.src = 'https://' + 'download.agora.io' + '/sdk/release/AgoraRTC_N-4.22.0.js'
    script.onload = () => resolve((window as any).AgoraRTC)
    script.onerror = () => reject(new Error('Falha ao carregar o motor de vídeo.'))
    document.head.appendChild(script)
  })
}

async function iniciarTransmissao() {
  if (senhaTransmissao.value !== 'ICFR2026') {
    alert('Senha incorreta! Apenas a equipe autorizada pode iniciar a transmissão.')
    return
  }

  try {
    carregandoLive.value = true
    const AgoraRTC = await carregarSdkAgora()
    agoraClient = AgoraRTC.createClient({ mode: 'live', codec: 'vp8' })
    await agoraClient.setClientRole('host')

    await agoraClient.join(AGORA_APP_ID, AGORA_CHANNEL, AGORA_TOKEN, AGORA_UID)

    const [audioTrack, videoTrack] = await AgoraRTC.createMicrophoneAndCameraTracks(
      {},
      { facingMode: cameraTraseira.value ? 'environment' : 'user' }
    )

    localTracks = [audioTrack, videoTrack]
    liveStatus.value = 'transmissor'
    mostrarSenha.value = false

    await nextTick()
    if (videoContainer.value) {
      videoTrack.play(videoContainer.value)
    }

    await agoraClient.publish([audioTrack, videoTrack])
  } catch (err: any) {
    alert('Erro ao iniciar câmera: ' + (err.message || err))
  } finally {
    carregandoLive.value = false
  }
}

async function alternarCamera() {
  if (liveStatus.value !== 'transmissor' || !localTracks[1]) return
  try {
    cameraTraseira.value = !cameraTraseira.value
    await localTracks[1].setDevice(cameraTraseira.value ? 'environment' : 'user')
  } catch {
    alert('Não foi possível trocar a câmera neste navegador.')
  }
}

async function assistirAoVivo() {
  try {
    carregandoLive.value = true
    const AgoraRTC = await carregarSdkAgora()
    agoraClient = AgoraRTC.createClient({ mode: 'live', codec: 'vp8' })
    await agoraClient.setClientRole('audience')

    agoraClient.on('user-published', async (user: any, mediaType: string) => {
      await agoraClient.subscribe(user, mediaType)
      if (mediaType === 'video') {
        await nextTick()
        if (videoContainer.value) {
          user.videoTrack.play(videoContainer.value)
        }
      }
      if (mediaType === 'audio') {
        user.audioTrack.play()
      }
    })

    agoraClient.on('user-unpublished', () => {
      alert('A transmissão ao vivo foi encerrada.')
      encerrarOuSair()
    })

    await agoraClient.join(AGORA_APP_ID, AGORA_CHANNEL, AGORA_TOKEN, null)
    liveStatus.value = 'espectador'
  } catch (err: any) {
    alert('Nenhuma transmissão ativa ou erro de conexão: ' + (err.message || err))
  } finally {
    carregandoLive.value = false
  }
}

async function encerrarOuSair() {
  localTracks.forEach((track) => {
    track.stop()
    track.close()
  })
  localTracks = []
  if (agoraClient) {
    await agoraClient.leave()
    agoraClient = null
  }
  liveStatus.value = 'idle'
}

onUnmounted(() => {
  encerrarOuSair()
})

// ==========================================
// CÓDIGO ORIGINAL DO SITE (FILTROS E GRAVAÇÕES)
// ==========================================
const store = usePublicLiveStreamStore()
const { isLive, filteredRecorded, activeTab, setTab } = useLiveStreams()

const searchQuery = ref('')
const activityFilter = ref('All Church Activities')

const activityOptions = [
  'All Church Activities',
  'Sunday Worship',
  'Bible Class',
  'Sunday School',
  'Evangelism',
]

const activityLabels: Record<string, string> = {
  'All Church Activities': 'Todas as Atividades',
  'Sunday Worship': 'Culto de Celebração',
  'Bible Class': 'Culto de Ensino',
  'Sunday School': 'Escola Dominical',
  Evangelism: 'Evangelismo',
}

watch(searchQuery, (v) => {
  store.setSearch(v)
})

watch(activityFilter, (v) => {
  store.setFilter(v)
})

const playing = ref<RecordedStream | null>(null)

const playerOpen = computed({
  get: () => playing.value !== null,
  set: (open: boolean) => {
    if (!open) {
      playing.value = null
    }
  },
})

const {
  page: streamPage,
  total: streamTotal,
  totalPages: streamTotalPages,
  paginated: pagedStreams,
  rangeStart: streamFrom,
  rangeEnd: streamTo,
} = usePagination(filteredRecorded, 9)

function watchReplay(stream: RecordedStream) {
  playing.value = stream
}

const howToSteps = [
  {
    number: 1,
    title: 'Entre na sala ao vivo',
    description: 'Toque no botão "Assistir Culto Agora" no horário da celebração.',
  },
  {
    number: 2,
    title: 'Ative o som',
    description: 'Certifique-se de que o volume do seu telemóvel está ligado para ouvir o louvor e a Palavra.',
  },
  {
    number: 3,
    title: 'Participe connosco',
    description: 'Acompanhe a mensagem, louvor, oração e comunhão da ICFR Família Redimida.',
  },
]

useSeoMeta({
  title: 'Cultos ao Vivo — ICFR Família Redimida',
  description: 'Assista aos cultos ao vivo e às transmissões gravadas da ICFR Família Redimida.',
  ogTitle: 'Cultos ao Vivo — ICFR Família Redimida',
  ogDescription:
    'Acompanhe os cultos, ensinamentos e transmissões da ICFR Família Redimida — Resgatando vidas para Cristo.',
  ogImage: '/images/heroImg.png',
})
</script>
<template>
  <div class="bg-white pt-16">
    <!-- Banner -->
    <section
      class="relative min-h-[500px] overflow-hidden bg-cover bg-center py-24"
      style="background-image: url('/images/gallery/icfr-14.jpg')"
    >
      <div
        class="absolute inset-0 bg-gradient-to-r from-[#102A43]/95 via-[#1E3A5F]/82 to-[#102A43]/90"
      ></div>
      <div class="relative z-10 mx-auto max-w-4xl px-6 text-center text-white">
        <div
          class="mb-4 inline-flex items-center gap-2 rounded-full bg-[#EF4444]/20 px-4 py-1.5 border border-[#EF4444]/30"
        >
          <span class="relative flex h-2.5 w-2.5">
            <span
              class="absolute inline-flex h-full w-full rounded-full bg-[#EF4444] opacity-75 animate-ping"
            ></span>
            <span class="relative inline-flex h-2.5 w-2.5 rounded-full bg-[#EF4444]"></span>
          </span>

          <span class="text-xs font-bold text-[#EF4444] tracking-widest uppercase">
            Cultos ao Vivo
          </span>
        </div>

        <h1 class="font-serif text-5xl font-bold drop-shadow-lg md:text-6xl">Cultos ao Vivo</h1>

        <p class="mx-auto mt-5 max-w-2xl text-lg leading-relaxed text-white/90">
          Acompanhe os cultos da ICFR Família Redimida ao vivo ou assista às transmissões gravadas.
        </p>

        <!-- Horários -->
        <div class="mt-8 flex flex-col items-center justify-center gap-3 sm:flex-row">
          <div class="rounded-xl border border-white/20 bg-white/10 px-5 py-3 backdrop-blur">
            <p class="text-sm font-semibold">Culto de Ensino</p>
            <p class="text-xs text-white/70">Quinta-feira · 17:30 – 19:30</p>
          </div>

          <div class="rounded-xl border border-white/20 bg-white/10 px-5 py-3 backdrop-blur">
            <p class="text-sm font-semibold">Culto de Celebração</p>
            <p class="text-xs text-white/70">Domingo · 09:30 – 12:00</p>
          </div>
        </div>
      </div>
    </section>

    <div class="mx-auto max-w-7xl px-4 py-10 sm:px-6 lg:px-8">
      <!-- Pesquisa e filtro -->
      <div class="mb-8 flex flex-col gap-4 sm:flex-row sm:items-center">
        <div
          class="flex flex-1 items-center gap-3 rounded-xl border border-gray-200 bg-white px-4 py-3 shadow-sm"
        >
          <Icon icon="heroicons:magnifying-glass" class="h-5 w-5 shrink-0 text-gray-400" />

          <input
            v-model="searchQuery"
            type="text"
            placeholder="Pesquisar transmissões..."
            class="flex-1 bg-transparent text-sm text-gray-700 placeholder:text-gray-400 outline-none"
            aria-label="Pesquisar transmissões"
          />
        </div>

        <select
          v-model="activityFilter"
          class="rounded-xl border border-gray-200 bg-white px-4 py-3 text-sm text-gray-700 shadow-sm outline-none focus:border-[#2563EB] focus:ring-1 focus:ring-[#2563EB]"
          aria-label="Filtrar por atividade"
        >
          <option v-for="opt in activityOptions" :key="opt" :value="opt">
            {{ activityLabels[opt] ?? opt }}
          </option>
        </select>
      </div>

      <!-- Abas -->
      <div class="mb-8 flex gap-1 rounded-xl bg-gray-100 p-1 w-fit">
        <button
          :class="[
            'rounded-lg px-6 py-2.5 text-sm font-semibold transition-all',
            activeTab === 'live'
              ? 'bg-white text-[#1E3A5F] shadow-sm'
              : 'text-gray-500 hover:text-gray-700',
          ]"
          aria-label="Ao vivo agora"
          @click="setTab('live')"
        >
          <span class="flex items-center gap-2">
            <span v-if="isLive || liveStatus !== 'idle'" class="relative flex h-2 w-2">
              <span
                class="absolute inline-flex h-full w-full rounded-full bg-[#EF4444] opacity-75 animate-ping"
              ></span>
              <span class="relative inline-flex h-2 w-2 rounded-full bg-[#EF4444]"></span>
            </span>

            Ao Vivo
          </span>
        </button>

        <button
          :class="[
            'rounded-lg px-6 py-2.5 text-sm font-semibold transition-all',
            activeTab === 'recorded'
              ? 'bg-white text-[#1E3A5F] shadow-sm'
              : 'text-gray-500 hover:text-gray-700',
          ]"
          aria-label="Gravações"
          @click="setTab('recorded')"
        >
          Gravações
        </button>
      </div>

      <!-- Aba Ao Vivo -->
      <div v-if="activeTab === 'live'">
        <div class="rounded-2xl border border-gray-200 bg-gray-900 overflow-hidden shadow-lg">
          <!-- Tela de Vídeo -->
          <div
            ref="videoContainer"
            class="relative w-full aspect-video max-h-[540px] bg-[#0B192C] flex items-center justify-center text-white"
          >
            <div v-if="liveStatus === 'idle'" class="px-6 text-center">
              <div
                class="mx-auto mb-3 flex h-14 w-14 items-center justify-center rounded-full bg-white/10"
              >
                <Icon icon="heroicons:video-camera" class="h-7 w-7 text-white/80" />
              </div>
              <p class="text-base font-semibold text-white">Transmissão Direta ICFR</p>
              <p class="mt-1 text-xs text-gray-300">
                Toque em "Assistir Culto Agora" para entrar na sala ao vivo
              </p>
            </div>

            <!-- Selo AO VIVO -->
            <div
              v-if="liveStatus !== 'idle'"
              class="absolute top-4 left-4 z-10 inline-flex items-center gap-2 rounded-full bg-[#EF4444] px-3 py-1 text-xs font-bold text-white shadow"
            >
              <span class="h-2 w-2 rounded-full bg-white animate-pulse"></span>
              {{ liveStatus === 'transmissor' ? 'TRANSMITINDO' : 'AO VIVO' }}
            </div>
          </div>
                    <!-- Barra de Controles -->
          <div class="bg-white p-5 sm:p-6">
            <div v-if="liveStatus === 'idle'" class="flex flex-col gap-4">
              <div class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
                <div>
                  <h2 class="font-serif text-xl font-bold text-[#1E3A5F]">
                    Sala de Transmissão ao Vivo
                  </h2>
                  <p class="text-xs text-gray-500 mt-0.5">
                    Assista diretamente pelo navegador sem precisar instalar outros aplicativos
                  </p>
                </div>

                <div class="flex flex-wrap gap-2">
                  <button
                    :disabled="carregandoLive"
                    class="inline-flex items-center justify-center gap-2 rounded-xl bg-[#2563EB] px-5 py-3 text-sm font-semibold text-white hover:bg-blue-700 disabled:opacity-50 transition-colors"
                    @click="assistirAoVivo"
                  >
                    <Icon icon="heroicons:play" class="h-4 w-4" />
                    {{ carregandoLive ? 'Conectando...' : 'Assistir Culto Agora' }}
                  </button>

                  <button
                    v-if="!mostrarSenha"
                    class="inline-flex items-center justify-center gap-2 rounded-xl border border-gray-300 bg-gray-50 px-4 py-3 text-sm font-medium text-gray-700 hover:bg-gray-100 transition-colors"
                    @click="mostrarSenha = true"
                  >
                    <Icon icon="heroicons:video-camera" class="h-4 w-4" />
                    Transmitir (Mídia)
                  </button>
                </div>
              </div>

              <!-- Campo de senha -->
              <div
                v-if="mostrarSenha"
                class="flex flex-col gap-2 rounded-xl border border-gray-200 bg-gray-50 p-4 sm:flex-row sm:items-center"
              >
                <input
                  v-model="senhaTransmissao"
                  type="password"
                  placeholder="Digite a senha da mídia (ICFR2026)"
                  class="flex-1 rounded-lg border border-gray-300 bg-white px-3.5 py-2.5 text-sm text-gray-800 outline-none focus:border-[#2563EB]"
                />
                <div class="flex gap-2">
                  <button
                    :disabled="carregandoLive"
                    class="rounded-lg bg-[#EF4444] px-4 py-2.5 text-sm font-semibold text-white hover:bg-red-600 disabled:opacity-50"
                    @click="iniciarTransmissao"
                  >
                    {{ carregandoLive ? 'Abrindo câmera...' : 'Iniciar Câmera' }}
                  </button>
                  <button
                    class="rounded-lg border border-gray-300 bg-white px-3 py-2.5 text-sm text-gray-600 hover:bg-gray-100"
                    @click="mostrarSenha = false"
                  >
                    Cancelar
                  </button>
                </div>
              </div>
            </div>

            <!-- Controles durante a live -->
            <div
              v-else
              class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between"
            >
              <p class="text-sm font-medium text-gray-700">
                {{
                  liveStatus === 'transmissor'
                    ? 'Você está transmitindo ao vivo pela câmera deste dispositivo.'
                    : 'Você está assistindo à transmissão ao vivo da ICFR Família Redimida.'
                }}
              </p>

              <div class="flex flex-wrap gap-2">
                <button
                  v-if="liveStatus === 'transmissor'"
                  class="inline-flex items-center justify-center gap-2 rounded-xl border border-gray-300 bg-gray-100 px-4 py-2.5 text-sm font-semibold text-gray-700 hover:bg-gray-200 transition-colors"
                  @click="alternarCamera"
                >
                  <Icon icon="heroicons:arrow-path" class="h-4 w-4" />
                  Virar Câmera
                </button>

                <button
                  class="inline-flex items-center justify-center gap-2 rounded-xl bg-[#EF4444] px-5 py-2.5 text-sm font-semibold text-white hover:bg-red-600 transition-colors"
                  @click="encerrarOuSair"
                >
                  <Icon icon="heroicons:stop-circle" class="h-4 w-4" />
                  {{ liveStatus === 'transmissor' ? 'Encerrar Transmissão' : 'Sair da Live' }}
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Como assistir -->
        <div class="mt-12">
          <h2 class="font-serif text-2xl font-bold text-[#1E3A5F] mb-8 text-center">
            Como Participar de um Culto ao Vivo
          </h2>

          <HowToSteps :steps="howToSteps" />
        </div>
      </div>

      <!-- Gravações -->
      <div v-if="activeTab === 'recorded'" id="streams-grid">
        <div v-if="pagedStreams.length" class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <StreamCard
            v-for="stream in pagedStreams"
            :key="stream.id"
            :stream="stream"
            @watch="watchReplay"
          />
        </div>

        <Pagination
          v-if="pagedStreams.length"
          v-model:page="streamPage"
          :total-pages="streamTotalPages"
          :total="streamTotal"
          :range-start="streamFrom"
          :range-end="streamTo"
          label="transmissões"
        />

        <EmptyState
          v-else-if="store.recordedStreams.length"
          icon="heroicons:video-camera-slash"
          title="Nenhuma transmissão encontrada"
          description="Tente pesquisar outro termo ou alterar o filtro."
        />

        <EmptyState
          v-else
          icon="heroicons:video-camera-slash"
          title="Ainda não existem transmissões gravadas"
          description="Os cultos gravados aparecerão aqui depois de serem publicados."
        />
      </div>
    </div>

    <!-- Player das Gravações -->
    <Modal v-model="playerOpen" :title="playing?.title" size="xl">
      <VideoPlayer
        v-if="playing?.videoSrc"
        :src="playing.videoSrc"
        :thumbnail="playing.thumbnailSrc"
        :title="playing.title"
      />

      <p class="mt-3 text-xs text-gray-500">
        {{ activityLabels[playing?.serviceType ?? ''] ?? playing?.serviceType }}
        ·
        {{ playing?.preacher }}
        ·
        {{ playing?.duration }}
      </p>
    </Modal>
  </div>
</template>

