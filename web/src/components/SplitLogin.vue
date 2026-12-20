<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'

export type LoginStage = 'idle' | 'scan' | 'ok' | 'err'

const props = defineProps<{
  dark: boolean
  ready: boolean
  busy: boolean
  error: string
  notice: string
  totpRequired: boolean
  username: string
  password: string
  code: string
  stage: LoginStage
}>()

const emit = defineEmits<{
  'update:dark': [value: boolean]
  'update:username': [value: string]
  'update:password': [value: string]
  'update:code': [value: string]
  submit: []
  reset: []
  'clear-error': []
}>()

// ── Seeded Cinema Filmstrip background (deterministic across reloads) ──
interface FilmFrame {
  dim: boolean
  lit: boolean
  play: boolean
  dot?: { c: string; blink: boolean; d: string; o: string }
}
interface FilmStrip {
  offset: number
  frames: FilmFrame[]
}

const FILM_STRIPS: FilmStrip[] = (() => {
  let seed = 19
  const rnd = () => (seed = (seed * 16807) % 2147483647) / 2147483647
  const colors = ['g', 'g', 'b', 'b', 'a']
  return Array.from({ length: 12 }, (_, col) => {
    const frames: FilmFrame[] = []
    for (let row = 0; row < 20; row++) {
      const r = rnd()
      const dot = r > 0.58 && r < 0.82
        ? (() => {
            const c = colors[Math.floor(rnd() * colors.length)]
            const blink = rnd() < 0.25
            return {
              c,
              blink,
              d: (1.2 + rnd() * 2.4).toFixed(2) + 's',
              o: (-rnd() * 3).toFixed(2) + 's',
            }
          })()
        : undefined
      frames.push({ dim: r < 0.2, lit: r > 0.84, play: r > 0.72, dot })
    }
    return { offset: -18 - (col % 3) * 14, frames }
  })
})()

// ── Rotating subtitles ──
const SUB_LINES = [
  '多线路 Emby 智能中转控制台',
  '统一入口，自动分配最优中转线路',
  '实时流量统计与节点链路监控',
  '轻量化管理，随时掌握源站与线路状态',
]
const subIdx = ref(0)
const subPhase = ref('')
const pwdFocused = ref(false)
const showPwd = ref(false)
const kbOpen = ref(false)

const userRef = ref<HTMLInputElement | null>(null)
const pwdRef = ref<HTMLInputElement | null>(null)
const totpRef = ref<HTMLInputElement | null>(null)

const heroMood = computed(() => {
  if (props.stage === 'scan' || props.stage === 'ok' || props.stage === 'err') return props.stage
  if (pwdFocused.value && !showPwd.value) return 'cover'
  return 'idle'
})

const heroTint = computed(() => {
  return ({ ok: '#4ade80', err: '#ff5a6e', scan: '#38bdf8' } as Record<string, string>)[heroMood.value] || ''
})

const haloOpacity = computed(() => {
  return ({ ok: 0.9, err: 0.9, scan: 0.65 } as Record<string, number>)[heroMood.value] || 0
})

const coreColor = computed(() => {
  if (heroMood.value === 'err') return '#ff5a6e'
  if (heroMood.value === 'scan') return '#38bdf8'
  return '#ffffff'
})

const btnMode = computed<'idle' | 'load' | 'done'>(() => {
  if (props.stage === 'ok') return 'done'
  if (props.stage === 'scan' || props.busy || !props.ready) return 'load'
  return 'idle'
})

// ── Damped spring for MorphButton ──
class LoginSpring {
  x: number
  target: number
  v = 0
  k: number
  d: number
  constructor(val: number, stiffness = 175, damping = 16) {
    this.x = val
    this.target = val
    this.k = stiffness
    this.d = damping
  }
  step(dt: number) {
    this.v += ((this.target - this.x) * this.k - this.v * this.d) * dt
    this.x += this.v * dt
    return this.x
  }
}
const clampNum = (v: number, lo: number, hi: number) => Math.max(lo, Math.min(hi, v))

const submitRowRef = ref<HTMLElement | null>(null)
const submitBtnRef = ref<HTMLButtonElement | null>(null)
const btnTxtRef = ref<HTMLElement | null>(null)
const btnSpinRef = ref<HTMLElement | null>(null)
const btnDoneRef = ref<HTMLElement | null>(null)
const btnTickRef = ref<SVGPathElement | null>(null)

let morphRaf = 0
let tickTimer: ReturnType<typeof setTimeout> | undefined
let textTimer: ReturnType<typeof setTimeout> | undefined
let subTimer: ReturnType<typeof setInterval> | undefined
let subSwapTimer: ReturnType<typeof setTimeout> | undefined
let morphSprings: Record<'w' | 'r' | 't' | 'p' | 'd' | 'g' | 'k', LoginSpring> | null = null
let morphRot = 0

function fullBtnWidth() {
  return submitRowRef.value?.getBoundingClientRect().width || 344
}

function applyMorphMode(mode: 'idle' | 'load' | 'done') {
  const s = morphSprings
  if (!s) return
  const full = fullBtnWidth()
  clearTimeout(tickTimer)
  clearTimeout(textTimer)
  if (mode === 'load') {
    s.w.x = full
    s.w.v = 0
    s.w.target = 48
    s.r.target = 24
    s.t.target = 0
    s.p.target = 1
    s.d.target = 0
    s.g.target = 0
    s.k.target = 0
  } else if (mode === 'done') {
    s.w.target = Math.min(176, full)
    s.r.target = 24
    s.t.target = 0
    s.p.target = 0
    s.d.target = 1
    s.g.target = 1
    tickTimer = setTimeout(() => { s.k.target = 1 }, 130)
  } else {
    s.w.target = full
    s.r.target = 9
    s.p.target = 0
    s.d.target = 0
    s.g.target = 0
    s.k.target = 0
    textTimer = setTimeout(() => { s.t.target = 1 }, 90)
  }
}

watch(btnMode, (next) => applyMorphMode(next))

watch(() => props.totpRequired, (on) => {
  requestAnimationFrame(() => {
    if (on) totpRef.value?.focus()
    else userRef.value?.focus()
  })
})

function togglePassword() {
  showPwd.value = !showPwd.value
  pwdRef.value?.focus()
}

function onSubmit() {
  if (!props.ready || props.busy || props.stage === 'ok') return
  emit('submit')
}

// ── Top-right pull-cord pendant lamp ──
const lampRef = ref<HTMLElement | null>(null)
const cordRef = ref<HTMLButtonElement | null>(null)
const bulbRef = ref<HTMLElement | null>(null)
const MAX_PULL = 60
const TRIP_PULL = 24
let cordStartY: number | null = null
let cordPull = 0

function setPull(px: number) {
  cordPull = px
  cordRef.value?.style.setProperty('--pull', px + 'px')
}
function replayAnim(el: HTMLElement | null, cls: string) {
  if (!el) return
  el.classList.remove(cls)
  void el.offsetWidth
  el.classList.add(cls)
}
function flipTheme() {
  const nextDark = !props.dark
  const apply = () => emit('update:dark', nextDark)
  const calm = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const doc = document as Document & { startViewTransition?: (cb: () => void) => { ready: Promise<void> } }
  if (!doc.startViewTransition || calm || !bulbRef.value) {
    apply()
    return
  }
  const bulb = bulbRef.value.getBoundingClientRect()
  const x = bulb.left + bulb.width / 2
  const y = bulb.top + bulb.height / 2
  const r = Math.hypot(Math.max(x, window.innerWidth - x), Math.max(y, window.innerHeight - y))
  const change = doc.startViewTransition(apply)
  change.ready.then(() => {
    document.documentElement.animate(
      { clipPath: [`circle(0px at ${x}px ${y}px)`, `circle(${r}px at ${x}px ${y}px)`] },
      { duration: 700, easing: 'cubic-bezier(.2, .8, .2, 1)', pseudoElement: '::view-transition-new(root)' },
    )
  }).catch(() => {})
}
function releaseCord(trip: boolean) {
  cordRef.value?.classList.remove('held')
  setPull(0)
  replayAnim(cordRef.value, 'swing')
  replayAnim(lampRef.value, 'sway')
  if (trip) flipTheme()
}
function onCordDown(e: PointerEvent) {
  cordStartY = e.clientY
  cordRef.value?.setPointerCapture(e.pointerId)
  cordRef.value?.classList.add('held')
}
function onCordMove(e: PointerEvent) {
  if (cordStartY === null) return
  const d = Math.max(0, e.clientY - cordStartY)
  setPull(Math.round(MAX_PULL * (1 - Math.exp(-d / MAX_PULL))))
}
function onCordEnd(e: PointerEvent) {
  if (cordStartY === null) return
  cordStartY = null
  if (e.type === 'pointercancel') { releaseCord(false); return }
  if (cordPull >= TRIP_PULL) { releaseCord(true); return }
  if (cordPull > 4) { releaseCord(false); return }
  cordRef.value?.classList.remove('held')
  setPull(TRIP_PULL + 6)
  setTimeout(() => releaseCord(true), 160)
}
function onCordClick(e: MouseEvent) {
  if (e.detail !== 0) return
  setPull(TRIP_PULL + 6)
  setTimeout(() => releaseCord(true), 160)
}

function onWindowResize() {
  if (btnMode.value === 'idle' && morphSprings) {
    morphSprings.w.x = morphSprings.w.target = fullBtnWidth()
  }
  if (window.visualViewport) {
    kbOpen.value = window.innerWidth <= 860 && window.visualViewport.height < window.innerHeight * 0.78
  }
}

onMounted(() => {
  const calm = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  if (!calm) {
    subTimer = setInterval(() => {
      if (document.hidden || props.busy || pwdFocused.value || props.totpRequired) return
      subPhase.value = 'is-out'
      subSwapTimer = setTimeout(() => {
        subIdx.value = (subIdx.value + 1) % SUB_LINES.length
        subPhase.value = 'is-enter'
        requestAnimationFrame(() => requestAnimationFrame(() => { subPhase.value = '' }))
      }, 340)
    }, 3800)
  }

  const w = fullBtnWidth()
  morphSprings = {
    w: new LoginSpring(w, 280, 23),
    r: new LoginSpring(9, 280, 23),
    t: new LoginSpring(1, 380, 28),
    p: new LoginSpring(0, 290, 26),
    d: new LoginSpring(0, 220, 20),
    g: new LoginSpring(0, 200, 28),
    k: new LoginSpring(0, 140, 20),
  }
  if (btnTickRef.value) {
    btnTickRef.value.style.strokeDasharray = '22'
    btnTickRef.value.style.strokeDashoffset = '22'
  }
  if (btnMode.value !== 'idle') applyMorphMode(btnMode.value)

  window.addEventListener('resize', onWindowResize)
  window.visualViewport?.addEventListener('resize', onWindowResize)

  let last = performance.now()
  const frame = (now: number) => {
    const s = morphSprings
    const btn = submitBtnRef.value
    const txt = btnTxtRef.value
    const spin = btnSpinRef.value
    const done = btnDoneRef.value
    const tick = btnTickRef.value
    if (s && btn && txt && spin && done && tick) {
      const dt = Math.min(0.032, (now - last) / 1000)
      last = now
      const unit = (v: number) => clampNum(v, 0, 1)
      morphRot = (morphRot + dt * 522) % 360
      const curW = s.w.step(dt)
      const rad = s.r.step(dt)
      const tv = unit(s.t.step(dt))
      const pv = unit(s.p.step(dt))
      const dv = unit(s.d.step(dt))
      const gv = unit(s.g.step(dt))
      const kv = unit(s.k.step(dt))
      if (btnMode.value === 'idle' && Math.abs(s.w.target - curW) < 0.6 && Math.abs(s.w.v) < 1) {
        btn.style.width = ''
        btn.style.borderRadius = ''
      } else {
        btn.style.width = Math.max(48, curW).toFixed(2) + 'px'
        btn.style.borderRadius = Math.max(9, rad).toFixed(2) + 'px'
      }
      btn.style.background = gv > 0.01 ? `color-mix(in srgb, #16a34a ${(gv * 100).toFixed(1)}%, var(--sl-btn))` : ''
      txt.style.opacity = tv.toFixed(3)
      txt.style.transform = `translateY(${((1 - tv) * 12).toFixed(2)}px)`
      spin.style.opacity = pv.toFixed(3)
      spin.style.transform = `rotate(${morphRot.toFixed(1)}deg) scale(${(0.65 + 0.35 * pv).toFixed(3)})`
      done.style.opacity = dv.toFixed(3)
      done.style.transform = `translateY(${((1 - dv) * 10).toFixed(2)}px)`
      tick.style.strokeDashoffset = (22 * (1 - kv)).toFixed(2)
    }
    morphRaf = requestAnimationFrame(frame)
  }
  morphRaf = requestAnimationFrame(frame)
})

onUnmounted(() => {
  cancelAnimationFrame(morphRaf)
  clearTimeout(tickTimer)
  clearTimeout(textTimer)
  clearInterval(subTimer)
  clearTimeout(subSwapTimer)
  window.removeEventListener('resize', onWindowResize)
  window.visualViewport?.removeEventListener('resize', onWindowResize)
})
</script>

<template>
  <main class="split-login" :class="{ 'kb-open': kbOpen }">
    <!-- Top-right pull-cord pendant lamp -->
    <div ref="lampRef" class="sl-lamp">
      <span class="sl-lamp-glow"></span>
      <span class="sl-lamp-wire"></span>
      <span ref="bulbRef" class="sl-lamp-bulb"></span>
      <span class="sl-lamp-shade"></span>
      <button
        ref="cordRef"
        class="sl-cord"
        type="button"
        :aria-pressed="!dark ? 'true' : 'false'"
        :aria-label="!dark ? '关灯（切换到深色）' : '开灯（切换到浅色）'"
        title="拉一下开关灯"
        @pointerdown="onCordDown"
        @pointermove="onCordMove"
        @pointerup="onCordEnd"
        @pointercancel="onCordEnd"
        @click="onCordClick"
      >
        <span class="sl-cord-line"></span>
        <span class="sl-cord-bead"></span>
      </button>
    </div>

    <!-- Left dark stage: Cinema Filmstrip + Relay Core -->
    <section class="sl-stage" :data-state="heroMood">
      <div class="sl-film-wall" aria-hidden="true">
        <div
          v-for="(strip, si) in FILM_STRIPS"
          :key="si"
          class="sl-film-strip"
          :style="{ marginTop: strip.offset + 'px' }"
        >
          <div
            v-for="(fr, fi) in strip.frames"
            :key="fi"
            class="sl-film-frame"
            :class="{ dim: fr.dim, lit: fr.lit }"
          >
            <span v-if="fr.play" class="sl-film-play"></span>
            <i
              v-if="fr.dot"
              class="sl-film-dot"
              :class="['sl-led-' + fr.dot.c, { blink: fr.dot.blink }]"
              :style="fr.dot.blink ? { '--d': fr.dot.d, '--o': fr.dot.o } : undefined"
            ></i>
          </div>
        </div>
      </div>

      <div class="sl-hero">
        <svg viewBox="0 0 260 260" fill="none" aria-hidden="true">
          <defs>
            <radialGradient id="slOrbFill" cx="35%" cy="28%" r="74%">
              <stop offset="0%" stop-color="#2c303e" />
              <stop offset="52%" stop-color="#161822" />
              <stop offset="88%" stop-color="#0d0e15" />
              <stop offset="100%" stop-color="#090a0f" />
            </radialGradient>
            <radialGradient id="slAura" cx="50%" cy="50%" r="50%">
              <stop offset="58%" stop-color="#e2e8f0" stop-opacity=".30" />
              <stop offset="76%" stop-color="#94a3b8" stop-opacity=".11" />
              <stop offset="100%" stop-color="#94a3b8" stop-opacity="0" />
            </radialGradient>
            <radialGradient id="slHalo" cx="50%" cy="50%" r="50%">
              <stop offset="52%" :stop-color="heroTint || '#38bdf8'" stop-opacity=".38" />
              <stop offset="100%" :stop-color="heroTint || '#38bdf8'" stop-opacity="0" />
            </radialGradient>
            <radialGradient id="slFloor" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="#05060a" stop-opacity=".78" />
              <stop offset="68%" stop-color="#05060a" stop-opacity=".28" />
              <stop offset="100%" stop-color="#05060a" stop-opacity="0" />
            </radialGradient>
            <linearGradient id="slRim" x1="78" y1="74" x2="182" y2="182" gradientUnits="userSpaceOnUse">
              <stop offset="0%" stop-color="#ffffff" stop-opacity=".95" />
              <stop offset="40%" stop-color="#cbd5e1" stop-opacity=".45" />
              <stop offset="100%" stop-color="#64748b" stop-opacity=".18" />
            </linearGradient>
            <filter id="slGlow" x="-40%" y="-40%" width="180%" height="180%">
              <feGaussianBlur stdDeviation="2.2" result="b" />
              <feMerge>
                <feMergeNode in="b" />
                <feMergeNode in="SourceGraphic" />
              </feMerge>
            </filter>
          </defs>

          <ellipse cx="130" cy="216" rx="52" ry="8" fill="url(#slFloor)" />
          <g stroke="#e2e8f0" stroke-width="2" stroke-linecap="round">
            <path class="sl-sparkle" style="--sd:0ms" d="M46 66v10M41 71h10" />
            <path class="sl-sparkle" style="--sd:90ms" d="M214 60v10M209 65h10" stroke="#4ade80" />
            <circle class="sl-sparkle" style="--sd:60ms" cx="204" cy="180" r="2.6" fill="#4ade80" stroke="none" />
          </g>

          <g class="sl-hero-float">
            <circle cx="130" cy="128" r="88" fill="url(#slHalo)" :opacity="haloOpacity" style="transition:opacity .3s ease" />
            <circle class="sl-aura" cx="130" cy="128" r="88" fill="url(#slAura)" />
            <circle class="sl-mote" style="--md:5.2s;--mo:0s" cx="56" cy="96" r="1.8" fill="#e2e8f0" />
            <circle class="sl-mote" style="--md:6.4s;--mo:-2.1s" cx="206" cy="108" r="1.5" fill="#e2e8f0" />
            <circle class="sl-mote" style="--md:5.8s;--mo:-3.4s" cx="192" cy="182" r="2.0" fill="#94a3b8" />

            <g class="sl-hero-shake">
              <g class="sl-hero-pop">
                <!-- C1: Relay Core -->
                <circle cx="130" cy="128" r="57" fill="url(#slOrbFill)" />
                <circle cx="130" cy="128" r="57" :stroke="heroTint && heroMood !== 'scan' ? heroTint : 'url(#slRim)'" stroke-width="1.8" />
                <circle cx="130" cy="128" r="42" fill="#090b11" stroke="rgba(255,255,255,.08)" stroke-width="1" />
                <g class="sl-spin-med">
                  <circle cx="130" cy="128" r="69" stroke="rgba(74, 222, 128, .48)" stroke-width="1.6" stroke-dasharray="38 180" stroke-linecap="round" />
                  <circle cx="199" cy="128" r="3" fill="#4ade80" />
                </g>
                <g class="sl-spin-rev">
                  <circle cx="130" cy="128" r="80" stroke="rgba(56, 189, 248, .42)" stroke-width="1.4" stroke-dasharray="28 220" stroke-linecap="round" />
                  <circle cx="50" cy="128" r="2.6" fill="#38bdf8" />
                </g>
                <path d="M90 95 C101 82 116 76 133 77" stroke="rgba(255,255,255,.24)" stroke-width="2" stroke-linecap="round" />
                <circle class="sl-scan-ring" cx="130" cy="128" r="64" stroke="#38bdf8" stroke-width="2.4" stroke-linecap="round" filter="url(#slGlow)" />

                <g filter="url(#slGlow)">
                  <path
                    d="M121 112 L147 128 L121 144 Z"
                    :fill="coreColor"
                    :stroke="coreColor"
                    stroke-width="2"
                    stroke-linejoin="round"
                    :opacity="heroMood === 'ok' ? 0 : heroMood === 'cover' ? 0.52 : 1"
                    style="transition:fill .25s, stroke .25s, opacity .25s"
                  />
                  <path
                    d="M121 128 L127.5 134.5 L141 120"
                    stroke="#4ade80"
                    stroke-width="3.4"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    :opacity="heroMood === 'ok' ? 1 : 0"
                    style="transition:opacity .2s"
                  />
                </g>
              </g>
            </g>
          </g>
        </svg>
      </div>
    </section>

    <!-- Right form pane -->
    <section class="sl-pane">
      <div class="sl-box">
        <div class="sl-wordmark-row" aria-label="EmbyRelay">
          <svg class="sl-brand-icon" viewBox="0 0 28 28" fill="none" aria-hidden="true">
            <path d="M5.5 9.5C7.6 6.2 11.1 4.2 15 4.2C18.5 4.2 21.4 5.9 23 8.5" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
            <path d="M20.2 8.7H23.4V5.5" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
            <path d="M22.5 18.5C20.4 21.8 16.9 23.8 13 23.8C9.5 23.8 6.6 22.1 5 19.5" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
            <path d="M7.8 19.3H4.6V22.5" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
            <path d="M11.6 10.4L18.2 14L11.6 17.6V10.4Z" fill="currentColor" stroke="currentColor" stroke-width="1.2" stroke-linejoin="round" />
          </svg>
          <span class="sl-wordmark-text">EMBYRELAY</span>
        </div>

        <h1 class="sl-heading">{{ totpRequired ? '两步验证' : '登录控制台' }}</h1>
        <p class="sl-sub">
          <span v-if="totpRequired" class="sl-sub-line">账户已开启两步验证，请输入认证器中的 6 位动态码</span>
          <span v-else class="sl-sub-line" :class="subPhase">{{ SUB_LINES[subIdx] }}</span>
        </p>

        <form class="sl-form" :inert="!ready" :aria-busy="!ready || busy" @submit.prevent="onSubmit">
          <template v-if="!totpRequired">
            <div class="sl-field">
              <input
                ref="userRef"
                class="sl-input"
                type="text"
                name="username"
                autocomplete="username"
                placeholder="输入用户名"
                aria-label="用户名"
                :value="username"
                :aria-invalid="error ? 'true' : 'false'"
                @input="emit('update:username', ($event.target as HTMLInputElement).value); emit('clear-error')"
              />
            </div>
            <div class="sl-field">
              <input
                ref="pwdRef"
                class="sl-input has-action"
                :type="showPwd ? 'text' : 'password'"
                name="password"
                autocomplete="current-password"
                placeholder="输入访问密码"
                aria-label="访问密码"
                :value="password"
                :aria-invalid="error ? 'true' : 'false'"
                @input="emit('update:password', ($event.target as HTMLInputElement).value); emit('clear-error')"
                @focus="pwdFocused = true"
                @blur="pwdFocused = false"
              />
              <button
                type="button"
                class="sl-show"
                :aria-pressed="showPwd ? 'true' : 'false'"
                @click="togglePassword"
              >{{ showPwd ? '隐藏' : '显示' }}</button>
            </div>
          </template>

          <template v-else>
            <div class="sl-field">
              <input
                ref="totpRef"
                class="sl-input is-mono"
                type="text"
                inputmode="numeric"
                maxlength="6"
                autocomplete="one-time-code"
                placeholder="输入 6 位动态验证码"
                aria-label="两步验证码"
                :value="code"
                :aria-invalid="error ? 'true' : 'false'"
                @input="emit('update:code', ($event.target as HTMLInputElement).value); emit('clear-error')"
              />
            </div>
            <button type="button" class="sl-totp-back" :disabled="busy" @click="emit('reset')">
              ← 返回账号密码登录
            </button>
          </template>

          <div ref="submitRowRef" class="sl-submit-row">
            <button
              ref="submitBtnRef"
              class="sl-submit"
              type="submit"
              :disabled="btnMode !== 'idle'"
              :aria-label="btnMode === 'load' ? '验证中' : btnMode === 'done' ? '已解锁' : undefined"
            >
              <span ref="btnTxtRef" class="sl-btn-txt">{{ totpRequired ? '验证并登录' : '登录' }}</span>
              <span ref="btnSpinRef" class="sl-btn-spin" aria-hidden="true"></span>
              <span ref="btnDoneRef" class="sl-btn-done" aria-hidden="true">
                <svg viewBox="0 0 24 24"><path ref="btnTickRef" d="M5 12.5l4.5 4.5L19 7.5" /></svg>
                <span>已解锁</span>
              </span>
            </button>
          </div>

          <div v-if="notice && !error" class="sl-notice" role="status">{{ notice }}</div>
          <div class="sl-error" role="alert">{{ error }}</div>
        </form>
      </div>

      <footer class="sl-footer">
        <a class="sl-gh" href="https://github.com/ecouus/EmbyRelay" target="_blank" rel="noopener noreferrer" aria-label="前往 GitHub 仓库">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M12 2C6.48 2 2 6.58 2 12.23c0 4.52 2.87 8.35 6.84 9.7.5.1.68-.22.68-.49 0-.24-.01-.88-.01-1.73-2.78.62-3.37-1.37-3.37-1.37-.45-1.18-1.11-1.5-1.11-1.5-.91-.64.07-.63.07-.63 1 .07 1.53 1.05 1.53 1.05.9 1.57 2.35 1.12 2.92.86.09-.66.35-1.12.63-1.38-2.22-.26-4.56-1.14-4.56-5.06 0-1.12.39-2.03 1.03-2.75-.1-.26-.45-1.3.1-2.71 0 0 .84-.27 2.75 1.05A9.36 9.36 0 0 1 12 6.94c.85 0 1.71.12 2.51.35 1.91-1.32 2.75-1.05 2.75-1.05.55 1.41.2 2.45.1 2.71.64.72 1.03 1.63 1.03 2.75 0 3.93-2.34 4.8-4.57 5.05.36.32.68.94.68 1.9 0 1.37-.01 2.48-.01 2.82 0 .27.18.6.69.49A10.22 10.22 0 0 0 22 12.23C22 6.58 17.52 2 12 2z" />
          </svg>
          <span>GitHub</span>
        </a>
      </footer>
    </section>
  </main>
</template>

<style scoped>
@property --pull { syntax: '<length>'; inherits: true; initial-value: 0px; }

.split-login {
  --sl-font: -apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "Segoe UI", Roboto, sans-serif;
  --sl-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
  --sl-stage: #14161e; --sl-stage-deep: #0b0c12; --sl-stage-glow: rgba(226, 232, 240, .09);
  --sl-led-o: .48; --sl-led-glow: 4px;
  --sl-pane: #ffffff; --sl-fg1: #16181d; --sl-fg3: #838b96; --sl-fg4: #a5adb8;
  --sl-input: #eff0f2; --sl-input-hover: #e8eaee; --sl-input-focus: #ffffff; --sl-input-edge: #14161e; --sl-ring: rgba(20, 22, 30, .10);
  --sl-btn: #1c1d22; --sl-btn-hover: #0c0d10; --sl-btn-fg: #ffffff;
  --sl-accent: #3b4252; --sl-danger: #dc2626; --sl-danger-bg: rgba(220, 38, 38, .08); --sl-ok: #16a34a;
  --sl-lamp-metal: #76736d; --sl-shade-a: #ece9e5; --sl-shade-b: #dcd8d3;
  --sl-bulb: #ffcd38; --sl-bulb-glow: 0 0 10px 3px rgba(255, 200, 60, .55);
  --sl-glow-on: 1; --sl-bead: #17191b; --sl-lamp-drop: rgba(20, 30, 40, .2);
  min-height: 100vh; min-height: 100dvh;
  display: grid; grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr);
  background: var(--sl-pane); color: var(--sl-fg1);
  font-family: var(--sl-font);
}
:global(html[data-theme="dark"]) .split-login {
  --sl-stage: #0f1117; --sl-stage-deep: #08090e; --sl-stage-glow: rgba(226, 232, 240, .08);
  --sl-led-o: .75; --sl-led-glow: 6px;
  --sl-pane: #16191c; --sl-fg1: #eef1f4; --sl-fg3: #7f8892; --sl-fg4: #5a636d;
  --sl-input: #21262b; --sl-input-hover: #262c32; --sl-input-focus: #1c2024; --sl-input-edge: #8fc3de; --sl-ring: rgba(143, 195, 222, .22);
  --sl-btn: #eef1f4; --sl-btn-hover: #ffffff; --sl-btn-fg: #14181c;
  --sl-accent: #8fc3de; --sl-danger: #ff645a; --sl-danger-bg: rgba(255, 100, 90, .12); --sl-ok: #4ade80;
  --sl-lamp-metal: #5b646c; --sl-shade-a: #3a4046; --sl-shade-b: #2b3035;
  --sl-bulb: #484d53; --sl-bulb-glow: inset 0 1px 2px rgba(0, 0, 0, .45);
  --sl-glow-on: 0; --sl-bead: #c9d0d6; --sl-lamp-drop: rgba(0, 0, 0, .45);
}

/* ── Pendant lamp ── */
.sl-lamp {
  --w: 44px; --h: 21px; --wire: 11px; --b: 14px; --cx: 13px; --len: 44px; --bead-w: 10px; --bead-h: 22px;
  position: fixed; top: env(safe-area-inset-top, 0px); right: 32px; z-index: 60;
  width: var(--w); height: calc(var(--wire) + var(--h)); pointer-events: none; transform-origin: 50% 0;
}
.sl-lamp.sway { animation: sl-lamp-sway 1.4s cubic-bezier(.3, .2, .3, 1); }
@keyframes sl-lamp-sway { 20% { transform: rotate(-2.5deg); } 45% { transform: rotate(1.6deg); } 70% { transform: rotate(-.8deg); } }
.sl-lamp-glow {
  position: absolute; left: 50%; top: calc(var(--wire) + var(--h) - var(--b) * 1.4);
  width: calc(var(--w) * 5); height: calc(var(--w) * 4.5); transform: translateX(-50%);
  background: radial-gradient(ellipse 46% 52% at 50% 28%, rgba(255, 210, 90, .24), transparent 72%);
  opacity: var(--sl-glow-on); transition: opacity .4s;
}
.sl-lamp-wire { position: absolute; left: 50%; top: 0; width: 2px; height: var(--wire); margin-left: -1px; background: var(--sl-lamp-metal); }
.sl-lamp-bulb {
  position: absolute; left: 50%; top: calc(var(--wire) + var(--h) - var(--b) / 2);
  width: var(--b); height: var(--b); margin-left: calc(var(--b) / -2);
  border-radius: 50%; background: var(--sl-bulb); box-shadow: var(--sl-bulb-glow);
  transition: background-color .35s, box-shadow .35s;
}
.sl-lamp-shade {
  position: absolute; left: 0; top: var(--wire); width: 100%; height: var(--h);
  border-radius: 50% 50% 5px 5px / 100% 100% 5px 5px;
  background: linear-gradient(180deg, var(--sl-shade-a), var(--sl-shade-b));
  box-shadow: inset 0 -2px 0 rgba(0, 0, 0, .06), 0 2px 4px var(--sl-lamp-drop);
}
.sl-lamp-shade::before {
  content: ''; position: absolute; left: 50%; top: -3px; width: 8px; height: 5px;
  margin-left: -4px; border-radius: 2px 2px 0 0; background: var(--sl-lamp-metal);
}
.sl-cord {
  position: absolute; left: calc(50% + var(--cx) - 12px); top: calc(var(--wire) + var(--h) - 3px);
  width: 24px; height: calc(var(--len) + var(--pull) + var(--bead-h) + 4px);
  padding: 0; border: 0; background: none; pointer-events: auto; cursor: grab;
  touch-action: none; -webkit-tap-highlight-color: transparent; transform-origin: 50% 0;
  transition: --pull .7s cubic-bezier(.3, 1.9, .45, .8);
}
.sl-cord.held { cursor: grabbing; transition: none; }
.sl-cord-line { position: absolute; left: 50%; top: 0; width: 2px; height: calc(var(--len) + var(--pull)); margin-left: -1px; border-radius: 1px; background: var(--sl-lamp-metal); }
.sl-cord-bead {
  position: absolute; left: 50%; top: calc(var(--len) + var(--pull) - 1px);
  width: var(--bead-w); height: var(--bead-h); margin-left: calc(var(--bead-w) / -2);
  border-radius: 999px; background: var(--sl-bead);
  box-shadow: 0 2px 4px var(--sl-lamp-drop), inset 0 1px 0 rgba(255, 255, 255, .18);
  transition: transform .2s;
}
.sl-cord:hover .sl-cord-bead, .sl-cord.held .sl-cord-bead { transform: scale(1.08); }
.sl-cord:focus-visible { outline: none; }
.sl-cord:focus-visible .sl-cord-bead { outline: 2px solid var(--sl-accent); outline-offset: 3px; }
.sl-cord.swing { animation: sl-cord-swing 1.1s cubic-bezier(.3, .2, .3, 1); }
@keyframes sl-cord-swing { 15% { transform: rotate(5deg); } 35% { transform: rotate(-3.5deg); } 55% { transform: rotate(2deg); } 75% { transform: rotate(-1deg); } }

/* ── Left dark stage + Cinema Filmstrip ── */
.sl-stage {
  position: relative; overflow: hidden; display: flex; align-items: center; justify-content: center;
  padding: 40px 28px; user-select: none;
  background: radial-gradient(ellipse 52% 48% at 50% 48%, var(--sl-stage-glow), transparent 72%),
              radial-gradient(ellipse 100% 100% at 50% 100%, var(--sl-stage-deep), var(--sl-stage) 68%);
}
.sl-film-wall {
  position: absolute; inset: 0; pointer-events: none; overflow: hidden;
  display: flex; justify-content: center; gap: 16px;
  -webkit-mask: radial-gradient(ellipse 78% 74% at 50% 48%, #000 18%, transparent 88%);
  mask: radial-gradient(ellipse 78% 74% at 50% 48%, #000 18%, transparent 88%);
}
.sl-film-strip {
  flex: none; width: 126px; display: flex; flex-direction: column; gap: 6px; padding: 6px 13px;
  background:
    repeating-linear-gradient(180deg, rgba(255,255,255,.045) 0 5px, transparent 5px 12px) left 4px top 0 / 4px 100% no-repeat,
    repeating-linear-gradient(180deg, rgba(255,255,255,.045) 0 5px, transparent 5px 12px) right 4px top 0 / 4px 100% no-repeat,
    rgba(255,255,255,.014);
}
.sl-film-frame {
  position: relative; flex: none; height: 54px; border-radius: 3px;
  background: rgba(255, 255, 255, .026);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, .028);
}
.sl-film-frame.dim { opacity: .45; }
.sl-film-frame.lit { background: rgba(255, 255, 255, .042); }
.sl-film-play {
  position: absolute; left: 50%; top: 50%; width: 0; height: 0; transform: translate(-40%, -50%);
  border-top: 4px solid transparent; border-bottom: 4px solid transparent;
  border-left: 7px solid rgba(255, 255, 255, .09);
}
.sl-film-dot {
  position: absolute; right: 7px; bottom: 7px; width: 3.5px; height: 3.5px; border-radius: 50%;
  opacity: var(--sl-led-o);
}
.sl-led-g { background: #3ee07f; box-shadow: 0 0 var(--sl-led-glow) #3ee07f; }
.sl-led-b { background: #49b4ff; box-shadow: 0 0 var(--sl-led-glow) #49b4ff; }
.sl-led-a { background: #ffb547; box-shadow: 0 0 var(--sl-led-glow) #ffb547; }
.sl-film-dot.blink { animation: sl-blink var(--d) steps(2, jump-none) var(--o) infinite; }
@keyframes sl-blink { 0%, 60% { opacity: var(--sl-led-o); } 61%, 100% { opacity: calc(var(--sl-led-o) * .15); } }

/* ── C1 Relay Core hero ── */
.sl-hero {
  position: relative; z-index: 2; width: min(250px, 58%); aspect-ratio: 1 / 1;
  display: flex; align-items: center; justify-content: center;
}
.sl-hero svg { width: 100%; height: 100%; overflow: visible; }
.sl-aura { transform-origin: 130px 128px; animation: sl-aura 3.6s ease-in-out infinite; }
@keyframes sl-aura { 0%, 100% { transform: scale(1); opacity: .72; } 50% { transform: scale(1.06); opacity: 1; } }
.sl-mote { animation: sl-mote var(--md, 5.5s) ease-in-out infinite alternate; animation-delay: var(--mo, 0s); }
@keyframes sl-mote { from { transform: translateY(0); opacity: .26; } to { transform: translateY(-6px); opacity: .52; } }
.sl-scan-ring { transform-origin: 130px 128px; stroke-dasharray: 76 300; opacity: 0; transition: opacity .22s ease; }
.sl-stage[data-state="scan"] .sl-scan-ring { opacity: 1; animation: sl-spin .95s linear infinite; }
@keyframes sl-spin { to { transform: rotate(360deg); } }
.sl-spin-med { transform-origin: 130px 128px; animation: sl-spin 12s linear infinite; }
.sl-spin-rev { transform-origin: 130px 128px; animation: sl-spin 22s linear infinite reverse; }
.sl-stage[data-state="scan"] .sl-spin-med { animation-duration: 1.1s; }
.sl-stage[data-state="scan"] .sl-spin-rev { animation-duration: 1.5s; }
.sl-hero-float { transform-origin: 130px 128px; animation: sl-float 5.2s ease-in-out infinite; }
@keyframes sl-float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-4px); } }
.sl-stage[data-state="err"] .sl-hero-shake { animation: sl-err-shake .4s cubic-bezier(.36, .07, .19, .97); }
@keyframes sl-err-shake { 15%, 85% { transform: translateX(-3px); } 30%, 70% { transform: translateX(6px); } 45%, 55% { transform: translateX(-6px); } }
.sl-stage[data-state="ok"] .sl-hero-pop { animation: sl-ok-pop .5s cubic-bezier(.25, 1.5, .45, 1); transform-origin: 130px 128px; }
@keyframes sl-ok-pop { 40% { transform: scale(1.07); } }
.sl-sparkle { opacity: 0; transform-box: fill-box; transform-origin: center; }
.sl-stage[data-state="ok"] .sl-sparkle { animation: sl-sparkle .75s cubic-bezier(.2, 1.4, .4, 1) forwards; animation-delay: var(--sd, 0ms); }
@keyframes sl-sparkle { 0% { opacity: 0; transform: scale(0) translateY(8px); } 45% { opacity: 1; transform: scale(1.15) translateY(-6px); } 100% { opacity: 0; transform: scale(.7) translateY(-18px); } }

/* ── Right form pane ── */
.sl-pane {
  position: relative; background: var(--sl-pane); display: flex; flex-direction: column; align-items: center;
  padding: 48px 32px calc(24px + env(safe-area-inset-bottom));
  transition: background .25s ease, color .25s ease;
}
.sl-box { width: 100%; max-width: 344px; margin: auto 0; display: flex; flex-direction: column; }
.sl-wordmark-row { display: flex; align-items: center; gap: 11px; margin-bottom: 42px; color: var(--sl-fg1); }
.sl-brand-icon { width: 28px; height: 28px; flex: none; display: block; color: var(--sl-fg1); }
.sl-wordmark-text {
  font-size: 16.5px; font-weight: 600; letter-spacing: .24em; text-transform: uppercase;
  line-height: 1; color: var(--sl-fg1); user-select: none;
}
.sl-heading { font-size: 21px; font-weight: 700; letter-spacing: -.015em; color: var(--sl-fg1); margin: 0 0 6px; }
.sl-sub { position: relative; height: 22px; font-size: 13.5px; line-height: 22px; color: var(--sl-fg3); margin: 0 0 26px; overflow: hidden; }
.sl-sub-line {
  display: block; will-change: transform, opacity, filter;
  transition: transform .42s cubic-bezier(.22, 1, .36, 1), opacity .36s ease, filter .36s ease;
}
.sl-sub-line.is-out { opacity: 0; transform: translateY(-7px); filter: blur(2px); }
.sl-sub-line.is-enter { opacity: 0; transform: translateY(8px); filter: blur(2px); transition: none; }

.sl-form { display: flex; flex-direction: column; gap: 10px; }
.sl-field { position: relative; }
.sl-input {
  width: 100%; height: 48px; margin: 0; border: 1.5px solid transparent; border-radius: 9px;
  background: var(--sl-input); color: var(--sl-fg1); font-family: var(--sl-font); font-size: 15px;
  padding: 0 15px; outline: none; box-sizing: border-box;
  transition: background .18s ease, border-color .18s ease, box-shadow .18s ease;
}
.sl-input.has-action { padding-right: 64px; }
.sl-input.is-mono { font-family: var(--sl-mono); letter-spacing: .24em; text-align: center; font-size: 17px; }
.sl-input.is-mono::placeholder { font-family: var(--sl-font); letter-spacing: normal; font-size: 14px; }
.sl-input::placeholder { color: var(--sl-fg3); }
.sl-input:hover:not(:focus) { background: var(--sl-input-hover); }
.sl-input:focus { background: var(--sl-input-focus); border-color: var(--sl-input-edge); box-shadow: 0 0 0 3px var(--sl-ring); }
.sl-input[aria-invalid="true"] { border-color: var(--sl-danger); box-shadow: 0 0 0 3px var(--sl-danger-bg); }

.sl-show {
  position: absolute; top: 50%; right: 8px; transform: translateY(-50%);
  border: 0; background: transparent; color: var(--sl-fg3);
  font-family: var(--sl-font); font-size: 13px; font-weight: 500;
  padding: 6px 10px; border-radius: 6px; cursor: pointer;
  transition: color .15s, background .15s;
}
.sl-show:hover { color: var(--sl-fg1); background: rgba(128, 128, 128, .09); }
.sl-show:focus-visible { outline: 2px solid var(--sl-accent); outline-offset: 1px; }

.sl-totp-back {
  margin-top: -2px; align-self: flex-start; border: 0; background: none; padding: 2px 0;
  color: var(--sl-fg3); font-family: var(--sl-font); font-size: 12.5px; cursor: pointer;
}
.sl-totp-back:hover { color: var(--sl-fg1); text-decoration: underline; }

.sl-submit-row { margin-top: 2px; height: 48px; display: flex; align-items: center; justify-content: center; }
.sl-submit {
  position: relative; width: 100%; height: 48px; border: 0; border-radius: 9px;
  background: var(--sl-btn); color: var(--sl-btn-fg); font-family: var(--sl-font);
  font-size: 15px; font-weight: 600; letter-spacing: .08em; cursor: pointer; overflow: hidden;
  display: inline-flex; align-items: center; justify-content: center;
  transition: background-color .18s ease, transform .14s ease;
}
.sl-submit::before {
  content: ""; position: absolute; inset: -40% -20%; pointer-events: none;
  transform: translateX(-120%); transition: none;
  background: linear-gradient(115deg, transparent 35%, color-mix(in srgb, var(--sl-btn-fg) 13%, transparent) 47%, color-mix(in srgb, var(--sl-btn-fg) 20%, transparent) 51%, transparent 64%);
}
.sl-submit:hover:not(:disabled)::before { transform: translateX(120%); transition: transform 1.25s cubic-bezier(.25, .46, .45, .94); }
.sl-submit:hover:not(:disabled) { background: var(--sl-btn-hover); }
.sl-submit:active:not(:disabled) { transform: scale(.985); }
.sl-submit:disabled { cursor: wait; }
.sl-submit:focus-visible { outline: 2px solid var(--sl-accent); outline-offset: 2px; }

.sl-btn-txt, .sl-btn-done {
  position: absolute; inset: 0; display: flex; align-items: center; justify-content: center;
  gap: 7px; white-space: nowrap; will-change: transform, opacity;
}
.sl-btn-done { color: #fff; opacity: 0; }
.sl-btn-done svg { width: 18px; height: 18px; fill: none; stroke: currentColor; stroke-width: 2.6; stroke-linecap: round; stroke-linejoin: round; }
.sl-btn-spin {
  position: absolute; left: 50%; top: 50%; width: 22px; height: 22px; margin: -11px 0 0 -11px;
  border-radius: 50%; opacity: 0; will-change: transform, opacity;
  background: conic-gradient(from 0deg, transparent 0 12%, var(--sl-btn-fg) 86%, transparent 86%);
  -webkit-mask: radial-gradient(circle closest-side, transparent 67%, #000 72%);
  mask: radial-gradient(circle closest-side, transparent 67%, #000 72%);
}

.sl-notice { margin-top: 6px; font-size: 13px; color: var(--sl-ok); }
.sl-error { min-height: 22px; margin-top: 8px; font-size: 13px; color: var(--sl-danger); display: flex; align-items: center; }
.sl-error:empty { visibility: hidden; }

.sl-footer { margin-top: 28px; display: flex; align-items: center; justify-content: center; }
.sl-gh {
  display: inline-flex; align-items: center; gap: 7px; padding: 6px 12px; border-radius: 999px;
  font-size: 12px; color: var(--sl-fg4); text-decoration: none;
  transition: color .18s ease, background .18s ease;
}
.sl-gh:hover, .sl-gh:focus-visible {
  color: var(--sl-fg1); background: color-mix(in oklab, var(--sl-fg1) 6%, transparent); outline: none;
}
.sl-gh svg { width: 15px; height: 15px; fill: currentColor; flex: none; }

@media (max-width: 860px) {
  .split-login { grid-template-columns: 1fr; grid-template-rows: minmax(220px, 34vh) 1fr; transition: grid-template-rows .32s cubic-bezier(.22, 1, .36, 1); }
  .sl-stage { padding: 24px 16px; }
  .sl-hero { width: min(168px, 44vw); }
  .sl-pane { padding: 34px 24px calc(22px + env(safe-area-inset-bottom)); }
  .sl-box { margin: 0 0 auto; }
  .sl-wordmark-row { margin-bottom: 24px; }
  .split-login.kb-open { grid-template-rows: 140px 1fr; }
  .split-login.kb-open .sl-wordmark-row { margin-bottom: 14px; }
  .split-login.kb-open .sl-stage { padding: 10px 16px; }
  .split-login.kb-open .sl-hero { width: 118px; }
  .split-login.kb-open .sl-pane { padding-top: 20px; }
  .split-login.kb-open .sl-sub { height: 0; margin-bottom: 12px; opacity: 0; }
}
@media (max-width: 560px) {
  .sl-lamp { --w: 28px; --h: 14px; --wire: 6px; --b: 10px; --cx: 9px; --len: 38px; --bead-w: 8px; --bead-h: 17px; right: 28px; }
}
@media (prefers-reduced-motion: reduce) {
  .sl-film-dot.blink, .sl-aura, .sl-mote, .sl-scan-ring, .sl-spin-med, .sl-spin-rev, .sl-hero-float { animation: none; }
  .sl-sub-line, .sl-submit::before { transition: none; }
  .sl-cord, .sl-cord-bead, .sl-lamp-bulb, .sl-lamp-glow { transition: none; }
  .sl-cord.swing, .sl-lamp.sway { animation: none; }
}
</style>
