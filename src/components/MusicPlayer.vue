<template>
  <!-- 音频播放器面板 -->
  <div
    class="relative flex flex-col gap-3 rounded-xl border border-slate-200/60 bg-linear-to-b from-slate-50 to-slate-100/50 p-3.5"
  >
    <!-- 音频合成 Loading 遮罩层 -->
    <div
      v-if="isAudioLoading"
      class="absolute inset-0 z-20 flex items-center justify-center bg-white/80 backdrop-blur-xs transition-opacity"
    >
      <div class="flex items-center gap-2 rounded-lg border border-slate-100 bg-white px-3 py-1.5">
        <svg class="h-4 w-4 animate-spin text-indigo-600" fill="none" viewBox="0 0 24 24">
          <circle
            class="opacity-25"
            cx="12"
            cy="12"
            r="10"
            stroke="currentColor"
            stroke-width="4"
          ></circle>
          <path
            class="opacity-75"
            fill="currentColor"
            d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"
          ></path>
        </svg>
        <span class="text-xs font-semibold text-slate-700">正在处理音轨音频...</span>
      </div>
    </div>

    <div class="flex flex-row-reverse items-center gap-3">
      <button
        type="button"
        :disabled="!isLoaded || isAudioLoading"
        class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-slate-900 text-white transition-all hover:bg-slate-800 active:scale-95 disabled:cursor-not-allowed disabled:opacity-40"
        @click="togglePlay"
      >
        <svg v-if="currentSongInfo.isPlaying" class="h-4 w-4 fill-current" viewBox="0 0 24 24">
          <rect x="6" y="4" width="4" height="16" rx="1" />
          <rect x="14" y="4" width="4" height="16" rx="1" />
        </svg>

        <svg v-else class="h-4 w-4 fill-current" viewBox="0 0 24 24">
          <path d="M8 5v14l11-7z" />
        </svg>
      </button>

      <div class="shrink-0 font-mono text-xs text-slate-500">
        <input
          v-if="isEditingTime"
          v-model="inputTimeString"
          type="text"
          v-focus
          class="w-22 rounded border border-slate-300 bg-white px-1 py-0.5 font-mono text-xs font-bold text-slate-800 shadow-xs focus:border-slate-500 focus:outline-hidden"
          placeholder="00:00.000"
          @keydown.enter="submitTimeChange"
          @keydown.esc="cancelTimeEdit"
          @blur="submitTimeChange"
        />

        <span
          v-else
          class="cursor-pointer font-bold text-slate-700 select-none hover:text-slate-900 hover:underline"
          title="双击指定跳转进度"
          @dblclick="handleDoubleClickTime"
        >
          {{ formattedCurrentTime }}
        </span>

        <span class="mx-0.5 text-slate-300">/</span>

        <span>{{ formattedDuration }}</span>
      </div>

      <!-- 1. 触屏设备：隐藏播放进度条 -->
      <div v-if="!isTouchDevice" class="progress-slider-container min-w-16 flex-1">
        <el-slider
          v-model="currentSongInfo.currentTime"
          :max="currentSongInfo.duration"
          :step="0.001"
          :format-tooltip="formatTime"
          :show-tooltip="false"
          :disabled="!isLoaded || isAudioLoading"
          size="small"
          @input="handleSliderInput"
          @change="(val) => handleSeek(val as number)"
        />
      </div>

      <div class="flex items-center">
        <!-- 音轨管理弹出按钮 -->
        <TrackManagerPopover
          v-model:main-volume="mainVolume"
          v-model:backing-volumes="backingVolumes"
          class="ml-auto shrink-0"
        />

        <!-- 1. 触屏设备：隐藏音量控制器 -->
        <div v-if="!isTouchDevice" class="group/volume relative ml-auto flex shrink-0 items-center">
          <button
            type="button"
            class="flex h-8 w-8 items-center justify-center rounded-lg text-slate-500 transition-colors hover:bg-slate-200/60 hover:text-slate-800"
            @click="toggleMute"
          >
            <svg
              v-if="globalConfigStore.musicVolume === 0"
              class="h-4.5 w-4.5"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"
              />
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2"
              />
            </svg>

            <svg
              v-else
              class="h-4.5 w-4.5"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                d="M15.536 8.464a5 5 0 010 7.072M17.95 6.05a8 8 0 010 11.314M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"
              />
            </svg>
          </button>

          <div
            class="invisible absolute bottom-full left-1/2 -translate-x-1/2 pb-2 opacity-0 transition-all duration-200 group-hover/volume:visible group-hover/volume:opacity-100"
          >
            <div
              class="volume-slider flex flex-col items-center rounded-xl border border-slate-200 bg-white/95 px-3 py-2.5 shadow-lg backdrop-blur-xs"
            >
              <span class="mb-1.5 font-mono text-[10px] font-semibold text-slate-500">
                {{ Math.round(globalConfigStore.musicVolume * 100) }}%
              </span>
              <el-slider
                v-model="globalConfigStore.musicVolume"
                vertical
                height="80px"
                :min="0"
                :max="1"
                :step="0.01"
                :show-tooltip="false"
                size="small"
              />
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 速率与节拍控制区域 -->
    <div class="flex flex-col gap-2 border-t border-slate-200/50 pt-2">
      <!-- 1. Tempo: 重采样变速（音高随速率变化） -->
      <div class="flex items-center justify-between">
        <span class="text-xs font-medium text-slate-500">节拍 (Tempo)</span>
        <div class="flex items-center gap-1.5">
          <el-input-number
            v-model="playbackRateSafe"
            class="w-24!"
            :min="0.1"
            :max="2.0"
            :step="0.1"
            :precision="1"
            :value-on-clear="1.0"
            size="small"
          />
        </div>
      </div>

      <!-- 2. Rate: 与 Tempo 相乘，同样为重采样变速 -->
      <div class="flex items-center justify-between">
        <span class="text-xs font-medium text-slate-500">速率 (Rate)</span>
        <div class="flex items-center gap-1.5">
          <el-input-number
            v-model="pitchRateSafe"
            class="w-24!"
            :min="0.1"
            :max="2.0"
            :step="0.1"
            :precision="1"
            :value-on-clear="1.0"
            size="small"
          />
        </div>
      </div>

      <!-- 3. 快捷跳转: Frame / Coord -->
      <div class="flex items-center justify-between">
        <div class="flex items-center gap-1">
          <span class="text-xs font-medium text-slate-500">跳转</span>
          <select
            v-model="quickSeekType"
            class="rounded border border-slate-200 bg-transparent px-1 py-0.5 text-xs text-slate-600 focus:border-slate-400 focus:outline-hidden"
          >
            <option value="frame">Frame</option>
            <option value="coord">Coord</option>
          </select>
        </div>
        <div class="flex items-center gap-1.5">
          <button
            type="button"
            :disabled="!isLoaded || isAudioLoading"
            class="rounded bg-slate-200 px-2 py-0.5 text-xs text-slate-700 transition-colors hover:bg-slate-300 disabled:cursor-not-allowed disabled:opacity-40"
            @click="handleQuickSeek"
          >
            GO
          </button>
          <el-input-number
            v-model="quickSeekValue"
            class="w-24!"
            :controls="false"
            size="small"
            @keydown.enter="handleQuickSeek"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useMediaQuery } from '@vueuse/core'
import { ref, computed, watch, watchEffect, onUnmounted } from 'vue'

import { useGlobalConfigStore } from '@/store/global-config.ts'
import { useAppStore, type BpmItem } from '@/store/store.ts'
import { emitter } from '@/utils/eventBus.ts'
import { formatTime, getDecimalPlaces } from '@/utils/utils.ts'

import TrackManagerPopover from './TrackManagerPopover.vue'

// 使用 VueUse 的 useMediaQuery 检测触屏设备
const isTouchDevice = useMediaQuery('(pointer: coarse)')

const { currentSong, currentSongInfo } = useAppStore()
const globalConfigStore = useGlobalConfigStore()

// 音频处理 Loading 状态
const isAudioLoading = ref(false)
let currentTaskId = 0

// --- 音轨独立音量控制响应式变量 ---
const mainVolume = ref(1.0)
const backingVolumes = ref<number[]>([])

// --- 快捷跳转 ---
const quickSeekType = ref<'frame' | 'coord'>('frame')
const quickSeekValue = ref<number | undefined>(undefined)

const handleQuickSeek = () => {
  if (
    quickSeekValue.value === undefined ||
    quickSeekValue.value === null ||
    Number.isNaN(quickSeekValue.value)
  )
    return
  seekTo(quickSeekValue.value, quickSeekType.value)
}

// --- 延迟数据读取 ---
const delayFrames = computed<number>(() => {
  const val = currentSong?.xmlObject?.TITLE?.DELAY?.Value
  const parsed = parseFloat(String(val ?? '0'))
  return isNaN(parsed) ? 0 : parsed
})

const delaySeconds = computed(() => delayFrames.value / 60)

// --- 音频核心（Web Audio 直接调度：无 <audio>、无 MediaElementSource、无 Worker 中间层） ---
const isLoaded = ref(false)
const isDragging = ref(false)

/** 调度提前量：start() 必须排在 ctx 时间轴未来，避免错过时刻被"立即播放"引入随机延迟 */
const SCHEDULE_LEAD = 0.03

interface ClockAnchor {
  /** 锚点生效的 ctx 渲染时间（秒） */
  from: number
  /** from 时刻对应的音频时间轴位置（秒，0 = 含 DELAY 静音的音轨起点） */
  pos: number
  /** 播放速率（重采样倍率） */
  rate: number
}

const playbackRate = ref(1.0)
const pitchRate = ref(1.0)

const sanitizeRate = (val: unknown, fallback = 1.0): number => {
  if (val === undefined || val === null || typeof val !== 'number' || Number.isNaN(val)) {
    return fallback
  }
  return Math.min(Math.max(val, 0.1), 4.0)
}

const playbackRateSafe = computed<number>({
  get: () => playbackRate.value,
  set: (val: number | undefined) => {
    if (val !== undefined && val !== null && !Number.isNaN(val)) {
      playbackRate.value = sanitizeRate(val)
    }
  },
})

const pitchRateSafe = computed<number>({
  get: () => pitchRate.value,
  set: (val: number | undefined) => {
    if (val !== undefined && val !== null && !Number.isNaN(val)) {
      pitchRate.value = sanitizeRate(val)
    }
  },
})

/**
 * 复合速率（两路速率相乘，均为重采样变速）
 */
const combinedRate = computed(() => {
  return playbackRate.value * pitchRate.value
})
const isAudioReady = ref(false)

let audioCtx: AudioContext | null = null
let masterGainNode: GainNode | null = null
let trackGainNodes: GainNode[] = []
/** 所有音轨解码后的原始 PCM（decodeAudioData 已统一到 ctx 采样率，直接可播，无需再编码 WAV） */
let trackBuffers: AudioBuffer[] = []
let maxTrackDuration = 0
/** 当前正在播放/排程中的 BufferSource */
let activeSources: AudioBufferSourceNode[] = []
/** 时钟锚点：渲染时间 → 音频时间轴位置的仿射映射 */
let clockAnchor: ClockAnchor | null = null
let animationFrameId: number | null = null

const clampPosition = (pos: number): number => {
  const duration = currentSongInfo.duration || 0
  return Math.max(0, Math.min(pos, duration))
}

const ensureAudioContext = (): AudioContext => {
  if (audioCtx) return audioCtx
  const Ctor = window.AudioContext || (window as any).webkitAudioContext
  // interactive：让浏览器使用尽可能小的输出缓冲
  audioCtx = new Ctor({ latencyHint: 'interactive' }) as AudioContext
  masterGainNode = audioCtx.createGain()
  masterGainNode.gain.value = globalConfigStore.musicVolume
  masterGainNode.connect(audioCtx.destination)
  return audioCtx
}

/** 渲染时刻 → 人耳听到之间估计的固有延迟（秒）：baseLatency + outputLatency，随设备/蓝牙动态更新 */
const getOutputLatency = (): number => {
  const ctx = audioCtx
  if (!ctx) return 0
  const base = Number.isFinite(ctx.baseLatency) ? ctx.baseLatency : 0
  const output = Number.isFinite((ctx as any).outputLatency) ? (ctx as any).outputLatency : 0
  const total = base + output
  if (total > 0) return total
  // 兜底：部分环境不报 outputLatency，用 getOutputTimestamp 反推
  try {
    const ts = (ctx as any).getOutputTimestamp?.()
    if (ts && ts.contextTime > 0 && ts.performanceTime > 0) {
      const elapsed = (performance.now() - ts.performanceTime) / 1000
      const lat = ctx.currentTime - (ts.contextTime + elapsed)
      if (lat > 0 && lat < 1) return lat
    }
  } catch {}
  return 0
}

/** 人工微调偏移（秒，正值 = 画面相对声音滞后）。只作用于时钟，不污染音频数据 */
const getClockOffset = (): number => Number(globalConfigStore.audioClockOffset) || 0

/** 当前渲染/听到位置在音频时间轴上的原始值（未按 duration 截断） */
const getRawDisplayPosition = (): number => {
  if (!audioCtx || !clockAnchor) return currentSongInfo.currentTime ?? 0
  const audibleCtxTime = audioCtx.currentTime - getOutputLatency() - getClockOffset()
  return clockAnchor.pos + Math.max(0, audibleCtxTime - clockAnchor.from) * clockAnchor.rate
}

/** 当前"耳朵听到的位置"（音频时间轴秒）。全部显示/seek/结束判断都以它为准 */
const getDisplayPosition = (): number => clampPosition(getRawDisplayPosition())

const disposeTrackGraph = () => {
  trackGainNodes.forEach((gain) => {
    try {
      gain.disconnect()
    } catch {}
  })
  trackGainNodes = []
}

/** 停止当前所有 BufferSource；传入 when 时在指定 ctx 时刻精确停（用于变速/重锚的无缝切换） */
const stopAllSources = (when?: number) => {
  if (!audioCtx || activeSources.length === 0) return
  activeSources.forEach((source) => {
    source.onended = () => {
      try {
        source.disconnect()
      } catch {}
    }
    try {
      if (when !== undefined) source.stop(when)
      else source.stop()
    } catch {
      try {
        source.disconnect()
      } catch {}
    }
  })
  activeSources = []
}

/**
 * 按音频时间轴位置 fromPos 与速率 rate，在 ctx 时刻 when 开始播放全部音轨。
 * DELAY 前导静音不再写进音频数据，而是在排程时用轨道 offset 表达，保证音频时间轴 = 原曲时间轴。
 */
const scheduleTrackSources = (fromPos: number, rate: number, when: number) => {
  const ctx = audioCtx
  if (!ctx) return
  const delaySec = delaySeconds.value
  trackBuffers.forEach((buffer, index) => {
    const gain = trackGainNodes[index]
    if (!gain) return
    const source = ctx.createBufferSource()
    source.buffer = buffer
    source.playbackRate.value = rate
    source.connect(gain)
    if (fromPos < delaySec) {
      // 仍处于前导静音区：等 (delaySec - fromPos)/rate 秒后从音轨 0 处开始
      source.start(when + (delaySec - fromPos) / rate, 0)
    } else {
      const offset = fromPos - delaySec
      if (offset >= buffer.duration) {
        try {
          source.disconnect()
        } catch {}
        return
      }
      source.start(when, offset)
    }
    activeSources.push(source)
  })
}

/** 从 position 起按 rate 播放，并把时钟锚点钉在同一个采样时刻上 */
const startPlaybackAt = (position: number, rate: number) => {
  const ctx = ensureAudioContext()
  const safeRate = Math.min(Math.max(rate, 0.0625), 16)
  const duration = currentSongInfo.duration || 0
  let pos = clampPosition(position)
  if (duration > 0 && pos >= duration - 0.001) pos = 0
  const when = ctx.currentTime + SCHEDULE_LEAD
  stopAllSources(when)
  clockAnchor = { from: when, pos, rate: safeRate }
  scheduleTrackSources(pos, safeRate, when)
}

const pause = () => {
  const pos = clampPosition(getDisplayPosition())
  stopAllSources()
  clockAnchor = null
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId)
    animationFrameId = null
  }
  currentSongInfo.isPlaying = false
  currentSongInfo.currentTime = pos
}

const resetPlayback = () => {
  stopAllSources()
  clockAnchor = null
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId)
    animationFrameId = null
  }
  currentSongInfo.isPlaying = false
  currentSongInfo.currentTime = 0
}

watch(
  () => currentSong?.xmlObject?.TITLE?.BPM,
  () => {
    if (isLoaded.value && isAudioReady.value) {
      resetPlayback()
    }
  },
  { deep: true },
)

// --- 依赖于 currentTime 的核心派生计算 ---
const calculatedFrame = computed(() => {
  const raw = (currentSongInfo.currentTime ?? 0) * 60 - delayFrames.value
  return {
    raw,
    rounded: Number(raw.toFixed(getDecimalPlaces(globalConfigStore.stepCoord))),
  }
})

const sortedBpmList = computed<Array<{ frame: number; bpm: number }>>(() => {
  const bpmData = currentSong?.xmlObject?.TITLE?.BPM as BpmItem[] | BpmItem | undefined
  if (!bpmData) return [{ frame: 0, bpm: 120 }]
  const list: BpmItem[] = Array.isArray(bpmData) ? bpmData : [bpmData]
  if (list.length === 0) return [{ frame: 0, bpm: 120 }]
  const sorted = list
    .map((item) => {
      const parsedBpm = parseFloat(String(item.BPM))
      return {
        frame: Number(item.Frame) || 0,
        bpm: Number.isNaN(parsedBpm) ? 120 : parsedBpm,
      }
    })
    .sort((a, b) => a.frame - b.frame)
  if (sorted[0].frame > 0) sorted.unshift({ frame: 0, bpm: sorted[0].bpm })
  return sorted
})

const calculatedBpmValue = computed<number>(() => {
  const list = sortedBpmList.value
  const tf = calculatedFrame.value.raw
  if (tf < 0) return list[0]?.bpm
  for (let i = list.length - 1; i >= 0; i--) {
    if (tf >= list[i].frame) return list[i].bpm
  }
  return list[0]?.bpm
})

const bpmTimePoints = computed(() => {
  const list = sortedBpmList.value
  const timePoints = list.map((item) => ({
    time: (item.frame + delayFrames.value) / 60,
    bpm: item.bpm,
  }))
  if (timePoints.length > 0 && timePoints[0].time > 0) {
    timePoints.unshift({ time: 0, bpm: timePoints[0].bpm })
  }
  return timePoints
})

const calculatedCoord = computed(() => {
  const t = currentSongInfo.currentTime ?? 0
  const timePoints = bpmTimePoints.value
  let totalCoord = 0

  for (let i = 0; i < timePoints.length; i++) {
    const curr = timePoints[i]
    const next = timePoints[i + 1]
    const start = curr.time
    const end = next ? Math.min(t, next.time) : t
    if (t > start) {
      const segDuration = end - start
      if (segDuration > 0) {
        totalCoord += segDuration * (curr.bpm / 5)
      }
    }
    if (t <= end) break
  }
  return {
    raw: totalCoord,
    rounded: Number(totalCoord.toFixed(getDecimalPlaces(globalConfigStore.stepCoord))),
  }
})

// 监听并实时写回 currentSongInfo，保证与外部实时同步
watchEffect(() => {
  currentSongInfo.currentFrame = calculatedFrame.value
  currentSongInfo.currentCoord = calculatedCoord.value
  currentSongInfo.bpmValue = calculatedBpmValue.value
})

const getSecondsFromCoord = (targetCoord: number): number => {
  if (targetCoord <= 0) return 0
  const timePoints = bpmTimePoints.value
  if (timePoints.length === 0) return 0

  let accumulatedCoord = 0

  for (let i = 0; i < timePoints.length; i++) {
    const curr = timePoints[i]
    const next = timePoints[i + 1]
    const start = curr.time
    const rate = curr.bpm / 5

    if (!next) {
      if (rate === 0) return start
      const dt = (targetCoord - accumulatedCoord) / rate
      return Math.max(0, start + dt)
    }

    const segDuration = next.time - start
    const maxSegmentCoordChange = segDuration * rate
    const endCoord = accumulatedCoord + maxSegmentCoordChange

    if (rate > 0) {
      if (targetCoord >= accumulatedCoord && targetCoord <= endCoord) {
        return start + (targetCoord - accumulatedCoord) / rate
      }
    } else if (rate < 0) {
      if (targetCoord <= accumulatedCoord && targetCoord >= endCoord) {
        return start + (targetCoord - accumulatedCoord) / rate
      }
    } else {
      if (Math.abs(targetCoord - accumulatedCoord) < 1e-6) {
        return start
      }
    }

    accumulatedCoord = endCoord
  }

  return 0
}

const isEditingTime = ref(false)
const inputTimeString = ref('')

const vFocus = {
  mounted: (el: HTMLInputElement) => {
    el.focus()
    el.select()
  },
}

const lastVolume = ref(1.0)

// 重构音频 Graph 节点：每轨 BufferSource → 独立 Gain → masterGain → destination
const setupAudioNodes = (totalTracks: number) => {
  const ctx = ensureAudioContext()
  disposeTrackGraph()
  for (let i = 0; i < totalTracks; i++) {
    const trackGain = ctx.createGain()
    trackGain.connect(masterGainNode!)
    trackGainNodes.push(trackGain)
  }
  updateTrackGains()
}

const updateTrackGains = () => {
  if (trackGainNodes[0]) {
    trackGainNodes[0].gain.value = mainVolume.value
  }
  backingVolumes.value.forEach((vol, idx) => {
    const gainIdx = idx + 1
    if (trackGainNodes[gainIdx]) {
      trackGainNodes[gainIdx].gain.value = vol
    }
  })
}

watch(
  [mainVolume, backingVolumes],
  () => {
    updateTrackGains()
  },
  { deep: true },
)

// 核心：解码全部音轨（decodeAudioData 直接得到 ctx 采样率 PCM，无需 Worker / WAV / Blob）
const rebuildAudio = async () => {
  resetPlayback()

  const mainFile = currentSong?.audioFile
  const backingFiles = currentSong?.backingTracks || []

  if (!mainFile) {
    trackBuffers = []
    maxTrackDuration = 0
    disposeTrackGraph()
    currentSongInfo.duration = 0
    isLoaded.value = false
    isAudioReady.value = false
    isAudioLoading.value = false
    return
  }

  const taskId = ++currentTaskId
  isAudioLoading.value = true
  isAudioReady.value = false

  try {
    const ctx = ensureAudioContext()
    const filesToDecode = [mainFile, ...backingFiles]
    const decodedBuffers: AudioBuffer[] = await Promise.all(
      filesToDecode.map(async (file) => {
        const arrayBuffer = await file.arrayBuffer()
        return await ctx.decodeAudioData(arrayBuffer)
      }),
    )

    if (taskId !== currentTaskId) return

    trackBuffers = decodedBuffers
    maxTrackDuration = decodedBuffers.reduce((max, buf) => Math.max(max, buf.duration), 0)
    currentSongInfo.duration = delaySeconds.value + maxTrackDuration
    setupAudioNodes(decodedBuffers.length)
    isAudioReady.value = true
    isAudioLoading.value = false
    isLoaded.value = true
  } catch (err) {
    console.error('多音轨音频解码失败:', err)
    if (taskId === currentTaskId) {
      isAudioLoading.value = false
      isAudioReady.value = false
      isLoaded.value = false
    }
  }
}

watch(
  [() => currentSong?.audioFile, () => currentSong?.backingTracks?.length],
  () => {
    const backingLen = currentSong?.backingTracks?.length || 0
    while (backingVolumes.value.length < backingLen) {
      backingVolumes.value.push(0)
    }
    if (backingVolumes.value.length > backingLen) {
      backingVolumes.value = backingVolumes.value.slice(0, backingLen)
    }

    rebuildAudio()
  },
  { immediate: true },
)

// DELAY 变化只改坐标轴映射，不需要重新解码：刷新时长，播放中则按"内容位置不变"重锚
watch(delayFrames, (newDelay, oldDelay) => {
  if (!isAudioReady.value) return
  currentSongInfo.duration = newDelay / 60 + maxTrackDuration
  if (currentSongInfo.isPlaying) {
    const contentPos = Math.max(0, getRawDisplayPosition() - oldDelay / 60)
    startPlaybackAt(contentPos + newDelay / 60, combinedRate.value)
  } else {
    currentSongInfo.currentTime = clampPosition(currentSongInfo.currentTime)
  }
})

let playRequestToken = 0

const playAt = async (offset: number) => {
  if (!isLoaded.value || !isAudioReady.value || isAudioLoading.value) return

  const token = ++playRequestToken
  const ctx = ensureAudioContext()

  if (ctx.state === 'suspended') {
    try {
      await ctx.resume()
    } catch (e) {
      console.warn('AudioContext 恢复失败', e)
    }
    if (token !== playRequestToken) return
  }

  startPlaybackAt(offset, combinedRate.value)
  currentSongInfo.isPlaying = true
  updateProgress()
}

const togglePlay = () => {
  if (!isLoaded.value || !isAudioReady.value || isAudioLoading.value) return
  if (currentSongInfo.isPlaying) {
    playRequestToken++
    pause()
  } else {
    const startPos =
      currentSongInfo.currentTime >= currentSongInfo.duration - 0.05
        ? 0
        : currentSongInfo.currentTime
    playAt(startPos)
  }
}

// --- 处理 mitt 事件监听 ---
const handleDecreaseBeat = () => {
  playbackRateSafe.value = Math.max(0.1, Number((playbackRateSafe.value - 0.1).toFixed(1)))
}
const handleIncreaseBeat = () => {
  playbackRateSafe.value = Math.min(2.0, Number((playbackRateSafe.value + 0.1).toFixed(1)))
}
const handleResetBeat = () => {
  playbackRateSafe.value = 1.0
}
const handleDecreaseSpeed = () => {
  pitchRateSafe.value = Math.max(0.1, Number((pitchRateSafe.value - 0.1).toFixed(1)))
}
const handleIncreaseSpeed = () => {
  pitchRateSafe.value = Math.min(2.0, Number((pitchRateSafe.value + 0.1).toFixed(1)))
}
const handleResetSpeed = () => {
  pitchRateSafe.value = 1.0
}

/**
 * 监听 seekTo 事件（兼容对象传参、数组传参或多参数传参）
 */
const handleSeekToEvent = (payload: any, typeArg?: 'time' | 'frame' | 'coord') => {
  if (payload === undefined || payload === null) return

  if (Array.isArray(payload)) {
    seekTo(payload[0], payload[1])
  } else if (typeof payload === 'object') {
    seekTo(payload.target ?? payload.value, payload.type)
  } else {
    seekTo(payload, typeArg ?? 'frame')
  }
}

emitter.on('seekTo', handleSeekToEvent)
emitter.on('toggle-play', togglePlay)
emitter.on('decrease-beat', handleDecreaseBeat)
emitter.on('increase-beat', handleIncreaseBeat)
emitter.on('reset-beat', handleResetBeat)
emitter.on('decrease-speed', handleDecreaseSpeed)
emitter.on('increase-speed', handleIncreaseSpeed)
emitter.on('reset-speed', handleResetSpeed)

const finishPlayback = () => {
  stopAllSources()
  clockAnchor = null
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId)
    animationFrameId = null
  }
  currentSongInfo.isPlaying = false
  currentSongInfo.currentTime = currentSongInfo.duration
}

const updateProgress = () => {
  if (!currentSongInfo.isPlaying || !audioCtx) return

  const pos = getDisplayPosition()
  if (!isDragging.value) {
    currentSongInfo.currentTime = pos
  }

  if (pos < currentSongInfo.duration - 1e-4) {
    animationFrameId = requestAnimationFrame(updateProgress)
  } else {
    finishPlayback()
  }
}

watch(
  () => globalConfigStore.musicVolume,
  (val) => {
    if (masterGainNode) {
      masterGainNode.gain.value = val
    }
  },
  { immediate: true },
)

const toggleMute = () => {
  if (globalConfigStore.musicVolume === 0) {
    globalConfigStore.musicVolume = lastVolume.value || 1.0
  } else {
    lastVolume.value = globalConfigStore.musicVolume || 1.0
    globalConfigStore.musicVolume = 0
  }
}

const handleSliderInput = () => {
  isDragging.value = true
}

const handleSeek = (val: number) => {
  if (isAudioLoading.value) return
  const target = clampPosition(val)
  if (currentSongInfo.isPlaying) {
    // 播放中跳转：立刻按新位置重排程（时钟与音频同一采样点重新锚定）
    startPlaybackAt(target, combinedRate.value)
  } else {
    clockAnchor = null
    currentSongInfo.currentTime = target
  }
  isDragging.value = false
}

const parseTimeToSeconds = (str: string) => {
  const s = str.trim()
  if (!s) return null
  if (s.includes(':')) {
    const [mins, secs] = s.split(':').map(Number)
    if (isNaN(mins) || isNaN(secs)) return null
    return mins * 60 + secs
  }
  const val = parseFloat(s)
  return isNaN(val) ? null : val
}

const handleDoubleClickTime = () => {
  if (!isLoaded.value || isAudioLoading.value) return
  inputTimeString.value = formattedCurrentTime.value
  isEditingTime.value = true
}

const submitTimeChange = () => {
  if (!isEditingTime.value) return
  const inputDisplayTime = parseTimeToSeconds(inputTimeString.value)
  if (inputDisplayTime !== null) {
    const actualTime = inputDisplayTime + delaySeconds.value
    handleSeek(Math.max(0, Math.min(actualTime, currentSongInfo.duration)))
  }
  isEditingTime.value = false
}

const cancelTimeEdit = () => {
  isEditingTime.value = false
}

const formattedDuration = computed(() =>
  formatTime(Math.max(0, (currentSongInfo.duration ?? 0) - delaySeconds.value)),
)
const formattedCurrentTime = computed(() =>
  formatTime(Math.max(0, (currentSongInfo.currentTime ?? 0) - delaySeconds.value)),
)

const seekTo = (target: number | string, type: 'time' | 'frame' | 'coord') => {
  if (isAudioLoading.value) return
  let seconds: number | null = null
  if (type === 'frame') {
    const targetFrame = Number(target)
    if (!isNaN(targetFrame)) {
      seconds = (targetFrame + delayFrames.value) / 60
    }
  } else if (type === 'coord') {
    const targetCoord = Number(target)
    if (!isNaN(targetCoord)) {
      seconds = getSecondsFromCoord(targetCoord)
    }
  } else {
    const parsedDisplayTime =
      typeof target === 'number' ? target : parseTimeToSeconds(String(target))
    if (parsedDisplayTime !== null) {
      seconds = parsedDisplayTime + delaySeconds.value
    }
  }

  if (seconds !== null && !isNaN(seconds)) {
    handleSeek(Math.max(0, Math.min(seconds, currentSongInfo.duration)))
  }
}

// 速率变化：按 coord 刻度取整后以新速率无缝重排程（时钟与音频一起重锚）
watch(combinedRate, () => {
  if (!isLoaded.value || !isAudioReady.value) return
  seekTo(calculatedCoord.value.rounded, 'coord')
})

onUnmounted(() => {
  playRequestToken++
  pause()
  emitter.off('seekTo', handleSeekToEvent)
  emitter.off('toggle-play', togglePlay)
  emitter.off('decrease-beat', handleDecreaseBeat)
  emitter.off('increase-beat', handleIncreaseBeat)
  emitter.off('reset-beat', handleResetBeat)
  emitter.off('decrease-speed', handleDecreaseSpeed)
  emitter.off('increase-speed', handleIncreaseSpeed)
  emitter.off('reset-speed', handleResetSpeed)

  disposeTrackGraph()
  if (masterGainNode) {
    try {
      masterGainNode.disconnect()
    } catch {}
    masterGainNode = null
  }
  try {
    audioCtx?.close()
  } catch {}
  audioCtx = null
})
</script>
