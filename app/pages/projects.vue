<template>
  <div class="page-projects-root" data-theme="light">
    <!-- ================================================================= -->
    <!-- 1. HERO SECTION (Untouched - Aligned with Experience & About)      -->
    <!-- ================================================================= -->
    <section class="projects-hero-section">
      <div class="container hero-container">
        <!-- Eyebrow matching Experience and other pages -->
        <div class="header-eyebrow blur-load">// 03 &bull; SYSTEMS ARCHITECTURE &amp; SELECTED WORKS</div>

        <!-- Signature Title Large with Playfair Display Italic and Pink/Blue Gradient Accent -->
        <h1 class="title-large blur-load delay-100">
          Architecting <span class="italic-serif">high-value</span> data ecosystems &amp; <span
            class="gradient-text italic-serif">systems</span>.
        </h1>

        <!-- Header Badge Row matching other pages -->
        <div class="header-badge-row blur-load delay-200">
          <span class="pill-badge">Projects &amp; Systems</span>
          <span class="projects-metrics-tag">5 Production &amp; Research Initiatives &bull; FinOps, Geospatial &amp;
            Quant</span>
        </div>

        <!-- Narrative Description -->
        <p class="hero-description blur-load delay-300">
          A curated portfolio of production-grade analytical engines, enterprise FinOps architectures, geospatial
          satellite intelligence, and architectural journals bridging commercial strategy with technical execution.
        </p>

        <!-- Capability Pillars Row -->
        <div class="hero-stats-row blur-load delay-400">
          <div class="stat-item">
            <span class="stat-number gradient-text">05</span>
            <span class="stat-label">Featured Works</span>
          </div>
          <div class="stat-divider" aria-hidden="true"></div>
          <div class="stat-item">
            <span class="stat-number">FinOps &amp; TBM</span>
            <span class="stat-label">Knowledge Graphs</span>
          </div>
          <div class="stat-divider" aria-hidden="true"></div>
          <div class="stat-item">
            <span class="stat-number">Geospatial AI</span>
            <span class="stat-label">Remote Sensing</span>
          </div>
          <div class="stat-divider" aria-hidden="true"></div>
          <div class="stat-item">
            <span class="stat-number">Quant Analytics</span>
            <span class="stat-label">Market Intelligence</span>
          </div>
        </div>

        <!-- Kinetic Jump to Showcase Cue -->
        <div class="hero-action-row blur-load delay-500">
          <button type="button" class="scroll-down-btn" @click="scrollToShowcase">
            <span>EXPLORE SELECTED WORK</span>
            <span class="scroll-arrow">&darr;</span>
          </button>
        </div>
      </div>
    </section>

    <!-- ================================================================= -->
    <!-- 2. SELECTED PROJECTS SECTION: EDITORIAL OVERLAY ON WHITE BG       -->
    <!-- ================================================================= -->
    <section id="showcase-section" class="showcase-pin-section" ref="pinContainerRef" :style="pinContainerStyle">
      <!-- Viewport that pins at top: 0 while scrolling horizontally -->
      <div class="showcase-sticky-viewport">
        <div class="showcase-track-container" ref="trackContainerRef" :class="{ 'is-dragging': isDragging }"
          @mousedown="onTrackMouseDown" @scroll.passive="onTrackScroll">
          <!-- The Horizontal Flow: Intro Header + 6 Editorial Overlay Cards + Collaboration Card -->
          <div class="projects-track" ref="trackRef" :style="trackTransformStyle">
            <!-- 0. INTRO CARD (Dynamic in the track, scrolls away naturally) -->
            <div class="track-item showcase-intro-card" ref="introCardRef">
              <div class="intro-card-inner">
                <div class="sidebar-badge">
                  <span class="badge-dot"></span>
                  <span>SELECTED WORKS</span>
                </div>

                <div class="heading-group">
                  <h2 class="showcase-heading">
                    <span class="heading-line">Selected <span class="italic-serif">work</span></span>
                    <span class="heading-line">&amp; <span
                        class="gradient-text italic-serif">explorations</span>.</span>
                  </h2>
                </div>

                <p class="intro-narrative">
                  Proprietary platforms, cloud financial architectures, geospatial analytics, and intelligence tooling
                  engineered for quantitative clarity.
                </p>

                <!-- Systems Index Button (Opens Comprehensive Modal Sheet) -->
                <button type="button" class="view-all-link" @click="isModalOpen = true"
                  aria-label="View all projects in detail">
                  <span class="view-all-text">SYSTEMS INDEX</span>
                  <span class="arrow-glyph" aria-hidden="true">&rarr;</span>
                  <div class="link-line" aria-hidden="true"></div>
                </button>

                <div class="intro-scroll-hint">
                  <span class="hint-arrow">&rarr;</span>
                  <span>Scroll or drag horizontally</span>
                </div>
              </div>
            </div>

            <!-- 1 to 6. EDITORIAL OVERLAY PROJECT CARDS -->
            <article v-for="(project, index) in projects" :key="project.id || index" class="track-item card-overlay"
              :class="{ 'is-active': index === currentCardIndex }" :ref="el => setCardRef(el, index)">
              <!-- Full Poster Canvas Frame -->
              <div class="overlay-poster-frame">
                <img :src="project.image" :alt="project.name" class="overlay-bg-img" loading="lazy" draggable="false"
                  @load="recalculateDimensions" />

                <!-- Atmospheric Scrim & Hairline Frame -->
                <div class="overlay-gradient-scrim" aria-hidden="true"></div>
                <div class="overlay-hairline" aria-hidden="true"></div>

                <!-- Floating Top Bar -->
                <div class="overlay-top-bar">
                  <div class="top-left-chip">
                    <span class="chip-num">0{{ index + 1 }}</span>
                    <span class="chip-cat">{{ project.category }}</span>
                  </div>
                  <div class="top-right-tag" v-if="project.bannerTag">
                    <span>{{ project.bannerTag }}</span>
                  </div>
                </div>

                <!-- Center Large Watermark Heading -->
                <div class="overlay-center-watermark">
                  <span class="watermark-text">{{ getOverlayTitle(project) }}</span>
                </div>

                <!-- Floating Frosted Glass Capsule at Bottom -->
                <div class="overlay-glass-capsule">
                  <div class="capsule-inner">
                    <div class="capsule-header">
                      <h3 class="capsule-title">
                        <a :href="project.url" target="_blank" rel="noopener noreferrer"
                          @click.capture="onCardClickCapture">
                          {{ project.name }}
                        </a>
                      </h3>
                      <a :href="project.url" target="_blank" rel="noopener noreferrer" class="capsule-arrow-btn"
                        aria-label="Open project" @click.capture="onCardClickCapture">
                        &nearr;
                      </a>
                    </div>

                    <p class="capsule-tagline italic-serif" v-if="project.tagline">
                      {{ project.tagline }}
                    </p>

                    <p class="capsule-desc">
                      {{ project.description }}
                    </p>

                    <!-- Bottom Metadata Strip -->
                    <div class="capsule-footer">
                      <div class="capsule-tags" v-if="project.highlights?.length">
                        <span v-for="tag in project.highlights.slice(0, 3)" :key="tag" class="c-tag">
                          {{ tag }}
                        </span>
                      </div>

                      <button type="button" class="capsule-specs-link" @click="openProjectModal(project)">
                        Full Blueprint &rarr;
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </article>

            <!-- 7. COLLABORATION CARD ("Beyond the Project" with intentional hold) -->
            <article class="track-item next-card" :ref="el => setCardRef(el, projects.length)"
              :class="{ 'is-active': currentCardIndex === projects.length }">
              <div class="next-card-inner">
                <span class="next-pill gradient-text">COLLABORATION</span>
                <h3 class="next-title">
                  Let's engineer something <span class="gradient-text italic-serif">exceptional</span>.
                </h3>
                <p class="next-desc">
                  Have an enterprise data initiative, cloud financial architecture, or high-impact engineering challenge
                  in mind?
                </p>
                <div class="next-actions">
                  <NuxtLink to="/contact" class="next-btn primary-btn">
                    Get in Touch &rarr;
                  </NuxtLink>
                  <NuxtLink to="/experience" class="next-btn secondary-btn">
                    View Experience &nearr;
                  </NuxtLink>
                </div>
              </div>
            </article>
          </div>
        </div>

        <!-- Floating HUD Control Bar (Styled for Clean White Background) -->
        <nav class="showcase-floating-hud" aria-label="Projects slider controls">
          <!-- Arrow buttons -->
          <div class="hud-arrows">
            <button type="button" class="hud-arrow-btn" :disabled="currentCardIndex === 0" @click="scrollPrev"
              aria-label="Previous project">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"
                stroke-linejoin="round">
                <line x1="19" y1="12" x2="5" y2="12"></line>
                <polyline points="12 19 5 12 12 5"></polyline>
              </svg>
            </button>
            <button type="button" class="hud-arrow-btn" :disabled="currentCardIndex >= totalCardsCount - 1"
              @click="scrollNext" aria-label="Next project">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"
                stroke-linejoin="round">
                <line x1="5" y1="12" x2="19" y2="12"></line>
                <polyline points="12 5 19 12 12 19"></polyline>
              </svg>
            </button>
          </div>

          <!-- Counter Badge -->
          <div class="hud-counter">
            <span class="hud-current">{{ String(currentCardIndex + 1).padStart(2, '0') }}</span>
            <span class="hud-divider">/</span>
            <span class="hud-total">{{ String(totalCardsCount).padStart(2, '0') }}</span>
          </div>

          <!-- Clickable Progress Track & Dots -->
          <div class="hud-dots" role="tablist" aria-label="Jump to project">
            <button v-for="(_, dotIdx) in totalCardsCount" :key="dotIdx" type="button" role="tab"
              :aria-selected="dotIdx === currentCardIndex"
              :aria-label="dotIdx < projects.length ? `Go to ${projects[dotIdx]?.name}` : 'Go to collaboration card'"
              class="hud-dot-btn" :class="{ 'is-active': dotIdx === currentCardIndex }" @click="goToCard(dotIdx)">
              <span class="hud-dot-inner"></span>
            </button>
          </div>

          <!-- Progress Bar Fill -->
          <div class="hud-progress-track" aria-hidden="true">
            <div class="hud-progress-fill" :style="{ width: `${scrollProgress * 100}%` }"></div>
          </div>

          <!-- Open Modal Overview Link -->
          <button type="button" class="hud-index-btn" @click="isModalOpen = true"
            aria-label="Open comprehensive projects index modal">
            <span>INDEX</span>
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M15 3h6v6M9 21H3v-6M21 3l-7 7M3 21l7-7" />
            </svg>
          </button>
        </nav>
      </div>
    </section>

    <!-- ================================================================= -->
    <!-- 3. COMPREHENSIVE OVERVIEW MODAL SHEET                             -->
    <!-- ================================================================= -->
    <Teleport to="body">
      <div v-if="isModalOpen" class="overview-modal-backdrop" @click.self="isModalOpen = false" role="dialog"
        aria-modal="true" aria-labelledby="modal-catalog-title">
        <div class="overview-modal-sheet" data-theme="dark">
          <div class="modal-sheet-header">
            <div>
              <span class="modal-eyebrow gradient-text">// 03 &bull; SYSTEMS REGISTRY &amp; SPECIFICATIONS</span>
              <h2 id="modal-catalog-title" class="modal-heading">
                All Initiatives &amp; Architecture Blueprints
              </h2>
            </div>
            <button type="button" class="modal-close-btn" @click="isModalOpen = false" aria-label="Close modal sheet">
              &times;
            </button>
          </div>

          <div class="modal-grid">
            <article v-for="(project, index) in projects" :key="project.id || index" class="modal-project-card"
              :style="{ '--card-idx': index }">
              <div class="modal-card-top">
                <span class="modal-num">0{{ index + 1 }}</span>
                <span class="modal-category">{{ project.category }}</span>
              </div>
              <h3 class="modal-card-title">{{ project.name }}</h3>
              <p class="modal-card-tagline italic-serif" v-if="project.tagline">{{ project.tagline }}</p>

              <!-- Specs Pills in Modal -->
              <div class="modal-specs-list">
                <div v-for="(spec, sIdx) in getProjectSpecs(project.id)" :key="sIdx" class="modal-spec-chip">
                  <span class="k">{{ spec.label }}:</span>
                  <span class="v">{{ spec.value }}</span>
                </div>
              </div>

              <p class="modal-card-desc">{{ project.description }}</p>

              <div class="modal-card-highlights" v-if="project.highlights?.length">
                <span v-for="tag in project.highlights" :key="tag" class="modal-tag">{{ tag }}</span>
              </div>

              <div class="modal-card-links">
                <a :href="project.url" target="_blank" rel="noopener noreferrer" class="modal-action-btn primary">
                  Launch Live Repo / Site &rarr;
                </a>
                <a v-if="project.githubUrl && project.githubUrl !== project.url" :href="project.githubUrl"
                  target="_blank" rel="noopener noreferrer" class="modal-action-btn secondary">
                  GitHub Code &nearr;
                </a>
              </div>
            </article>
          </div>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useResume, type Project } from '~/composables/useResume'

const { resume } = useResume()
const route = useRoute()
const router = useRouter()

// Automatically strip any legacy query parameters (e.g. ?mock=overlay) from the browser URL
if (typeof window !== 'undefined' && window.location.search.includes('mock=')) {
  const cleanUrl = window.location.pathname + window.location.search.replace(/([?&])mock=[^&]+(&|$)/, '$1').replace(/[?&]$/, '') + window.location.hash
  window.history.replaceState({}, '', cleanUrl)
}

// 1. Projects Data
const projects = computed<Project[]>(() => resume.value?.projects || [])
const totalCardsCount = computed(() => projects.value.length + 1) // +1 for Collaboration Card

// 2. Specifications per Project
interface SpecItem {
  label: string
  value: string
}

const specsDictionary: Record<string, SpecItem[]> = {
  'tvi': [
    { label: 'Core Topology', value: 'Relational Knowledge Graph' },
    { label: 'Engine Architecture', value: 'Local-First DuckDB' },
    { label: 'Domain Realization', value: 'Unit Economics & TBM' }
  ],
  'iti-h': [
    { label: 'Satellite Telemetry', value: 'Sentinel-2 & Landsat 8' },
    { label: 'Spectral Analytics', value: 'NDVI Canopy & Soil Moisture' },
    { label: 'Simulation Models', value: 'Yield Forecasting AI' }
  ],
  'madaatih': [
    { label: 'Edge Architecture', value: 'Nuxt 3 & Supabase' },
    { label: 'Typographic Engine', value: 'Baseline Rhythm & Markdown' },
    { label: 'Knowledge Graph', value: 'Bi-directional Concept Mesh' }
  ],
  'index-study': [
    { label: 'Benchmark Coverage', value: '18 Macro Equity Indices' },
    { label: 'Visualization Engine', value: 'High-FPS Apache ECharts' },
    { label: 'Crisis Stress Lab', value: '2008 GFC & 2020 Shocks' }
  ],
  'vedanam': [
    { label: 'Curation Domain', value: 'Sacred Temple Geometry' },
    { label: 'Geospatial Mapping', value: 'Pilgrimage & Sanctuary Routes' },
    { label: 'Cultural Heritage', value: 'Endangered Artisanal Guilds' }
  ]
}

const getProjectSpecs = (id?: string): SpecItem[] => {
  if (!id) return []
  return specsDictionary[id] || [
    { label: 'Architecture', value: 'Enterprise Engineering' },
    { label: 'Execution', value: 'Full-Stack Analytical' },
    { label: 'Impact', value: 'Commercial Strategy' }
  ]
}

const getOverlayTitle = (project: Project): string => {
  if (project.id === 'tvi') return 'Value Realization.'
  if (project.id === 'iti-h') return 'Satellite Telemetry.'
  if (project.id === 'madaatih') return 'Digital Garden.'
  if (project.id === 'index-study') return 'Macro Indices.'
  if (project.id === 'vedanam') return 'Sacred Sanctums.'
  return project.shortName || project.name
}

// 3. Modal Drawer State
const isModalOpen = ref(false)

const openProjectModal = (project: Project) => {
  isModalOpen.value = true
}

// 4. Scrollytelling & Horizontal Physics Engine
const pinContainerRef = ref<HTMLElement | null>(null)
const trackContainerRef = ref<HTMLElement | null>(null)
const trackRef = ref<HTMLElement | null>(null)
const introCardRef = ref<HTMLElement | null>(null)
const cardRefs = ref<HTMLElement[]>([])

const setCardRef = (el: any, index: number) => {
  if (el) cardRefs.value[index] = el
}

const maxScrollX = ref(0)
const targetX = ref(0)
const currentX = ref(0)
const currentCardIndex = ref(0)
const scrollProgress = ref(0)
const pinContainerHeight = ref(4200)

let rafId: number | null = null
let resizeObserver: ResizeObserver | null = null

const pinContainerStyle = computed(() => ({
  height: `${pinContainerHeight.value}px`
}))

const trackTransformStyle = computed(() => ({
  transform: `translate3d(-${currentX.value}px, 0, 0)`
}))

// Physics & Tuning Constants
const SPEED_FACTOR = 2.1

const getScrollBuffers = () => {
  const windowHeight = typeof window !== 'undefined' ? window.innerHeight : 900
  const startWaitBuffer = Math.min(180, windowHeight * 0.22)
  const endWaitBuffer = Math.min(260, windowHeight * 0.32)
  const activeScrollDistance = maxScrollX.value > 0 ? maxScrollX.value / SPEED_FACTOR : windowHeight * 2
  return { startWaitBuffer, endWaitBuffer, activeScrollDistance, windowHeight }
}

// Smooth rAF Lerp Loop (Crisp & responsive scrub)
const startAnimationLoop = () => {
  const loop = () => {
    const diff = targetX.value - currentX.value
    if (Math.abs(diff) > 0.2) {
      currentX.value += diff * 0.16
    } else {
      currentX.value = targetX.value
    }

    if (maxScrollX.value > 0) {
      scrollProgress.value = Math.min(1, Math.max(0, currentX.value / maxScrollX.value))
    }

    updateActiveCardIndex()
    rafId = requestAnimationFrame(loop)
  }
  rafId = requestAnimationFrame(loop)
}

const updateActiveCardIndex = () => {
  if (!cardRefs.value.length || !trackRef.value) return
  const viewportWidth = window.innerWidth
  const viewportCenter = viewportWidth * 0.52
  const maxSpan = viewportWidth * 0.75

  let closestIndex = 0
  let closestDist = Infinity

  cardRefs.value.forEach((cardEl, idx) => {
    if (!cardEl) return
    const rect = cardEl.getBoundingClientRect()
    const cardCenter = rect.left + rect.width * 0.5
    const dist = Math.abs(cardCenter - viewportCenter)
    if (dist < closestDist) {
      closestDist = dist
      closestIndex = idx
    }

    // Storytelling multi-plane parallax progress ratio (-1.0 to +1.0)
    const normalizedRatio = Math.max(-1, Math.min(1, (cardCenter - viewportCenter) / maxSpan))
    cardEl.style.setProperty('--card-progress', normalizedRatio.toFixed(3))
  })

  if (introCardRef.value) {
    const introRect = introCardRef.value.getBoundingClientRect()
    const introCenter = introRect.left + introRect.width * 0.5
    const normalizedIntro = Math.max(-1, Math.min(1, (introCenter - viewportCenter) / maxSpan))
    introCardRef.value.style.setProperty('--card-progress', normalizedIntro.toFixed(3))
  }

  currentCardIndex.value = closestIndex
}

const recalculateDimensions = () => {
  if (typeof window === 'undefined') return
  if (!trackRef.value || !pinContainerRef.value) return

  const trackWidth = trackRef.value.scrollWidth
  const windowWidth = window.innerWidth
  const windowHeight = window.innerHeight

  maxScrollX.value = Math.max(0, trackWidth - windowWidth + 120)

  const { startWaitBuffer, endWaitBuffer, activeScrollDistance } = getScrollBuffers()

  pinContainerHeight.value = Math.max(
    windowHeight * 1.5,
    startWaitBuffer + activeScrollDistance + endWaitBuffer + windowHeight
  )

  onWindowScroll()
}

// Vertical Window Scroll Listener that drives horizontal position
const onWindowScroll = () => {
  if (typeof window === 'undefined') return
  if (!pinContainerRef.value) return
  if (window.innerWidth < 1024) return // Mobile uses native touch scroll-snap

  const rect = pinContainerRef.value.getBoundingClientRect()
  const scrolled = -rect.top

  const { startWaitBuffer, activeScrollDistance } = getScrollBuffers()

  if (scrolled <= startWaitBuffer) {
    // Solid resting state upon entering section — prevents auto-scrolling past Intro
    targetX.value = 0
  } else if (scrolled >= startWaitBuffer + activeScrollDistance) {
    // Resting state at Collaboration block before unpinning
    targetX.value = maxScrollX.value
  } else {
    // Brisk, calibrated translation across cards
    const ratio = (scrolled - startWaitBuffer) / activeScrollDistance
    targetX.value = ratio * maxScrollX.value
  }
}

// Safety guard to ensure desktop container scrollLeft does not shift natively; sync index on mobile/tablet
const onTrackScroll = () => {
  if (!trackContainerRef.value) return
  if (typeof window !== 'undefined' && window.innerWidth >= 1024) {
    if (trackContainerRef.value.scrollLeft !== 0) {
      trackContainerRef.value.scrollLeft = 0
    }
    return
  }

  const container = trackContainerRef.value
  const center = container.scrollLeft + container.clientWidth * 0.5
  let closestIdx = 0
  let closestDist = Infinity
  cardRefs.value.forEach((cardEl, idx) => {
    if (!cardEl) return
    const cardCenter = cardEl.offsetLeft + cardEl.offsetWidth * 0.5
    const dist = Math.abs(cardCenter - center)
    if (dist < closestDist) {
      closestDist = dist
      closestIdx = idx
    }
  })
  currentCardIndex.value = closestIdx
  const maxNative = container.scrollWidth - container.clientWidth
  scrollProgress.value = maxNative > 0 ? Math.min(1, Math.max(0, container.scrollLeft / maxNative)) : 0
}

// Mouse Drag-to-Scroll support
const isDragging = ref(false)
let dragStartX = 0
let dragStartScroll = 0
let hasMovedSignificantly = false

const onTrackMouseDown = (e: MouseEvent) => {
  if (e.button !== 0) return
  isDragging.value = true
  dragStartX = e.clientX
  dragStartScroll = targetX.value
  hasMovedSignificantly = false

  window.addEventListener('mousemove', onTrackMouseMove)
  window.addEventListener('mouseup', onTrackMouseUp)
}

const onTrackMouseMove = (e: MouseEvent) => {
  if (!isDragging.value) return
  const dx = e.clientX - dragStartX
  if (Math.abs(dx) > 6) {
    hasMovedSignificantly = true
  }
  const newTarget = Math.max(0, Math.min(maxScrollX.value, dragStartScroll - dx))
  targetX.value = newTarget
  syncWindowScrollToTarget(newTarget)
}

const onTrackMouseUp = () => {
  isDragging.value = false
  window.removeEventListener('mousemove', onTrackMouseMove)
  window.removeEventListener('mouseup', onTrackMouseUp)
}

const onCardClickCapture = (e: MouseEvent) => {
  if (hasMovedSignificantly) {
    e.preventDefault()
    e.stopPropagation()
  }
}

const syncWindowScrollToTarget = (xTarget: number) => {
  if (!pinContainerRef.value || maxScrollX.value <= 0) return
  const rect = pinContainerRef.value.getBoundingClientRect()
  const pinTopAbsolute = window.scrollY + rect.top
  const { startWaitBuffer, activeScrollDistance } = getScrollBuffers()
  const ratio = Math.max(0, Math.min(1, xTarget / maxScrollX.value))
  const targetScrollY = pinTopAbsolute + startWaitBuffer + (ratio * activeScrollDistance)

  window.scrollTo({
    top: targetScrollY,
    behavior: 'auto'
  })
}

// Navigation Controls
const scrollPrev = () => {
  if (currentCardIndex.value > 0) {
    goToCard(currentCardIndex.value - 1)
  }
}

const scrollNext = () => {
  if (currentCardIndex.value < totalCardsCount.value - 1) {
    goToCard(currentCardIndex.value + 1)
  }
}

const goToCard = (index: number) => {
  const cardEl = cardRefs.value[index]
  if (!cardEl || !trackRef.value) return

  if (typeof window !== 'undefined' && window.innerWidth < 1024 && trackContainerRef.value) {
    cardEl.scrollIntoView({
      behavior: 'smooth',
      inline: 'center',
      block: 'nearest'
    })
    currentCardIndex.value = index
    return
  }

  const cardOffsetLeft = cardEl.offsetLeft
  const windowWidth = window.innerWidth
  const cardWidth = cardEl.offsetWidth
  const idealX = cardOffsetLeft - (windowWidth - cardWidth) / 2
  const clampedX = Math.max(0, Math.min(maxScrollX.value, idealX))

  syncWindowScrollToTarget(clampedX)
}

const scrollToShowcase = () => {
  if (!pinContainerRef.value) return
  const rect = pinContainerRef.value.getBoundingClientRect()
  const targetY = window.scrollY + rect.top
  window.scrollTo({
    top: targetY,
    behavior: 'smooth'
  })
}

const onModalKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isModalOpen.value) {
    isModalOpen.value = false
  }
}

watch(isModalOpen, (open) => {
  if (typeof document !== 'undefined') {
    document.body.style.overflow = open ? 'hidden' : ''
  }
})

// Lifecycle Hooks
onMounted(() => {
  window.addEventListener('keydown', onModalKeyDown)
  // Clear any query parameter from Vue Router state
  if (route.query.mock) {
    const query = { ...route.query }
    delete query.mock
    router.replace({ path: route.path, query })
  }

  // Clear legacy sessionStorage preferences
  if (typeof window !== 'undefined') {
    try {
      sessionStorage.removeItem('preferred_projects_mock')
      sessionStorage.removeItem('preferred_projects_h_mock')
    } catch {
      // ignore
    }
  }

  nextTick(() => {
    // Ensure hero elements reveal with silky fade
    if (typeof document !== 'undefined') {
      const heroElements = document.querySelectorAll('.projects-hero-section .blur-load')
      heroElements.forEach(el => el.classList.add('loaded'))
    }

    recalculateDimensions()
    startAnimationLoop()
    window.addEventListener('scroll', onWindowScroll, { passive: true })
    window.addEventListener('resize', recalculateDimensions)

    if (trackRef.value && typeof ResizeObserver !== 'undefined') {
      resizeObserver = new ResizeObserver(() => {
        recalculateDimensions()
      })
      resizeObserver.observe(trackRef.value)
    }
  })
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', onModalKeyDown)
    window.removeEventListener('scroll', onWindowScroll)
    window.removeEventListener('resize', recalculateDimensions)
    window.removeEventListener('mousemove', onTrackMouseMove)
    window.removeEventListener('mouseup', onTrackMouseUp)
  }
  if (typeof document !== 'undefined') {
    document.body.style.overflow = ''
  }
  if (rafId) cancelAnimationFrame(rafId)
  if (resizeObserver) resizeObserver.disconnect()
})

useHead({
  title: 'Projects & Systems Architecture | Pushkar Patil',
  meta: [
    {
      name: 'description',
      content: 'Horizontal scrollytelling showcase featuring 5 production-grade analytical engines, enterprise FinOps architectures, and geospatial AI platforms.'
    }
  ]
})
</script>

<style scoped>
/* =========================================================================
   1. GLOBAL CONTAINER & HERO SECTION (Untouched)
   ========================================================================= */
.page-projects-root {
  min-height: 100vh;
  position: relative;
  background-color: #ffffff;
  color: #111827;
  overflow-x: clip;
}

.projects-hero-section {
  min-height: 100vh;
  min-height: 100dvh;
  display: flex;
  align-items: center;
  padding-top: calc(var(--nav-height, 64px) + 2rem);
  padding-bottom: 4rem;
  background: #ffffff;
  border-bottom: 1px solid #f3f4f6;
  box-sizing: border-box;
}

.hero-container {
  width: 100%;
  max-width: 1300px;
  margin: 0 auto;
  padding: 0 2rem;
}

.header-eyebrow {
  font-family: var(--font-sans);
  font-size: 0.8rem;
  letter-spacing: 0.18em;
  font-weight: 600;
  text-transform: uppercase;
  color: #6b7280;
  margin-bottom: 1rem;
}

.title-large {
  font-family: var(--font-display);
  font-size: clamp(2.8rem, 4.5vw, 4.8rem);
  font-weight: 700;
  line-height: 1.15;
  color: #111827;
  letter-spacing: -0.02em;
}

.italic-serif {
  font-family: var(--font-display);
  font-style: italic;
  font-weight: 400;
}

.gradient-text {
  background: var(--accent-gradient, linear-gradient(135deg, #3b82f6 0%, #ec4899 100%));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.header-badge-row {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-top: 1.5rem;
  margin-bottom: 1.5rem;
  flex-wrap: wrap;
}

.pill-badge {
  display: inline-block;
  padding: 0.35rem 1rem;
  border-radius: 9999px;
  background: #f3f4f6;
  border: 1px solid #e5e7eb;
  font-size: 0.8rem;
  font-weight: 600;
  color: #111827;
  letter-spacing: 0.02em;
}

.projects-metrics-tag {
  font-size: 0.85rem;
  color: #6b7280;
  font-weight: 500;
}

.hero-description {
  font-size: 1.15rem;
  line-height: 1.7;
  color: #4b5563;
  max-width: 840px;
  margin-bottom: 2.5rem;
}

.hero-stats-row {
  display: flex;
  align-items: center;
  gap: 2rem;
  flex-wrap: wrap;
  padding: 1.25rem 2rem;
  background: #f9fafb;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  max-width: 900px;
  margin-bottom: 2.5rem;
}

.stat-item {
  display: flex;
  flex-direction: column;
  transition: transform 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.stat-item:hover {
  transform: translateY(-2px);
}

.stat-number {
  font-family: var(--font-sans);
  font-size: 1.3rem;
  font-weight: 700;
  color: #111827;
}

.stat-label {
  font-size: 0.72rem;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #6b7280;
  margin-top: 0.2rem;
}

.stat-divider {
  width: 1px;
  height: 36px;
  background-color: #e5e7eb;
}

.scroll-down-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.85rem 1.75rem;
  border-radius: 9999px;
  background: #111827;
  color: #ffffff;
  border: none;
  font-family: var(--font-sans);
  font-size: 0.82rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  cursor: pointer;
  transition: all 0.25s ease;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08);
}

.scroll-down-btn:hover {
  background: #3b82f6;
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(59, 130, 246, 0.35);
}

.scroll-arrow {
  font-size: 1.1rem;
  display: inline-block;
  transition: transform 0.2s ease;
  animation: bounceDown 3.2s infinite ease-in-out;
}

.scroll-down-btn:hover .scroll-arrow {
  animation: none;
  transform: translateY(3px);
}

@keyframes bounceDown {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(4px);
  }
}

/* =========================================================================
   2. PINNED HORIZONTAL SHOWCASE SECTION (CLEAN WHITE BACKGROUND)
   ========================================================================= */
.showcase-pin-section {
  position: relative;
  width: 100%;
  max-width: 100%;
  overflow: clip;
  background: #ffffff;
  color: #111827;
}

.showcase-sticky-viewport {
  position: sticky;
  top: 0;
  left: 0;
  width: 100%;
  max-width: 100%;
  height: 100vh;
  overflow: hidden;
  display: flex;
  align-items: center;
  background: #ffffff;
}

.showcase-track-container {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  cursor: grab;
  user-select: none;
  overflow: hidden;
}

.showcase-track-container.is-dragging {
  cursor: grabbing;
}

.projects-track {
  display: flex;
  align-items: center;
  gap: 3rem;
  padding-left: 5vw;
  padding-right: 15vw;
  will-change: transform;
}

.track-item {
  flex-shrink: 0;
}

/* 0. INTRO BLOCK (Out of card: free-standing typography on white canvas) */
.showcase-intro-card {
  width: clamp(340px, 28vw, 440px);
  height: clamp(460px, 62vh, 540px);
  background: transparent;
  border: none;
  border-radius: 0;
  padding: 1.5rem 1.5rem 1.5rem 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  box-shadow: none;
}

.sidebar-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.35rem 0.85rem;
  border-radius: 999px;
  background: #f3f4f6;
  border: 1px solid #e5e7eb;
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  color: #3b82f6;
  margin-bottom: 1.5rem;
  align-self: flex-start;
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.sidebar-badge:hover {
  background: #eef2ff;
  border-color: #c7d2fe;
}

.badge-dot {
  position: relative;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #3b82f6;
  box-shadow: 0 0 8px #3b82f6;
}

.badge-dot::after {
  content: '';
  position: absolute;
  inset: -3px;
  border-radius: 50%;
  border: 1.5px solid rgba(59, 130, 246, 0.7);
  animation: radarPulse 4s infinite cubic-bezier(0.25, 1, 0.5, 1);
}

@keyframes radarPulse {
  0% {
    transform: scale(0.8);
    opacity: 0.9;
  }
  100% {
    transform: scale(2.6);
    opacity: 0;
  }
}

.showcase-heading {
  font-family: var(--font-sans);
  font-size: clamp(2.4rem, 3.2vw, 3.4rem);
  font-weight: 800;
  line-height: 1.12;
  color: #111827;
  letter-spacing: -0.025em;
  margin-bottom: 1.5rem;
}

.heading-line {
  display: block;
}

.heading-line .gradient-text {
  background-size: 200% auto;
  animation: textShine 14s linear infinite;
}

@keyframes textShine {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

.intro-narrative {
  font-size: 1.05rem;
  line-height: 1.7;
  color: #4b5563;
  margin-bottom: 2rem;
  max-width: 420px;
}

.view-all-link {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  position: relative;
  background: transparent;
  border: none;
  font-family: var(--font-sans);
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  color: #111827;
  cursor: pointer;
  padding-bottom: 0.35rem;
  align-self: flex-start;
  transition: color 0.25s ease;
}

.view-all-link .arrow-glyph {
  transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.view-all-link:hover .arrow-glyph {
  transform: translateX(5px);
}

.view-all-link .link-line {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, #3b82f6, #ec4899, #3b82f6);
  background-size: 200% 100%;
  animation: gradientShift 12s infinite linear;
  transition: transform 0.3s ease;
}

.view-all-link:hover .link-line {
  transform: scaleY(1.5);
}

@keyframes gradientShift {
  0% {
    background-position: 0% 50%;
  }
  100% {
    background-position: 200% 50%;
  }
}

.intro-scroll-hint {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  margin-top: auto;
  font-size: 0.75rem;
  color: #9ca3af;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.hint-arrow {
  color: #3b82f6;
  font-size: 1rem;
  animation: nudgeRight 3s infinite ease-in-out;
}

@keyframes nudgeRight {

  0%,
  100% {
    transform: translateX(0);
  }

  50% {
    transform: translateX(4px);
  }
}

/* =========================================================================
   EDITORIAL OVERLAY PROJECT CARDS
   ========================================================================= */
.card-overlay {
  width: clamp(580px, 52vw, 780px);
  height: clamp(460px, 62vh, 540px);
  border-radius: 28px;
  overflow: hidden;
  box-shadow: 0 16px 36px -12px rgba(0, 0, 0, 0.12), 0 0 0 1px rgba(0, 0, 0, 0.04);
  border: 1px solid rgba(0, 0, 0, 0.08);
  opacity: 0.65;
  transform: scale(0.95) translate3d(0, 0, 0);
  filter: brightness(0.9) saturate(0.85);
  transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1),
              opacity 0.8s cubic-bezier(0.16, 1, 0.3, 1),
              filter 0.8s cubic-bezier(0.16, 1, 0.3, 1),
              box-shadow 0.8s cubic-bezier(0.16, 1, 0.3, 1);
  will-change: transform, opacity, filter;
}

/* Active Card in full story focus */
.card-overlay.is-active {
  opacity: 1;
  transform: scale(1) translate3d(0, 0, 0);
  filter: brightness(1) saturate(1);
  box-shadow: 0 35px 85px -15px rgba(0, 0, 0, 0.28), 0 0 0 1px rgba(0, 0, 0, 0.08);
}

.card-overlay.is-active:hover {
  transform: scale(1.01) translateY(-4px);
  box-shadow: 0 45px 100px -18px rgba(0, 0, 0, 0.38), 0 0 0 1px rgba(0, 0, 0, 0.12);
}

.overlay-poster-frame {
  position: relative;
  width: 100%;
  height: 100%;
  background: #000000;
  overflow: hidden;
}

/* Dynamic Multi-Plane Parallax Image */
.overlay-bg-img {
  width: 110%;
  height: 110%;
  margin-left: -5%;
  margin-top: -5%;
  object-fit: cover;
  display: block;
  transform: translate3d(calc(var(--card-progress, 0) * -38px), 0, 0) scale(1.05);
  transition: transform 0.45s cubic-bezier(0.16, 1, 0.3, 1);
  will-change: transform;
}

.card-overlay.is-active:hover .overlay-bg-img {
  transform: translate3d(calc(var(--card-progress, 0) * -38px), 0, 0) scale(1.12);
}

.overlay-gradient-scrim {
  position: absolute;
  inset: 0;
  background: linear-gradient(to bottom,
      rgba(0, 0, 0, 0.55) 0%,
      rgba(0, 0, 0, 0.15) 35%,
      rgba(0, 0, 0, 0.85) 85%);
  pointer-events: none;
}

.overlay-hairline {
  position: absolute;
  inset: 14px;
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  pointer-events: none;
  z-index: 2;
  opacity: 0.35;
  transition: all 0.5s ease;
}

.card-overlay.is-active .overlay-hairline {
  opacity: 0.8;
  border-color: rgba(255, 255, 255, 0.45);
  box-shadow: inset 0 0 20px rgba(255, 255, 255, 0.05);
}

.overlay-top-bar {
  position: absolute;
  top: 24px;
  left: 24px;
  right: 24px;
  z-index: 3;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.top-left-chip {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.35rem 0.85rem;
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  transition: all 0.3s ease;
}

.card-overlay.is-active .top-left-chip {
  border-color: rgba(255, 255, 255, 0.35);
  background: rgba(0, 0, 0, 0.8);
}

.chip-num {
  font-family: monospace;
  font-size: 0.75rem;
  color: #3b82f6;
  font-weight: 700;
}

.chip-cat {
  font-size: 0.72rem;
  font-weight: 600;
  color: #ffffff;
}

.top-right-tag {
  padding: 0.35rem 0.8rem;
  border-radius: 999px;
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #e4e4e7;
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.05em;
}

/* Center Large Watermark Heading: counter-parallax drift & focal reveal */
.overlay-center-watermark {
  position: absolute;
  top: 30%;
  left: 28px;
  right: 28px;
  z-index: 2;
  pointer-events: none;
  transform: translate3d(calc(var(--card-progress, 0) * 32px), 0, 0);
  transition: transform 0.45s cubic-bezier(0.16, 1, 0.3, 1);
  will-change: transform;
}

.watermark-text {
  font-family: var(--font-sans);
  font-size: clamp(2.2rem, 3.2vw, 3.4rem);
  font-weight: 800;
  color: rgba(255, 255, 255, 0.88);
  text-shadow: 0 4px 30px rgba(0, 0, 0, 0.9);
  letter-spacing: -0.02em;
  opacity: 0.45;
  transition: opacity 0.8s ease, color 0.8s ease;
}

.card-overlay.is-active .watermark-text {
  opacity: 0.98;
  color: #ffffff;
}

/* FLOATING FROSTED GLASS CAPSULE AT BOTTOM */
.overlay-glass-capsule {
  position: absolute;
  bottom: 24px;
  left: 24px;
  right: 24px;
  z-index: 3;
  background: rgba(14, 14, 18, 0.82);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.14);
  border-radius: 20px;
  padding: 1.5rem 1.75rem;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.5);
  transform: translateY(14px);
  opacity: 0.78;
  transition: transform 0.7s cubic-bezier(0.16, 1, 0.3, 1),
              opacity 0.7s cubic-bezier(0.16, 1, 0.3, 1),
              border-color 0.7s ease,
              box-shadow 0.7s ease,
              background 0.7s ease;
}

/* Aurora Shimmer across the top hairline of the capsule */
.overlay-glass-capsule::before {
  content: '';
  position: absolute;
  top: 0;
  left: 10%;
  right: 10%;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(96, 165, 250, 0.8), rgba(236, 72, 153, 0.8), transparent);
  opacity: 0;
  transition: opacity 0.9s ease;
  pointer-events: none;
}

.card-overlay.is-active .overlay-glass-capsule {
  transform: translateY(0);
  opacity: 1;
  background: rgba(14, 14, 18, 0.92);
  backdrop-filter: blur(28px);
  -webkit-backdrop-filter: blur(28px);
  border-color: rgba(255, 255, 255, 0.24);
  box-shadow: 0 25px 60px rgba(0, 0, 0, 0.7), inset 0 1px 0 rgba(255, 255, 255, 0.2);
}

.card-overlay.is-active .overlay-glass-capsule::before {
  opacity: 1;
}

.capsule-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.25rem;
}

.capsule-title {
  font-family: var(--font-sans);
  font-size: 1.45rem;
  font-weight: 700;
  color: #ffffff;
}

.capsule-title a {
  color: inherit;
  text-decoration: none;
  transition: color 0.2s ease;
}

.capsule-title a:hover {
  color: #60a5fa;
}

.capsule-arrow-btn {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.12);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ffffff;
  font-size: 1rem;
  text-decoration: none;
  transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.capsule-arrow-btn:hover {
  background: #ffffff;
  color: #000000;
  transform: scale(1.1) translate(1px, -1px);
}

.capsule-tagline {
  font-size: 0.95rem;
  color: #9ca3af;
  margin-bottom: 0.6rem;
}

.capsule-desc {
  font-size: 0.86rem;
  line-height: 1.6;
  color: #d1d5db;
  margin-bottom: 0.85rem;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.capsule-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  padding-top: 0.75rem;
}

.capsule-tags {
  display: flex;
  gap: 0.4rem;
  flex-wrap: wrap;
}

.c-tag {
  font-size: 0.75rem;
  padding: 0.22rem 0.55rem;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.1);
  color: #f4f4f5;
  transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
}

.c-tag:hover {
  background: rgba(255, 255, 255, 0.18);
  color: #ffffff;
  transform: translateY(-2px);
}

.capsule-specs-link {
  background: transparent;
  border: none;
  font-size: 0.78rem;
  font-weight: 700;
  color: #60a5fa;
  cursor: pointer;
  transition: all 0.25s ease;
  white-space: nowrap;
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
}

.capsule-specs-link:hover {
  color: #93c5fd;
  transform: translateX(4px);
}

/* =========================================================================
   COLLABORATION BLOCK (Free-standing editorial bookend on white canvas)
   ========================================================================= */
.next-card {
  width: clamp(380px, 32vw, 500px);
  height: clamp(460px, 62vh, 540px);
  background: transparent;
  border: none;
  border-radius: 0;
  padding: 1.5rem 1rem 1.5rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: none;
  position: relative;
  opacity: 0.7;
  transform: scale(0.96);
  transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1),
              opacity 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

.next-card.is-active {
  opacity: 1;
  transform: scale(1);
}

/* Ambient Radial Aura behind Collaboration */
.next-card::before {
  content: '';
  position: absolute;
  inset: 5%;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(59, 130, 246, 0.1) 0%, rgba(236, 72, 153, 0.06) 45%, transparent 70%);
  filter: blur(45px);
  opacity: 0;
  transition: opacity 1s ease;
  pointer-events: none;
  z-index: 0;
}

.next-card.is-active::before {
  opacity: 1;
  animation: pulseAura 8s infinite alternate ease-in-out;
}

@keyframes pulseAura {
  0% {
    transform: scale(0.92);
    opacity: 0.5;
  }
  100% {
    transform: scale(1.12);
    opacity: 0.9;
  }
}

.next-card-inner {
  position: relative;
  z-index: 1;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
}

.next-pill {
  font-family: var(--font-sans);
  font-size: 0.75rem;
  letter-spacing: 0.16em;
  font-weight: 700;
  margin-bottom: 1.25rem;
  display: inline-block;
  animation: textShine 14s linear infinite;
  background-size: 200% auto;
}

.next-title {
  font-family: var(--font-sans);
  font-size: clamp(2rem, 2.6vw, 2.75rem);
  font-weight: 800;
  color: #111827 !important;
  line-height: 1.18;
  letter-spacing: -0.025em;
  margin-bottom: 1rem;
  text-align: center;
}

.next-title .gradient-text {
  background-size: 200% auto;
  animation: textShine 14s linear infinite;
}

.next-desc {
  font-family: var(--font-sans);
  font-size: 0.98rem;
  line-height: 1.65;
  color: #4b5563;
  margin-bottom: 2.25rem;
  max-width: 380px;
  text-align: center;
}

.next-actions {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  width: 100%;
  flex-wrap: wrap;
}

.next-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.85rem 1.65rem;
  border-radius: 9999px;
  font-family: var(--font-sans);
  font-size: 0.82rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-decoration: none;
  transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  white-space: nowrap;
}

.next-btn.primary-btn {
  background: #111827;
  color: #ffffff !important;
  border: 1px solid #111827;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.08);
}

.next-btn.primary-btn:hover {
  background: #3b82f6;
  border-color: #3b82f6;
  color: #ffffff !important;
  transform: translateY(-2px);
  box-shadow: 0 10px 24px rgba(59, 130, 246, 0.35);
}

.next-btn.secondary-btn {
  background: #ffffff;
  color: #111827 !important;
  border: 1px solid #e5e7eb;
}

.next-btn.secondary-btn:hover {
  border-color: #111827;
  background: #f9fafb;
  transform: translateY(-2px);
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.06);
}

/* =========================================================================
   FLOATING HUD CONTROL BAR (LIGHT / WHITE THEME)
   ========================================================================= */
.showcase-floating-hud {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 50;
  display: flex;
  align-items: center;
  gap: 1.25rem;
  padding: 0.6rem 1.4rem;
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.94);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid rgba(0, 0, 0, 0.1);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.hud-arrows {
  display: flex;
  align-items: center;
  gap: 0.4rem;
}

.hud-arrow-btn {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: #f3f4f6;
  border: 1px solid #e5e7eb;
  color: #111827;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.hud-arrow-btn svg {
  width: 14px;
  height: 14px;
}

.hud-arrow-btn:hover:not(:disabled) {
  background: #111827;
  color: #ffffff;
  border-color: #111827;
  transform: scale(1.08);
}

.hud-arrow-btn:active:not(:disabled) {
  transform: scale(0.95);
}

.hud-arrow-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.hud-counter {
  font-family: monospace;
  font-size: 0.85rem;
  font-weight: 700;
  color: #111827;
  letter-spacing: 0.06em;
  display: flex;
  align-items: center;
}

.hud-current {
  display: inline-block;
  transition: transform 0.25s ease, color 0.25s ease;
}

.hud-divider {
  margin: 0 0.25rem;
  opacity: 0.4;
}

.hud-dots {
  display: flex;
  align-items: center;
  gap: 0.45rem;
}

.hud-dot-btn {
  background: transparent;
  border: none;
  padding: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.hud-dot-inner {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background-color: #d1d5db;
  transition: all 0.35s cubic-bezier(0.16, 1, 0.3, 1);
}

.hud-dot-btn:hover .hud-dot-inner {
  background-color: #9ca3af;
  transform: scale(1.2);
}

.hud-dot-btn.is-active .hud-dot-inner {
  background: var(--accent-gradient, linear-gradient(135deg, #3b82f6 0%, #ec4899 100%));
  width: 22px;
  border-radius: 9999px;
  box-shadow: 0 0 12px rgba(59, 130, 246, 0.4);
}

.hud-progress-track {
  width: 80px;
  height: 3px;
  border-radius: 9999px;
  background-color: #e5e7eb;
  overflow: hidden;
}

.hud-progress-fill {
  height: 100%;
  background: var(--accent-gradient, linear-gradient(135deg, #3b82f6 0%, #ec4899 100%));
  background-size: 200% 100%;
  animation: gradientShift 12s infinite linear;
  border-radius: 9999px;
  transition: width 0.15s cubic-bezier(0.16, 1, 0.3, 1);
}

.hud-index-btn {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  background: transparent;
  border: none;
  font-family: var(--font-sans);
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  color: #4b5563;
  cursor: pointer;
  transition: all 0.2s ease;
}

.hud-index-btn:hover {
  color: #111827;
  transform: translateY(-1px);
}

.hud-index-btn svg {
  width: 12px;
  height: 12px;
  transition: transform 0.25s ease;
}

.hud-index-btn:hover svg {
  transform: rotate(45deg);
}

/* =========================================================================
   OVERVIEW MODAL SHEET
   ========================================================================= */
.overview-modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 9999;
  background: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(14px);
  -webkit-backdrop-filter: blur(14px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  animation: modalBackdropFade 0.3s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes modalBackdropFade {
  from {
    opacity: 0;
    backdrop-filter: blur(0px);
  }
  to {
    opacity: 1;
    backdrop-filter: blur(14px);
  }
}

.overview-modal-sheet {
  background: #111114;
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 28px;
  max-width: 1100px;
  width: 100%;
  max-height: 88vh;
  overflow-y: auto;
  box-shadow: 0 40px 80px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(255, 255, 255, 0.08);
  padding: 3rem 2.5rem;
  color: #ffffff;
  animation: modalSheetSlide 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes modalSheetSlide {
  from {
    opacity: 0;
    transform: translateY(28px) scale(0.97);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.modal-sheet-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  padding-bottom: 1.5rem;
  margin-bottom: 2rem;
}

.modal-eyebrow {
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  display: block;
  margin-bottom: 0.35rem;
}

.modal-heading {
  font-family: var(--font-sans);
  font-size: 2rem;
  font-weight: 700;
  color: #ffffff;
}

.modal-close-btn {
  background: rgba(255, 255, 255, 0.1);
  border: none;
  color: #ffffff;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  font-size: 1.4rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
}

.modal-close-btn:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: rotate(90deg);
}

.modal-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
  gap: 1.5rem;
}

.modal-project-card {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 18px;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  animation: modalProjectCascade 0.4s cubic-bezier(0.16, 1, 0.3, 1) both;
  animation-delay: calc(var(--card-idx, 0) * 60ms);
  transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1),
              background 0.3s ease,
              border-color 0.3s ease,
              box-shadow 0.3s ease;
}

@keyframes modalProjectCascade {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.modal-project-card:hover {
  transform: translateY(-4px);
  background: rgba(255, 255, 255, 0.07);
  border-color: rgba(255, 255, 255, 0.2);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.4);
}

.modal-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}

.modal-num {
  font-family: monospace;
  font-size: 0.8rem;
  color: #ec4899;
  font-weight: 700;
}

.modal-category {
  font-size: 0.72rem;
  color: #60a5fa;
  font-weight: 600;
}

.modal-card-title {
  font-family: var(--font-sans);
  font-size: 1.25rem;
  font-weight: 700;
  color: #ffffff;
  margin-bottom: 0.25rem;
}

.modal-card-tagline {
  font-size: 0.88rem;
  color: #9ca3af;
  margin-bottom: 0.75rem;
}

.modal-specs-list {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  padding: 0.6rem;
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.03);
  margin-bottom: 0.75rem;
}

.modal-spec-chip {
  font-size: 0.72rem;
}

.modal-spec-chip .k {
  color: #6b7280;
  margin-right: 0.25rem;
}

.modal-spec-chip .v {
  color: #ffffff;
  font-weight: 600;
}

.modal-card-desc {
  font-size: 0.82rem;
  line-height: 1.6;
  color: #a1a1aa;
  margin-bottom: 1rem;
}

.modal-card-highlights {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
  margin-bottom: 1.25rem;
}

.modal-tag {
  font-size: 0.75rem;
  padding: 0.25rem 0.55rem;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.08);
  color: #e4e4e7;
}

.modal-card-links {
  margin-top: auto;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.modal-action-btn {
  padding: 0.65rem 1rem;
  border-radius: 999px;
  font-size: 0.78rem;
  font-weight: 600;
  text-align: center;
  text-decoration: none;
  transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.modal-action-btn.primary {
  background: #3b82f6;
  color: #ffffff;
}

.modal-action-btn.primary:hover {
  background: #2563eb;
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(59, 130, 246, 0.3);
}

.modal-action-btn.secondary {
  background: rgba(255, 255, 255, 0.08);
  color: #ffffff;
}

.modal-action-btn.secondary:hover {
  background: rgba(255, 255, 255, 0.16);
  transform: translateY(-2px);
}

/* =========================================================================
   RESPONSIVE (MOBILE & TABLET)
   ========================================================================= */
@media (max-width: 1023px) {
  .showcase-pin-section {
    height: auto !important;
    padding: 3rem 0 5rem 0;
  }

  .showcase-sticky-viewport {
    position: relative !important;
    height: auto !important;
    overflow: visible !important;
  }

  .showcase-track-container {
    width: 100%;
    overflow-x: auto !important;
    scroll-snap-type: x mandatory;
    scroll-padding-inline: 1.5rem;
    -webkit-overflow-scrolling: touch;
    padding-bottom: 2rem;
  }

  .projects-track {
    transform: none !important;
    width: max-content;
    display: flex;
    padding-left: 1.5rem;
    padding-right: 1.5rem;
    gap: 1.5rem;
  }

  .showcase-intro-card {
    width: calc(100vw - 3rem);
    height: auto;
    padding: 2rem 1.25rem;
    background: transparent;
    border: none;
    box-shadow: none;
    scroll-snap-align: center;
  }

  .card-overlay {
    width: calc(100vw - 3rem);
    max-width: 640px;
    height: 520px;
    scroll-snap-align: center;
    opacity: 1 !important;
    transform: none !important;
    filter: none !important;
  }

  .overlay-bg-img {
    width: 100% !important;
    height: 100% !important;
    margin: 0 !important;
    transform: none !important;
  }

  .overlay-center-watermark {
    transform: none !important;
  }

  .overlay-glass-capsule {
    transform: none !important;
    opacity: 1 !important;
  }

  .next-card {
    width: calc(100vw - 3rem);
    height: auto;
    padding: 3rem 0;
    background: transparent;
    border: none;
    box-shadow: none;
    scroll-snap-align: start;
    opacity: 1 !important;
    transform: none !important;
  }

  .showcase-floating-hud {
    position: sticky;
    bottom: 1rem;
    margin: 1rem auto 0;
    left: auto;
    transform: none;
    width: calc(100% - 2rem);
    max-width: 440px;
    justify-content: space-between;
  }

  .hud-progress-track {
    display: none;
  }
}

@media (max-width: 640px) {
  .overview-modal-backdrop {
    padding: 0.75rem;
  }

  .overview-modal-sheet {
    padding: 1.5rem 1.25rem;
    border-radius: 20px;
  }

  .modal-heading {
    font-size: 1.35rem;
  }

  .modal-grid {
    grid-template-columns: 1fr;
  }

  .title-large {
    font-size: 2.2rem;
  }

  .hero-stats-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }

  .stat-divider {
    display: none;
  }

  .hud-dots {
    display: none;
  }
}

/* =========================================================================
   ACCESSIBILITY: REDUCED MOTION PREFERENCE
   ========================================================================= */
@media (prefers-reduced-motion: reduce) {
  .overlay-bg-img,
  .overlay-center-watermark,
  .card-overlay,
  .overlay-glass-capsule,
  .badge-dot::after,
  .view-all-link .link-line,
  .scroll-arrow,
  .next-card::before,
  .hud-progress-fill,
  .modal-project-card,
  .overview-modal-sheet,
  .overview-modal-backdrop {
    transform: none !important;
    animation: none !important;
    transition: none !important;
  }
}
</style>
