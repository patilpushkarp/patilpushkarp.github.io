<template>
    <div class="page-home">
        <!-- Floating Right-Docked Section Stepper -->
        <SectionStepper :active-section-id="activeSectionId" @navigate="handleStepperNavigate" />

        <!-- Hero Section (Dark Theme with Pitch Black Background) -->
        <section id="hero" class="hero-section section-screen" data-theme="dark">
            <div class="container hero-container">
                <div class="hero-content">
                    <h1 class="hero-title" aria-label="Building the future with data & code.">
                        <template v-for="(word, index) in titleWords" :key="index">
                            <span 
                                class="word-item"
                                :style="{ 
                                    animationDelay: `${wordDelays[index] ?? defaultDelays[index]}s`
                                }"
                            >
                                <span v-if="word.isHighlight" class="highlight">{{ word.text }}</span>
                                <span v-else>{{ word.text }}</span>
                            </span>
                            <br v-if="word.lineBreak" class="hero-title-br" />
                            <span v-else class="word-spacer">&nbsp;</span>
                        </template>
                    </h1>

                    <p class="hero-subtitle">
                        {{ resume?.basics?.label }} based in {{ resume?.basics?.location?.city }}. <br>
                        Managing ~$100M/mo IT spend, cloud FinOps &amp; data systems.
                    </p>

                    <div class="cta-group">
                        <NuxtLink to="/projects" class="btn btn-primary">View Projects</NuxtLink>
                        <NuxtLink to="/experience" class="btn btn-secondary">My Experience</NuxtLink>
                    </div>
                </div>

                <!-- Hero Image (Chiaroscuro Dark Portrait) -->
                <div class="hero-image">
                    <img src="/hero-portrait-serious.png" alt="Pushkar Patil" />
                </div>
            </div>
        </section>

        <!-- Milestones Section (Experience & Education Timeline - 100vh Full Screen) -->
        <section id="milestones" class="milestones-section story-section section-screen" data-theme="light">
            <div class="container milestones-container">
                <div class="milestones-header">
                    <span class="pill-badge story-step story-fade-blur">Experience & Education</span>
                    <h2 class="milestones-title story-step story-slide-blur">
                        Journey & <span class="italic-serif">Milestones</span>
                    </h2>
                </div>

                <!-- Timeline Horizontal Container -->
                <div class="timeline-wrapper">
                    <div class="timeline-container">
                        <!-- Horizontal Connecting Axis Line -->
                        <div class="timeline-axis story-step story-fade-blur"></div>

                        <!-- Milestone Nodes -->
                        <div class="timeline-nodes">
                            <!-- 1. VJTI, Mumbai (B.Tech 2018) - Icon Top, Text Bottom -->
                            <div class="timeline-node node-odd node-1 story-step story-slide-blur">
                                <div class="node-badge-wrapper top">
                                    <div class="node-badge">
                                        <svg class="node-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                                            <path d="M22 10v6M2 10l10-5 10 5-10 5z"/>
                                            <path d="M6 12v5c3 3 9 3 12 0v-5"/>
                                        </svg>
                                    </div>
                                    <div class="connector-line"></div>
                                </div>

                                <div class="node-dot"></div>

                                <div class="node-content bottom">
                                    <h4 class="node-title">VJTI, Mumbai</h4>
                                    <p class="node-sub">B.Tech (Electronics)<br>Completed 2018</p>
                                </div>
                            </div>

                            <!-- 2. Deloitte (Till 2022) - Text Top, Icon + Summary Bottom -->
                            <div class="timeline-node node-even node-2 story-step story-slide-blur">
                                <div class="node-content top">
                                    <h4 class="node-title">Deloitte</h4>
                                    <p class="node-sub">Consultant (Data & Cloud)<br>2018 – 2022</p>
                                </div>

                                <div class="node-dot"></div>

                                <div class="node-badge-wrapper bottom">
                                    <div class="connector-line"></div>
                                    <div class="node-badge">
                                        <svg class="node-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                                            <rect x="2" y="7" width="20" height="14" rx="2" ry="2"/>
                                            <path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/>
                                        </svg>
                                    </div>
                                </div>

                                <!-- Summary Section Below the Timeline Axis (Utilizing Blank Space) -->
                                <div class="node-bottom-summary">
                                    <div class="summary-connector-stem"></div>
                                    <div class="node-summary-card">
                                        <p class="node-summary">
                                            <span class="summary-bullet" aria-hidden="true">✦</span>
                                            <span>Engineered enterprise AWS data pipelines, automating ETL workflows and transforming complex healthcare datasets.</span>
                                        </p>
                                    </div>
                                </div>
                            </div>

                            <!-- 3. MBA, IIM Udaipur (Till 2023) - Icon Top, Text Bottom -->
                            <div class="timeline-node node-odd node-3 story-step story-slide-blur">
                                <div class="node-badge-wrapper top">
                                    <div class="node-badge">
                                        <svg class="node-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                                            <path d="M9 18h6M10 22h4M12 2a7 7 0 0 0-7 7c0 2.5 1.5 4.5 3 6h8c1.5-1.5 3-3.5 3-6a7 7 0 0 0-7-7z"/>
                                        </svg>
                                    </div>
                                    <div class="connector-line"></div>
                                </div>

                                <div class="node-dot"></div>

                                <div class="node-content bottom">
                                    <h4 class="node-title">IIM Udaipur</h4>
                                    <p class="node-sub">MBA (Digital Enterprise)<br>Graduated 2023</p>
                                </div>
                            </div>

                            <!-- 4. Accenture Strategy (Present) - Text Top, Icon + Summary Bottom -->
                            <div class="timeline-node node-even node-4 story-step story-slide-blur">
                                <div class="node-content top">
                                    <h4 class="node-title">Accenture</h4>
                                    <p class="node-sub">Strategy Consultant<br>2023 – Present</p>
                                </div>

                                <div class="node-dot"></div>

                                <div class="node-badge-wrapper bottom">
                                    <div class="connector-line"></div>
                                    <div class="node-badge">
                                        <svg class="node-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                                            <circle cx="12" cy="12" r="10"/>
                                            <path d="m4.93 4.93 4.24 4.24"/>
                                            <path d="m14.83 9.17 4.24-4.24"/>
                                            <path d="m14.83 14.83 4.24 4.24"/>
                                            <path d="m9.17 14.83-4.24 4.24"/>
                                            <circle cx="12" cy="12" r="2"/>
                                        </svg>
                                    </div>
                                </div>

                                <!-- Summary Section Below the Timeline Axis (Utilizing Blank Space) -->
                                <div class="node-bottom-summary">
                                    <div class="summary-connector-stem"></div>
                                    <div class="node-summary-card">
                                        <p class="node-summary">
                                            <span class="summary-bullet" aria-hidden="true">✦</span>
                                            <span>Led TBM and FinOps strategy, building automated data pipelines to integrate multi-cloud spend into Apptio.</span>
                                        </p>
                                    </div>
                                </div>
                            </div>

                            <!-- 5. Big Black Circle: Current Focus on TBM -->
                            <div class="timeline-final-node story-step story-slide-up">
                                <div class="final-connector-dot"></div>
                                
                                <div class="big-black-circle-container">
                                    <!-- Orbiting Ring Arc with Continuous Rotation -->
                                    <svg class="orbit-svg" viewBox="0 0 280 280" fill="none">
                                        <defs>
                                            <linearGradient id="orbitArcGrad" x1="0%" y1="0%" x2="100%" y2="100%">
                                                <stop offset="0%" stop-color="#9ca3af" stop-opacity="0.35" />
                                                <stop offset="45%" stop-color="#4b5563" stop-opacity="0.85" />
                                                <stop offset="100%" stop-color="#000000" stop-opacity="1" />
                                            </linearGradient>
                                        </defs>

                                        <!-- Faint 360° hairline circular orbit guide track -->
                                        <circle cx="140" cy="140" r="122" stroke="#e5e7eb" stroke-width="1.2" opacity="0.6" />

                                        <!-- Dynamic sweeping orbital arc -->
                                        <path d="M 201 34 A 122 122 0 1 1 25 182" stroke="url(#orbitArcGrad)" stroke-width="2" stroke-linecap="round" />

                                        <!-- Trailing slate satellite dot -->
                                        <circle cx="201" cy="34" r="3.5" fill="#9ca3af" />

                                        <!-- Subtle orbit micro-accent dot -->
                                        <circle cx="262" cy="140" r="2" fill="#d1d5db" />

                                        <!-- Lead solid black satellite dot -->
                                        <circle cx="25" cy="182" r="5" fill="#000000" />
                                    </svg>

                                    <!-- Main Solid Black Circle -->
                                    <div class="big-black-circle">
                                        <div class="circle-icon">
                                            <svg viewBox="0 0 24 24" fill="currentColor">
                                                <rect x="3" y="13" width="4" height="8" rx="1"/>
                                                <rect x="10" y="8" width="4" height="13" rx="1"/>
                                                <rect x="17" y="3" width="4" height="18" rx="1"/>
                                            </svg>
                                        </div>
                                        <span class="circle-badge">CURRENT WORK</span>
                                        <h3 class="circle-title">TBM</h3>
                                        <p class="circle-sub">Technology Business Management & FinOps</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- About / Statement Section (Trionn-Inspired Design) -->
        <section id="vision" class="about-statement-section story-section section-screen" data-theme="dark">
            <div class="container about-statement-container">
                <!-- Top Row: Category Label & Big Statement -->
                <div class="about-top-area">
                    <span class="about-label story-step story-fade-blur">VISION</span>
                    <h2 class="about-headline story-step story-slide-blur">
                        My vision is to bridge the gap between technical execution and business strategy, architecting high-value data ecosystems that unlock transformative business impact through data and cloud innovation.
                    </h2>
                </div>

                <!-- Registration Mark Divider Line -->
                <div class="about-divider-wrapper story-step story-fade-blur">
                    <div class="about-divider-line"></div>
                    <span class="about-divider-cross" aria-hidden="true">×</span>
                </div>

                <!-- Bottom Row: Principles Manifesto & Mission with CTA -->
                <div class="about-bottom-area">
                    <div class="about-spacer" aria-hidden="true"></div>

                    <div class="about-principles story-step story-slide-up">
                        <p>ARCHITECTED FOR SCALE</p>
                        <p>STRATEGY FIRST, DATA-DRIVEN,</p>
                        <p>BUILT FOR IMPACT.</p>
                    </div>

                    <div class="about-mission-block">
                        <p class="about-mission-text story-step story-slide-blur">
                            My mission is to translate complex data ecosystems into strategic advantage by managing enterprise cloud spend, automating mission-critical workflows, and unlocking human potential through thoughtful execution.
                        </p>
                        <NuxtLink to="/about" class="about-cta-link story-step story-slide-up">
                            <span>MORE ABOUT ME</span>
                            <span class="arrow" aria-hidden="true">→</span>
                        </NuxtLink>
                    </div>
                </div>
            </div>
        </section>

        <!-- Professional Philosophy & Personal Touch Section (Blue Lotus Design) -->
        <section id="philosophy" class="philosophy-lotus-section story-section section-screen" data-theme="dark">
            <div class="container philosophy-lotus-container">
                <!-- Top Header: Title & Personal Narrative -->
                <div class="lotus-header">
                    <h2 class="lotus-title story-step story-slide-blur">
                        structured<br>
                        <span>thinking</span>
                    </h2>
                    <p class="lotus-subtitle story-step story-slide-up">
                        My work centers on Technology Business Management and cloud strategy. When asked to choose between financial discipline and engineering speed, I choose both: competing as a national-level speed skater taught me that real velocity requires balance.
                    </p>
                </div>

                <!-- Center/Bottom Visual: 3D Blue Lotus in Full Bloom -->
                <div class="lotus-visual-stage story-step story-fade-blur">
                    <div class="lotus-glow-aura" aria-hidden="true"></div>
                    <img 
                        src="/blue-lotus.png?v=2" 
                        alt="Sacred Blue Lotus in full bloom" 
                        class="lotus-flower-img" 
                    />
                </div>
            </div>
        </section>
    </div>
</template>

<script setup lang="ts">
const { resume } = useResume();

useHead({
    title: 'Pushkar Patil — Technology Strategy Consultant',
    meta: [
        {
            name: 'description',
            content: 'Technology Strategy Consultant in Pune, India. Managing ~$100M monthly IT spend, cloud optimization, FinOps, and custom software systems.'
        }
    ]
});

interface TitleWord {
    text: string;
    isHighlight?: boolean;
    lineBreak?: boolean;
}

const titleWords: TitleWord[] = [
    { text: 'Building' },
    { text: 'the' },
    { text: 'future', isHighlight: true, lineBreak: true },
    { text: 'with' },
    { text: 'data' },
    { text: '&' },
    { text: 'code.' }
];

// Curated default delays for SSR to avoid hydration mismatch (slower, graceful stagger)
const defaultDelays = [0.65, 1.45, 0.20, 1.15, 0.45, 1.75, 0.85];
const wordDelays = ref<number[]>([...defaultDelays]);

// Active Section Tracking for floating SectionStepper and Screen Changer
const activeSectionId = ref('hero');
const currentSectionIndex = ref(0);
const sectionIds = ['hero', 'milestones', 'vision', 'philosophy', 'contact'];

const milestonesStepSelectors = [
    '.pill-badge',
    '.milestones-title',
    '.timeline-axis',
    '.node-1',
    '.node-2',
    '.node-3',
    '.node-4',
    '.timeline-final-node'
];

const visionStepSelectors = [
    '.about-label',
    '.about-headline',
    '.about-divider-wrapper',
    '.about-principles',
    '.about-mission-text',
    '.about-cta-link'
];

const philosophyStepSelectors = [
    '.lotus-title',
    '.lotus-subtitle',
    '.lotus-visual-stage'
];

let storyTimeouts: ReturnType<typeof setTimeout>[] = [];

function clearStoryTimeouts() {
    storyTimeouts.forEach(clearTimeout);
    storyTimeouts = [];
}

function resetSectionStory(sectionSelector: string, selectors: string[]) {
    const secEl = document.querySelector<HTMLElement>(sectionSelector);
    if (!secEl) return;
    selectors.forEach(sel => {
        const el = secEl.querySelector<HTMLElement>(sel);
        if (el) el.classList.remove('is-revealed');
    });
}

function playSectionStory(sectionId: string) {
    clearStoryTimeouts();

    if (sectionId === 'milestones') {
        const secEl = document.querySelector<HTMLElement>('.milestones-section');
        if (!secEl) return;
        resetSectionStory('.about-statement-section', visionStepSelectors);
        resetSectionStory('.philosophy-lotus-section', philosophyStepSelectors);

        // Slowed down, deliberate storytelling sequence after section lands
        // Sequence: Pill -> Title -> Axis -> Node 1 -> Node 2 -> Node 3 -> Node 4 -> TBM Orbital Badge
        const delays = [300, 800, 1350, 1900, 2450, 3000, 3550, 4150];
        milestonesStepSelectors.forEach((sel, idx) => {
            const el = secEl.querySelector<HTMLElement>(sel);
            if (!el) return;
            el.classList.remove('is-revealed');
            const timer = setTimeout(() => {
                el.classList.add('is-revealed');
            }, delays[idx] ?? idx * 550);
            storyTimeouts.push(timer);
        });
    } else if (sectionId === 'vision') {
        const secEl = document.querySelector<HTMLElement>('.about-statement-section');
        if (!secEl) return;
        resetSectionStory('.milestones-section', milestonesStepSelectors);
        resetSectionStory('.philosophy-lotus-section', philosophyStepSelectors);

        // Sequence: Label -> Headline -> Divider -> Principles -> Mission -> CTA Link
        const delays = [300, 850, 1450, 2050, 2650, 3250];
        visionStepSelectors.forEach((sel, idx) => {
            const el = secEl.querySelector<HTMLElement>(sel);
            if (!el) return;
            el.classList.remove('is-revealed');
            const timer = setTimeout(() => {
                el.classList.add('is-revealed');
            }, delays[idx] ?? idx * 550);
            storyTimeouts.push(timer);
        });
    } else if (sectionId === 'philosophy') {
        const secEl = document.querySelector<HTMLElement>('.philosophy-lotus-section');
        if (!secEl) return;
        resetSectionStory('.milestones-section', milestonesStepSelectors);
        resetSectionStory('.about-statement-section', visionStepSelectors);

        // Sequence: Heading -> Philosophy Subtitle -> 3D Blue Lotus in Full Bloom & Aura
        const delays = [300, 950, 1700];
        philosophyStepSelectors.forEach((sel, idx) => {
            const el = secEl.querySelector<HTMLElement>(sel);
            if (!el) return;
            el.classList.remove('is-revealed');
            const timer = setTimeout(() => {
                el.classList.add('is-revealed');
            }, delays[idx] ?? idx * 650);
            storyTimeouts.push(timer);
        });
    } else if (sectionId === 'hero') {
        resetSectionStory('.milestones-section', milestonesStepSelectors);
        resetSectionStory('.about-statement-section', visionStepSelectors);
        resetSectionStory('.philosophy-lotus-section', philosophyStepSelectors);
    }

    // Broadcast section change for HomeFooter.vue (Contact section)
    window.dispatchEvent(new CustomEvent('section-change', { detail: { id: sectionId } }));
}

let lastTransitionTime = 0;
const COOLDOWN_MS = 1350; // 1.35 seconds strictly absorbs all trackpad momentum and inertia

function goToSection(index: number) {
    if (index < 0 || index >= sectionIds.length) return;
    currentSectionIndex.value = index;
    const targetId = sectionIds[index];
    activeSectionId.value = targetId;

    const el = document.getElementById(targetId);
    if (el) {
        const targetTop = el.getBoundingClientRect().top + window.scrollY;
        window.scrollTo({
            top: targetTop,
            behavior: 'smooth'
        });
    }

    playSectionStory(targetId);
}

function handleStepperNavigate(id: string) {
    const idx = sectionIds.indexOf(id);
    if (idx >= 0) {
        lastTransitionTime = Date.now();
        goToSection(idx);
    }
}

let cleanupListeners: (() => void) | null = null;

onMounted(() => {
    // Generate fresh randomized stagger delays on client mount with slower pacing for Hero
    const count = titleWords.length;
    const times = Array.from({ length: count }, (_, i) => +(0.2 + (i * 0.26)).toFixed(2));
    for (let i = times.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [times[i], times[j]] = [times[j], times[i]];
    }
    wordDelays.value = times;

    function isOverlayOpen() {
        return !!document.querySelector('.menu-overlay.is-open');
    }

    // Wheel listener: 1 scroll gesture changes exactly 1 section on desktop, absorbing inertia
    function onWheel(e: WheelEvent) {
        if (window.innerWidth <= 860 || isOverlayOpen()) return;
        e.preventDefault(); // Stop native free-scrolling

        const now = Date.now();
        // If a transition was triggered recently, ignore all momentum/inertia wheel events
        if (now - lastTransitionTime < COOLDOWN_MS) {
            return;
        }

        // Require an intentional scroll threshold (filter out trackpad resting noise)
        if (Math.abs(e.deltaY) < 25) {
            return;
        }

        if (e.deltaY > 0) {
            // 1 Scroll Down -> Advance exactly 1 section
            if (currentSectionIndex.value < sectionIds.length - 1) {
                lastTransitionTime = now;
                goToSection(currentSectionIndex.value + 1);
            }
        } else if (e.deltaY < 0) {
            // 1 Scroll Up -> Go back exactly 1 section
            if (currentSectionIndex.value > 0) {
                lastTransitionTime = now;
                goToSection(currentSectionIndex.value - 1);
            }
        }
    }

    // Touch swipe listener for mobile
    let touchStartY = 0;
    let touchStartX = 0;

    function onTouchStart(e: TouchEvent) {
        if (e.touches.length > 0) {
            touchStartY = e.touches[0].clientY;
            touchStartX = e.touches[0].clientX;
        }
    }

    function onTouchEnd(e: TouchEvent) {
        if (window.innerWidth <= 860 || isOverlayOpen()) return;
        if (e.changedTouches.length === 0) return;
        const now = Date.now();
        if (now - lastTransitionTime < COOLDOWN_MS) return;

        const deltaY = touchStartY - e.changedTouches[0].clientY;
        const deltaX = touchStartX - e.changedTouches[0].clientX;

        if (Math.abs(deltaY) > 45 && Math.abs(deltaY) > Math.abs(deltaX)) {
            if (deltaY > 0) {
                if (currentSectionIndex.value < sectionIds.length - 1) {
                    lastTransitionTime = now;
                    goToSection(currentSectionIndex.value + 1);
                }
            } else {
                if (currentSectionIndex.value > 0) {
                    lastTransitionTime = now;
                    goToSection(currentSectionIndex.value - 1);
                }
            }
        }
    }

    // Keyboard navigation (ArrowDown, ArrowUp, PageDown, PageUp, Space)
    function onKeyDown(e: KeyboardEvent) {
        if (window.innerWidth <= 860 || isOverlayOpen()) return;
        const targetTag = (e.target as HTMLElement)?.tagName?.toLowerCase();
        if (targetTag === 'input' || targetTag === 'textarea' || targetTag === 'button' || targetTag === 'a') return;

        const now = Date.now();
        if (now - lastTransitionTime < COOLDOWN_MS) return;

        if (['ArrowDown', 'PageDown', ' '].includes(e.key)) {
            e.preventDefault();
            if (currentSectionIndex.value < sectionIds.length - 1) {
                lastTransitionTime = now;
                goToSection(currentSectionIndex.value + 1);
            }
        } else if (['ArrowUp', 'PageUp'].includes(e.key)) {
            e.preventDefault();
            if (currentSectionIndex.value > 0) {
                lastTransitionTime = now;
                goToSection(currentSectionIndex.value - 1);
            }
        } else if (e.key === 'Home') {
            e.preventDefault();
            lastTransitionTime = now;
            goToSection(0);
        } else if (e.key === 'End') {
            e.preventDefault();
            lastTransitionTime = now;
            goToSection(sectionIds.length - 1);
        }
    }

    // Fallback sync for scrollbar drag (only when not in a programmatic transition)
    function onScroll() {
        if (Date.now() - lastTransitionTime < COOLDOWN_MS) return;

        const vh = window.innerHeight;
        const scrollPos = window.scrollY + vh * 0.45;
        for (let i = sectionIds.length - 1; i >= 0; i--) {
            const el = document.getElementById(sectionIds[i]);
            if (el) {
                const top = el.getBoundingClientRect().top + window.scrollY;
                if (scrollPos >= top) {
                    if (currentSectionIndex.value !== i) {
                        currentSectionIndex.value = i;
                        activeSectionId.value = sectionIds[i];
                        playSectionStory(sectionIds[i]);
                    }
                    break;
                }
            }
        }
    }

    window.addEventListener('wheel', onWheel, { passive: false });
    window.addEventListener('touchstart', onTouchStart, { passive: true });
    window.addEventListener('touchend', onTouchEnd, { passive: true });
    window.addEventListener('keydown', onKeyDown);
    window.addEventListener('scroll', onScroll, { passive: true });

    // Initial section check on mount
    goToSection(0);

    cleanupListeners = () => {
        window.removeEventListener('wheel', onWheel);
        window.removeEventListener('touchstart', onTouchStart);
        window.removeEventListener('touchend', onTouchEnd);
        window.removeEventListener('keydown', onKeyDown);
        window.removeEventListener('scroll', onScroll);
        clearStoryTimeouts();
    };
});

onUnmounted(() => {
    if (cleanupListeners) {
        cleanupListeners();
        cleanupListeners = null;
    }
});
</script>

<style scoped>
.page-home {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    background-color: #ffffff;
    color: #0a0a0a;
}

/* =========================================
   HERO SECTION - DARK THEME
   ========================================= */
.hero-section {
    background-color: #000000;
    color: #ffffff;
    width: 100%;
    min-height: 100vh;
    min-height: 100dvh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding-top: calc(var(--nav-height, 64px) + 1.5rem);
    padding-bottom: 3rem;
    position: relative;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    box-sizing: border-box;
}

.hero-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3rem;
    align-items: center;
    width: 100%;
}

.hero-content {
    text-align: left;
    padding: 2rem 0;
}

/* Hero Title & Random Words Entry Animation */
.hero-title {
    font-size: clamp(3.5rem, 6.5vw, 5.8rem);
    font-weight: 400;
    line-height: 1.16;
    margin-bottom: 2.2rem;
    letter-spacing: -0.02em;
    color: #ffffff;
}

@keyframes wordFadeBlur {
    0% {
        opacity: 0;
        filter: blur(14px);
        transform: translateY(14px) scale(0.96);
    }
    100% {
        opacity: 1;
        filter: blur(0px);
        transform: translateY(0) scale(1);
    }
}

.word-item {
    display: inline-block;
    opacity: 0;
    filter: blur(14px);
    transform: translateY(14px) scale(0.96);
    animation: wordFadeBlur 1.4s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    will-change: opacity, filter, transform;
}

.word-spacer {
    display: inline;
}

.hero-title-br {
    display: block;
}

/* Highlight badge */
.highlight {
    display: inline-block;
    padding: 0 0.4em;
    line-height: 1;
    font-weight: 400;
    margin: 0 0.05em;
    position: relative;
    top: 0.05em;

    /* Gradient Text */
    background: var(--accent-gradient);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
}

.highlight::before {
    content: "";
    position: absolute;
    inset: -2px -4px;
    border-radius: 100px;
    padding: 1px;
    background: var(--accent-gradient);
    -webkit-mask:
        linear-gradient(#fff 0 0) content-box,
        linear-gradient(#fff 0 0);
    -webkit-mask-composite: xor;
    mask:
        linear-gradient(#fff 0 0) content-box,
        linear-gradient(#fff 0 0);
    mask-composite: exclude;
    pointer-events: none;
    box-shadow: 0 0 25px rgba(236, 72, 153, 0.25);
}

/* Subtitle & CTA Staggered Animations */
.hero-subtitle {
    font-size: 1.35rem;
    color: #a1a1aa;
    line-height: 1.6;
    margin-bottom: 2.8rem;
    max-width: 650px;
    font-weight: 400;
    opacity: 0;
    filter: blur(10px);
    transform: translateY(12px);
    animation: wordFadeBlur 1.4s cubic-bezier(0.22, 1, 0.36, 1) 2.0s forwards;
}

.cta-group {
    display: flex;
    gap: 1.5rem;
    align-items: center;
    opacity: 0;
    filter: blur(10px);
    transform: translateY(12px);
    animation: wordFadeBlur 1.4s cubic-bezier(0.22, 1, 0.36, 1) 2.4s forwards;
}

/* Buttons in Dark Hero */
.btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0.85rem 1.8rem;
    border-radius: 2rem;
    font-size: 0.95rem;
    font-weight: 500;
    letter-spacing: 0.02em;
    transition: all 0.3s ease;
    text-decoration: none;
    cursor: pointer;
}

.btn-primary {
    background: #ffffff;
    color: #000000;
    border: 1px solid #ffffff;
}

.btn-primary:hover {
    background: #e4e4e7;
    border-color: #e4e4e7;
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(255, 255, 255, 0.2);
}

.btn-secondary {
    background: transparent;
    color: #ffffff;
    border: 1px solid transparent;
    padding-left: 0;
    padding-right: 0;
    text-decoration: underline;
    text-underline-offset: 4px;
}

.btn-secondary:hover {
    background: var(--accent-gradient);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    text-decoration-color: transparent;
}

/* Hero Image & Animation */
@keyframes imageFadeBlur {
    0% {
        opacity: 0;
        filter: blur(14px);
        transform: scale(0.96);
    }
    100% {
        opacity: 1;
        filter: blur(0px);
        transform: scale(1);
    }
}

.hero-image {
    width: 100%;
    max-width: 580px;
    margin-left: auto;
    position: relative;
    border-radius: 2rem;
    overflow: hidden;
    opacity: 0;
    filter: blur(14px);
    transform: scale(0.96);
    animation: imageFadeBlur 2.2s cubic-bezier(0.22, 1, 0.36, 1) 0.35s forwards;
    transition: transform 0.4s ease;
}

.hero-image:hover {
    transform: scale(1.02);
}

.hero-image img {
    width: 100%;
    height: auto;
    max-height: 78vh;
    object-fit: cover;
    display: block;
    border-radius: 2rem;
}


/* =========================================
   MILESTONES TIMELINE SECTION (100% SCREEN HEIGHT)
   ========================================= */
.milestones-section {
    width: 100%;
    min-height: 100vh;
    min-height: 100dvh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 3rem 0;
    position: relative;
    box-sizing: border-box;
    background-color: #ffffff;
    border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

.milestones-container {
    width: 100%;
    max-width: 100%;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.milestones-header {
    margin-bottom: clamp(0.75rem, 1.8vh, 1.4rem);
    text-align: left;
}

.milestones-title {
    font-size: clamp(2.2rem, 4.5vw, 3.4rem);
    font-weight: 400;
    line-height: 1.15;
    color: #0a0a0a;
    letter-spacing: -0.02em;
    margin-top: 1rem;
}

.pill-badge {
    display: inline-block;
    padding: 0.4rem 1.1rem;
    background: #f4f4f5;
    border: 1px solid #e4e4e7;
    border-radius: 100px;
    font-size: 0.8rem;
    font-weight: 600;
    color: #0a0a0a;
    letter-spacing: 0.06em;
    text-transform: uppercase;
}

.italic-serif {
    font-style: italic;
    font-family: var(--font-display);
}

/* Timeline Horizontal Wrapper - No Horizontal Scroll */
.timeline-wrapper {
    width: 100%;
    overflow: visible;
    padding: 0.5rem 0 1rem;
}

.timeline-container {
    position: relative;
    width: 100%;
    max-width: 100%;
    display: flex;
    align-items: center;
    padding: 1.25rem 0;
    box-sizing: border-box;
}

/* Central Horizontal Line */
.timeline-axis {
    position: absolute;
    left: 20px;
    right: clamp(110px, 11vw, 150px);
    top: 50%;
    transform: translateY(-50%);
    height: 1.5px;
    background-color: #e5e7eb;
    z-index: 1;
}

.timeline-nodes {
    display: flex;
    width: 100%;
    align-items: center;
    justify-content: space-between;
    position: relative;
    z-index: 2;
    gap: clamp(0.5rem, 1.2vw, 1.5rem);
}

/* Individual Milestone Node - Fluid Width */
.timeline-node {
    display: flex;
    flex-direction: column;
    align-items: center;
    position: relative;
    flex: 1 1 0px;
    min-width: 0;
    max-width: 260px;
    height: clamp(340px, 46vh, 390px);
    justify-content: center;
}

/* Center Dot on Axis Line */
.node-dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background-color: #000000;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    z-index: 3;
    transition: transform 0.3s ease, background-color 0.3s ease;
}

.timeline-node:hover .node-dot {
    transform: translate(-50%, -50%) scale(1.4);
}

.node-1:hover .node-dot {
    background-color: #2563eb;
    box-shadow: 0 0 12px rgba(37, 99, 235, 0.5);
}

.node-2:hover .node-dot {
    background-color: #059669;
    box-shadow: 0 0 12px rgba(5, 150, 105, 0.5);
}

.node-3:hover .node-dot {
    background-color: #ea580c;
    box-shadow: 0 0 12px rgba(234, 88, 12, 0.5);
}

.node-4:hover .node-dot {
    background-color: #7c3aed;
    box-shadow: 0 0 12px rgba(124, 58, 237, 0.5);
}

/* Circular Badge with Icon */
.node-badge-wrapper {
    position: absolute;
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 100%;
}

.node-badge-wrapper.top {
    bottom: calc(50% + 5px);
}

.node-badge-wrapper.bottom {
    top: calc(50% + 5px);
}

.connector-line {
    width: 1.5px;
    height: 26px;
    background-color: #e5e7eb;
}

.node-badge {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    border: 1.5px solid #d1d5db;
    background-color: #ffffff;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #0a0a0a;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.04);
    transition: all 0.3s ease;
}

.timeline-node:hover .node-badge {
    transform: scale(1.1);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
}

.node-1:hover .node-badge {
    border-color: #2563eb;
    color: #2563eb;
    box-shadow: 0 8px 24px rgba(37, 99, 235, 0.15);
}

.node-2:hover .node-badge {
    border-color: #059669;
    color: #059669;
    box-shadow: 0 8px 24px rgba(5, 150, 105, 0.15);
}

.node-3:hover .node-badge {
    border-color: #ea580c;
    color: #ea580c;
    box-shadow: 0 8px 24px rgba(234, 88, 12, 0.15);
}

.node-4:hover .node-badge {
    border-color: #7c3aed;
    color: #7c3aed;
    box-shadow: 0 8px 24px rgba(124, 58, 237, 0.15);
}

.node-icon {
    width: 20px;
    height: 20px;
}

/* Text Content */
.node-content {
    position: absolute;
    left: 50%;
    transform: translateX(-50%);
    width: 100%;
    max-width: 255px;
    text-align: center;
    padding: 0 0.25rem;
    box-sizing: border-box;
    z-index: 5;
}

.node-content.top {
    bottom: calc(50% + 18px);
}

.node-content.bottom {
    top: calc(50% + 18px);
}

.node-title {
    font-size: 1.12rem;
    font-weight: 700;
    margin-bottom: 0.25rem;
    font-family: var(--font-sans);
    line-height: 1.25;
    background-clip: text;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    display: inline-block;
    transition: transform 0.3s ease, filter 0.3s ease;
}

.timeline-node:hover .node-title {
    transform: translateY(-2px);
    filter: drop-shadow(0 2px 8px rgba(0, 0, 0, 0.08));
}

/* Gradient Colors for Main Milestones */
.node-1 .node-title {
    background-image: linear-gradient(135deg, #1d4ed8 0%, #0284c7 100%);
}

.node-2 .node-title {
    background-image: linear-gradient(135deg, #047857 0%, #10b981 55%, #84cc16 100%);
}

.node-3 .node-title {
    background-image: linear-gradient(135deg, #c2410c 0%, #ea580c 50%, #f59e0b 100%);
}

.node-4 .node-title {
    background-image: linear-gradient(135deg, #6d28d9 0%, #8b5cf6 50%, #ec4899 100%);
}

.node-sub {
    font-size: 0.78rem;
    color: #6b7280;
    line-height: 1.35;
    font-weight: 400;
}

/* Bottom Executive Summary Section (Utilizing the blank space below timeline) */
.node-bottom-summary {
    position: absolute;
    top: calc(50% + 79px);
    left: 50%;
    transform: translateX(-50%);
    width: 100%;
    max-width: 250px;
    display: flex;
    flex-direction: column;
    align-items: center;
    z-index: 5;
    pointer-events: auto;
}

.summary-connector-stem {
    width: 1.5px;
    height: 8px;
    background-color: #e5e7eb;
    transition: background-color 0.3s ease;
}

.node-2:hover .summary-connector-stem {
    background-color: #059669;
}

.node-4:hover .summary-connector-stem {
    background-color: #7c3aed;
}

.node-summary-card {
    padding: 0.45rem 0.65rem;
    border-radius: 8px;
    background: #ffffff;
    border: 1px solid #e5e7eb;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
    transition: transform 0.3s ease, box-shadow 0.3s ease, border-color 0.3s ease;
    text-align: left;
    box-sizing: border-box;
    width: 100%;
}

.node-2 .node-summary-card {
    background: linear-gradient(180deg, #ffffff 0%, #f0fdf4 100%);
    border-color: #bbf7d0;
}

.node-4 .node-summary-card {
    background: linear-gradient(180deg, #ffffff 0%, #faf5ff 100%);
    border-color: #e9d5ff;
}

.timeline-node:hover .node-summary-card {
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(0, 0, 0, 0.08);
}

.node-2:hover .node-summary-card {
    border-color: #059669;
}

.node-4:hover .node-summary-card {
    border-color: #7c3aed;
}

.node-summary {
    font-size: clamp(0.74rem, 0.8vw, 0.8rem);
    color: #1f2937;
    line-height: 1.4;
    font-weight: 500;
    margin: 0;
    display: flex;
    align-items: flex-start;
    gap: 0.35rem;
}

.summary-bullet {
    font-size: 0.72rem;
    line-height: 1.35;
    flex-shrink: 0;
}

.node-2 .summary-bullet {
    color: #059669;
}

.node-4 .summary-bullet {
    color: #7c3aed;
}

/* Final Node - Big Black Circle */
.timeline-final-node {
    position: relative;
    display: flex;
    align-items: center;
    flex-shrink: 0;
    margin-left: clamp(0.5rem, 1.2vw, 1.5rem);
}

.final-connector-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background-color: #9ca3af;
    position: absolute;
    left: -12px;
    top: 50%;
    transform: translateY(-50%);
    z-index: 4;
}

.big-black-circle-container {
    position: relative;
    width: clamp(170px, 15vw, 220px);
    height: clamp(170px, 15vw, 220px);
    display: flex;
    align-items: center;
    justify-content: center;
}

.big-black-circle {
    width: clamp(130px, 11vw, 172px);
    height: clamp(130px, 11vw, 172px);
    border-radius: 50%;
    background-color: #000000;
    color: #ffffff;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 0.85rem;
    position: relative;
    z-index: 3;
    box-shadow: 0 12px 36px rgba(0, 0, 0, 0.25);
    transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.4s ease;
}

.big-black-circle:hover {
    transform: scale(1.04);
    box-shadow: 0 16px 42px rgba(0, 0, 0, 0.35);
}

.circle-icon {
    width: 24px;
    height: 24px;
    margin-bottom: 0.25rem;
    color: #ffffff;
}

.circle-icon svg {
    width: 100%;
    height: 100%;
}

.circle-badge {
    font-size: 0.58rem;
    letter-spacing: 0.1em;
    font-weight: 600;
    color: #9ca3af;
    text-transform: uppercase;
    margin-bottom: 0.12rem;
}

.circle-title {
    font-size: clamp(1.2rem, 1.4vw, 1.45rem);
    font-weight: 800;
    line-height: 1.1;
    margin-bottom: 0.2rem;
    letter-spacing: 0.03em;
    font-family: var(--font-sans);
    background-image: linear-gradient(135deg, #60a5fa 0%, #c084fc 50%, #f472b6 100%);
    background-clip: text;
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.circle-sub {
    font-size: 0.65rem;
    color: #d1d5db;
    line-height: 1.3;
    max-width: 130px;
}

/* Orbit SVG Arc around Big Black Circle with Continuous Rotation */
.orbit-svg {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: clamp(190px, 17vw, 248px);
    height: clamp(190px, 17vw, 248px);
    pointer-events: none;
    z-index: 2;
    animation: orbitRingSpin 18s linear infinite;
    transform-origin: center center;
    will-change: transform;
}

@keyframes orbitRingSpin {
    from {
        transform: translate(-50%, -50%) rotate(0deg);
    }
    to {
        transform: translate(-50%, -50%) rotate(360deg);
    }
}

.big-black-circle-container:hover .orbit-svg {
    animation-duration: 10s;
}

@media (prefers-reduced-motion: reduce) {
    .orbit-svg {
        animation: none;
    }
}

/* =========================================
   ABOUT STATEMENT SECTION (TRIONN-INSPIRED)
   ========================================= */
.about-statement-section {
    width: 100%;
    min-height: 100vh;
    min-height: 100dvh;
    background-color: #000000;
    color: #ffffff;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 6rem 0;
    position: relative;
    box-sizing: border-box;
    border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.about-statement-container {
    width: 100%;
    max-width: 100%;
    display: flex;
    flex-direction: column;
    gap: 4.5rem;
}

/* Top Area: Label + Big Statement */
.about-top-area {
    display: grid;
    grid-template-columns: 140px 1fr;
    gap: 2rem;
    align-items: start;
}

.about-label {
    font-size: 0.85rem;
    font-weight: 600;
    letter-spacing: 0.16em;
    color: #9ca3af;
    text-transform: uppercase;
    font-family: var(--font-sans);
    padding-top: 0.5rem;
}

.about-headline {
    font-size: clamp(2.2rem, 4.2vw, 3.8rem);
    font-weight: 400;
    line-height: 1.18;
    color: #ffffff;
    letter-spacing: -0.025em;
    font-family: var(--font-sans);
    max-width: 1140px;
}

/* Divider with Registration Cross Mark */
.about-divider-wrapper {
    position: relative;
    width: 100%;
    display: flex;
    align-items: center;
    padding-left: 160px;
    box-sizing: border-box;
}

.about-divider-line {
    width: 100%;
    height: 1px;
    background-color: rgba(255, 255, 255, 0.14);
}

.about-divider-cross {
    position: absolute;
    left: calc(160px + 50%);
    top: 50%;
    transform: translate(-50%, -50%);
    font-size: 1.1rem;
    color: #71717a;
    background-color: #000000;
    padding: 0 0.5rem;
    font-family: monospace, sans-serif;
    line-height: 1;
}

/* Bottom Area: Principles (Left) & Mission/CTA (Right) */
.about-bottom-area {
    display: grid;
    grid-template-columns: 140px 1fr 1fr;
    gap: 2rem;
    align-items: start;
}

.about-spacer {
    /* matches 140px label column */
}

.about-principles {
    font-size: 0.82rem;
    font-weight: 600;
    line-height: 1.7;
    letter-spacing: 0.14em;
    color: #9ca3af;
    text-transform: uppercase;
    font-family: var(--font-sans);
    max-width: 320px;
}

.about-principles p {
    margin: 0;
}

.about-mission-block {
    display: flex;
    flex-direction: column;
    gap: 2.5rem;
    max-width: 520px;
}

.about-mission-text {
    font-size: clamp(1.05rem, 1.35vw, 1.25rem);
    line-height: 1.7;
    color: #d1d5db;
    font-weight: 300;
    font-family: var(--font-sans);
}

.about-cta-link {
    display: inline-flex;
    align-items: center;
    gap: 0.85rem;
    font-size: 0.85rem;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #ffffff;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.35);
    width: fit-content;
    font-family: monospace, var(--font-sans);
    transition: all 0.3s ease;
}

.about-cta-link:hover {
    border-bottom-color: #ffffff;
    color: #ffffff;
}

.about-cta-link .arrow {
    transition: transform 0.3s ease;
}

.about-cta-link:hover .arrow {
    transform: translateX(6px);
}

/* =========================================
   PHILOSOPHY & PERSONAL TOUCH (BLUE LOTUS)
   ========================================= */
.philosophy-lotus-section {
    width: 100%;
    min-height: 100vh;
    min-height: 100dvh;
    background-color: #000000;
    color: #ffffff;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 7rem 0 3rem;
    position: relative;
    box-sizing: border-box;
    overflow: hidden;
    border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.philosophy-lotus-container {
    width: 100%;
    max-width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    min-height: 85vh;
    text-align: center;
    position: relative;
    z-index: 2;
}

.lotus-header {
    display: flex;
    flex-direction: column;
    align-items: center;
    max-width: 640px;
    margin: 0 auto;
}

.lotus-title {
    font-family: var(--font-display);
    font-size: clamp(2.4rem, 4.5vw, 3.6rem);
    font-weight: 500;
    line-height: 1.06;
    color: #ffffff;
    letter-spacing: -0.015em;
    margin-bottom: 1.6rem;
    text-transform: lowercase;
}

.lotus-subtitle {
    font-family: var(--font-sans);
    font-size: clamp(1rem, 1.28vw, 1.18rem);
    line-height: 1.8;
    color: #d4d4d8;
    font-weight: 300;
    max-width: 620px;
    margin: 0 auto;
}

/* 3D Blue Lotus Floating Stage */
.lotus-visual-stage {
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
    max-width: 620px;
    margin-top: 1rem;
}

.lotus-glow-aura {
    position: absolute;
    width: 320px;
    height: 320px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(14, 165, 233, 0.28) 0%, rgba(56, 189, 248, 0.12) 40%, transparent 75%);
    filter: blur(50px);
    top: 45%;
    left: 50%;
    transform: translate(-50%, -50%);
    pointer-events: none;
    z-index: 1;
}

.lotus-flower-img {
    width: 100%;
    max-width: 520px;
    height: auto;
    object-fit: contain;
    position: relative;
    z-index: 2;
    animation: lotusFloat 7s ease-in-out infinite;
    filter: drop-shadow(0 15px 35px rgba(0, 0, 0, 0.9));
    transition: transform 0.5s ease;
}

.lotus-visual-stage:hover .lotus-flower-img {
    transform: translateY(-8px) scale(1.02);
}

@keyframes lotusFloat {
    0%, 100% {
        transform: translateY(0px);
    }
    50% {
        transform: translateY(-12px);
    }
}

@media (max-width: 860px) {
    .milestones-section {
        min-height: auto;
        padding: 5rem 0 4rem;
    }

    .timeline-container {
        flex-direction: column;
        align-items: stretch;
        padding: 1.5rem 0;
    }

    .timeline-axis {
        left: 27px;
        right: auto;
        top: 28px;
        bottom: 80px;
        width: 2px;
        height: auto;
        transform: none;
    }

    .timeline-nodes {
        flex-direction: column;
        align-items: stretch;
        gap: 2.2rem;
    }

    .timeline-node {
        flex-direction: column;
        align-items: flex-start;
        height: auto;
        width: 100%;
        max-width: 100%;
        padding-left: 65px;
        box-sizing: border-box;
        position: relative;
    }

    .node-dot {
        left: 27px;
        top: 27px;
        transform: translate(-50%, -50%);
    }

    .timeline-node:hover .node-dot {
        transform: translate(-50%, -50%) scale(1.4);
    }

    .node-badge-wrapper {
        position: absolute;
        left: 0;
        top: 0;
        bottom: auto;
        width: 54px;
        height: 54px;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .node-badge-wrapper.top,
    .node-badge-wrapper.bottom {
        top: 0;
        bottom: auto;
    }

    .connector-line {
        display: none;
    }

    .node-content.top,
    .node-content.bottom {
        position: static;
        text-align: left;
        width: 100%;
        max-width: 100%;
        padding: 0;
        left: auto;
        transform: none;
    }

    .node-bottom-summary {
        position: static;
        width: 100%;
        max-width: 100%;
        transform: none;
        left: auto;
        top: auto;
        margin-top: 0.6rem;
    }

    .summary-connector-stem {
        display: none;
    }

    .timeline-final-node {
        margin-left: 0;
        margin-top: 2.5rem;
        justify-content: center;
        width: 100%;
    }

    .final-connector-dot {
        display: none;
    }
}

@media (max-width: 768px) {
    .hero-section {
        padding-top: calc(var(--nav-height, 64px) + 1rem);
        padding-bottom: 2.5rem;
        min-height: 100dvh;
    }

    .hero-container {
        grid-template-columns: 1fr;
        gap: 1.5rem;
    }

    .hero-image {
        order: -1;
        max-width: 210px;
        margin: 0 auto;
    }

    .hero-content {
        text-align: center;
        padding: 0;
    }

    .hero-subtitle {
        font-size: 1.05rem;
        margin: 0 auto 1.75rem;
    }

    .cta-group {
        justify-content: center;
        flex-wrap: wrap;
        gap: 1rem 1.5rem;
    }

    .hero-title {
        font-size: clamp(2.15rem, 8.5vw, 3.2rem);
        margin-bottom: 1.25rem;
    }

    .about-statement-section {
        min-height: auto;
        padding: 5rem 0;
    }

    .about-statement-container {
        gap: 3rem;
    }

    .about-top-area {
        grid-template-columns: 1fr;
        gap: 1rem;
    }

    .about-divider-wrapper {
        padding-left: 0;
    }

    .about-divider-cross {
        left: 50%;
    }

    .about-bottom-area {
        grid-template-columns: 1fr;
        gap: 2.5rem;
    }

    .about-spacer {
        display: none;
    }

    .philosophy-lotus-section {
        min-height: auto;
        padding: 5rem 0 3rem;
    }

    .philosophy-lotus-container {
        min-height: auto;
        gap: 2.5rem;
    }

    .lotus-flower-img {
        max-width: 340px;
    }
}

@media (min-width: 861px) {
    .milestones-section.section-screen {
        padding: clamp(1rem, 2vh, 2rem) 0;
    }
    .about-statement-section.section-screen {
        padding: clamp(2.5rem, 4.5vh, 4rem) 0;
    }
    .about-statement-container {
        gap: clamp(1.8rem, 3.5vh, 3.2rem);
    }
    .philosophy-lotus-section.section-screen {
        padding: clamp(2.5rem, 4.5vh, 4rem) 0;
    }
    .philosophy-lotus-container {
        min-height: auto;
        gap: clamp(1.2rem, 2.5vh, 2.2rem);
    }
    .lotus-flower-img {
        max-height: clamp(280px, 42vh, 440px);
        width: auto;
    }
}

@media (prefers-reduced-motion: reduce) {
    .milestones-section *,
    .about-statement-section *,
    .philosophy-lotus-section * {
        animation: none !important;
        opacity: 1 !important;
        filter: none !important;
        transform: none !important;
    }
}
</style>
