<template>
    <div class="page-experience" data-theme="light">
        <div class="container section">
            <!-- Cinematic Header with Atmospheric Eyebrow & Scroll Cue -->
            <div id="experience-intro" class="header">
                <div class="header-eyebrow blur-load">// 02 &bull; CAREER TIMELINE & ARCHITECTURE</div>
                <h1 class="title-large blur-load delay-100">
                    Building <span class="italic-serif">digital products</span> & enterprise scale.
                </h1>
                <div class="header-badge-row blur-load delay-200">
                    <span class="pill-badge">Professional Journey</span>
                    <span class="experience-years-tag">6+ Years &bull; Enterprise Strategy & Engineering</span>
                </div>

                <!-- Subtle Cinematic Scroll Cue -->
                <div class="scroll-cue blur-load delay-300">
                    <span class="scroll-cue-text">SCROLL TO EXPLORE ARCHIVE</span>
                    <div class="scroll-cue-line">
                        <span class="scroll-cue-dot"></span>
                    </div>
                </div>
            </div>

            <!-- Experience List (Deck of 3D Stacking Cards with Atmospheric Lighting) -->
            <div class="experience-list" v-if="resume?.work">
                <section 
                    v-for="(job, index) in resume.work" 
                    :key="index"
                    :id="`job-section-${index}`"
                    class="full-width-card scrolly-card"
                    :class="{ 
                        'is-active-company': activeCompanyIndex === index,
                        'is-passed-company': activeCompanyIndex > index 
                    }"
                    :style="{ 
                        '--card-index': index,
                        '--total-cards': resume.work.length,
                        zIndex: index + 2 
                    }"
                >
                    <!-- Volumetric Atmospheric Backlight Orb -->
                    <div class="card-ambient-glow" :class="`glow-${index}`" aria-hidden="true"></div>

                    <!-- Sticky Card Header with Specular Highlight and Dynamic Progress Bar -->
                    <div class="card-header sticky-header">
                        <div class="header-content">
                            <span class="company-num-badge">0{{ index + 1 }}</span>
                            <h3 class="company-name">{{ job.company }}</h3>
                            <span class="role-badge">{{ job.position }}</span>
                            <span class="status-live-dot" v-if="job.endDate === 'Present'" title="Current Role">
                                <span class="live-dot-ping"></span>
                                <span class="live-dot-core"></span>
                            </span>
                        </div>
                        <div class="header-right">
                            <span class="period">{{ job.startDate }} — {{ job.endDate }}</span>
                            <span class="location-tag" v-if="job.location">{{ job.location }} &bull; {{ job.company.toLowerCase().includes('accenture') ? 'Enterprise Advisory' : 'Data & Cloud Engineering' }}</span>
                        </div>

                        <!-- Scrollytelling Progress Bar for this Company -->
                        <div class="card-progress-track">
                            <div 
                                class="card-progress-bar" 
                                :style="{ width: `${cardProgressMap[index] || 0}%` }"
                            ></div>
                        </div>
                    </div>

                    <div class="card-content">
                        <!-- Monumental Ghost Epoch Watermark in Background -->
                        <div class="ghost-watermark" aria-hidden="true">
                            <span>{{ getCompanyWatermark(job.company) }}</span>
                        </div>

                        <!-- Nested Categories Grid (Cinematic Bento Artifacts) -->
                        <div class="categories-grid">
                            <div 
                                class="category-card scrolly-category" 
                                v-for="(cat, cIndex) in job.categories" 
                                :key="cIndex"
                                :id="`cat-${index}-${cIndex}`"
                                @mousemove="handleCardMouseMove"
                            >
                                <!-- Category Header with Index Badge -->
                                <div class="category-header-wrap">
                                    <div>
                                        <span class="category-pillar-label">PILLAR 0{{ cIndex + 1 }}</span>
                                        <h4 class="category-title">{{ cat.name }}</h4>
                                    </div>
                                    <span class="category-number">0{{ cIndex + 1 }}</span>
                                </div>

                                <!-- Hero Impact Metric Chip -->
                                <div 
                                    class="category-hero-metric" 
                                    v-if="getCategoryMeta(job.company, cat.name).heroMetric"
                                >
                                    <span class="metric-icon">&diams;</span>
                                    <span class="metric-text">{{ getCategoryMeta(job.company, cat.name).heroMetric }}</span>
                                </div>

                                <!-- Category Bullet Items -->
                                <ul class="category-items">
                                    <li 
                                        v-for="(item, i) in cat.items" 
                                        :key="i"
                                        class="category-item-li"
                                        :style="{ transitionDelay: `${i * 60}ms` }"
                                    >
                                        {{ item }}
                                    </li>
                                </ul>

                                <!-- Micro Tech-Stack Ribbon Chips -->
                                <div 
                                    class="category-tech-ribbon"
                                    v-if="getCategoryMeta(job.company, cat.name).techTags?.length"
                                >
                                    <span 
                                        v-for="tech in getCategoryMeta(job.company, cat.name).techTags" 
                                        :key="tech"
                                        class="tech-chip"
                                    >
                                        {{ tech }}
                                    </span>
                                </div>
                            </div>
                        </div>
                    </div>
                </section>
            </div>

            <!-- Skills Section (Technical Arsenal Command Matrix) -->
            <div id="experience-skills" class="skills-section" v-if="resume?.skills">
                <div class="skills-header">
                    <span class="skills-eyebrow blur-load">// 03 &bull; CAPABILITY MATRIX</span>
                    <h2 class="section-title blur-load delay-100">Technical <span class="italic-serif">Arsenal</span></h2>
                </div>
                <div class="skills-grid">
                    <div class="skill-card blur-load" v-for="(category, index) in skillCategories" :key="index"
                        :style="{ transitionDelay: `${index * 100}ms` }">
                        <div class="skill-title-block">
                            <span class="skill-idx">0{{ index + 1 }}</span>
                            <h3 class="skill-title">{{ category.title }}</h3>
                        </div>
                        <div class="skill-tags">
                            <span class="skill-pill" v-for="skill in category.items" :key="skill">{{ skill }}</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
const { resume } = useResume();

useHead({
    title: 'Experience | Pushkar Patil',
    meta: [
        {
            name: 'description',
            content: 'Enterprise technology strategy, FinOps, cloud architecture, and data engineering experience at Accenture Strategy and Deloitte USI.'
        }
    ]
});
const isMobile = ref(false);

const activeCompanyIndex = ref(0);
const cardProgressMap = ref<Record<number, number>>({});

const skillCategories = computed(() => {
    if (!resume.value?.skills) return [];
    return [
        { title: 'Languages & Software', items: resume.value.skills.languagesAndSoftwares },
        { title: 'Frameworks & Libraries', items: resume.value.skills.frameworksAndLibraries },
        { title: 'Cloud Services', items: resume.value.skills.cloudServices },
        { title: 'SDLC & Tools', items: resume.value.skills.sdlc }
    ];
});

interface CategoryMetadata {
    heroMetric?: string;
    techTags?: string[];
}

function getCompanyWatermark(company: string): string {
    const comp = company.toLowerCase();
    if (comp.includes('accenture')) return 'STRATEGY';
    if (comp.includes('deloitte')) return 'CLOUD ARCH';
    return company.toUpperCase();
}

function getCategoryMeta(company: string, categoryName: string): CategoryMetadata {
    const comp = company.toLowerCase();
    const cat = categoryName.toLowerCase();

    if (comp.includes('accenture')) {
        if (cat.includes('platform')) {
            return {
                heroMetric: '80% Ingestion Time Saved',
                techTags: ['Databricks', 'IBM Apptio', 'SAP', 'GCP', 'Azure API']
            };
        }
        if (cat.includes('strategy') || cat.includes('finops')) {
            return {
                heroMetric: '~$100M/mo Governed · $5M Saved',
                techTags: ['TBM Framework', 'FinOps', '64 Apps', 'Unit Economics']
            };
        }
        if (cat.includes('gen ai') || cat.includes('innovation')) {
            return {
                heroMetric: 'GenAI Copilot PoC · 80% Faster QA',
                techTags: ['Copilot PoC', 'Data Quality Testing', 'Python']
            };
        }
        if (cat.includes('data ops') || cat.includes('operations')) {
            return {
                heroMetric: '66% Runtime Reduction',
                techTags: ['Global ELT', 'Cross-Geo Sync', 'Data Pipelines']
            };
        }
    }

    if (comp.includes('deloitte')) {
        if (cat.includes('data engineering')) {
            return {
                heroMetric: '$20M Client Savings · 66% Faster ETL',
                techTags: ['AWS Redshift', 'S3 Lakehouse', 'Pharmacovigilance']
            };
        }
        if (cat.includes('cloud')) {
            return {
                heroMetric: '50% Infra Cost Cut · 3x Revenue Impact',
                techTags: ['AWS Glue', 'Lakehouse', 'EC2 Microservices']
            };
        }
        if (cat.includes('development')) {
            return {
                heroMetric: '80% Dev Velocity Boost',
                techTags: ['Python Core', 'EDA Services', 'Reusable Framework']
            };
        }
        if (cat.includes('automation')) {
            return {
                heroMetric: '75% Test Time Reduction',
                techTags: ['Web Engine', 'Automated QA', 'CI/CD']
            };
        }
    }

    return {};
}

function handleCardMouseMove(e: MouseEvent) {
    const target = e.currentTarget as HTMLElement;
    if (!target) return;
    const rect = target.getBoundingClientRect();
    const x = e.clientX - rect.left;
    const y = e.clientY - rect.top;
    target.style.setProperty('--mouse-x', `${x}px`);
    target.style.setProperty('--mouse-y', `${y}px`);
}

let scrollRaf: number | null = null;

function handleScroll() {
    if (scrollRaf) return;
    scrollRaf = requestAnimationFrame(() => {
        scrollRaf = null;
        updateScrollytellingState();
    });
}

function updateScrollytellingState() {
    if (!resume.value?.work) return;

    const navHeight = 64;
    const vh = window.innerHeight;
    const triggerLine = navHeight + 100;
    const stickyTop = navHeight + 12;

    // Track Work Cards
    resume.value.work.forEach((_, idx) => {
        const el = document.getElementById(`job-section-${idx}`);
        if (!el) return;
        const rect = el.getBoundingClientRect();

        // Calculate progress as next card ascends over this one
        const nextEl = document.getElementById(`job-section-${idx + 1}`) || document.getElementById('experience-skills');
        if (nextEl) {
            const nextRect = nextEl.getBoundingClientRect();
            const totalDistance = vh - stickyTop;
            const distanceCovered = vh - nextRect.top;
            const progress = Math.min(100, Math.max(0, Math.round((distanceCovered / totalDistance) * 100)));
            cardProgressMap.value[idx] = progress;
        } else {
            cardProgressMap.value[idx] = 100;
        }

        // Determine active company
        if (rect.top <= triggerLine && rect.bottom > triggerLine) {
            activeCompanyIndex.value = idx;
        }
    });
}

let categoryObserver: IntersectionObserver | null = null;

function setupCategoryObserver() {
    if (typeof window === 'undefined' || !('IntersectionObserver' in window)) return;

    const options = {
        root: null,
        rootMargin: '0px 0px -10% 0px',
        threshold: 0.15
    };

    categoryObserver = new IntersectionObserver((entries) => {
        entries.forEach((entry) => {
            if (entry.isIntersecting) {
                entry.target.classList.add('is-revealed');
            }
        });
    }, options);

    const catElements = document.querySelectorAll('.scrolly-category');
    catElements.forEach((el) => categoryObserver?.observe(el));
}

function checkMobile() {
    isMobile.value = window.innerWidth <= 768;
}

onMounted(() => {
    checkMobile();
    window.addEventListener('resize', checkMobile);
    window.addEventListener('scroll', handleScroll, { passive: true });
    
    nextTick(() => {
        setupCategoryObserver();
        updateScrollytellingState();
    });
});

onUnmounted(() => {
    window.removeEventListener('resize', checkMobile);
    window.removeEventListener('scroll', handleScroll);
    if (categoryObserver) {
        categoryObserver.disconnect();
        categoryObserver = null;
    }
    if (scrollRaf) {
        cancelAnimationFrame(scrollRaf);
    }
});
</script>

<style scoped>
.page-experience {
    width: 100%;
    min-height: 100vh;
    padding-top: var(--nav-height);
    background-color: var(--bg-primary);
    color: var(--text-primary);
    position: relative;
    padding-bottom: 5rem;
}

.section {
    position: relative;
    z-index: 1;
    width: 100%;
    max-width: none;
    margin: 0;
    padding: 0;
}

/* =========================================
   CINEMATIC INTRO HEADER
   ========================================= */
.header {
    height: 60vh;
    min-height: 480px;
    margin-bottom: 3rem;
    padding-left: 10rem;
    padding-right: 2rem;
    text-align: left;
    max-width: 100%;
    margin-left: auto;
    margin-right: auto;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    position: relative;
}

.header-eyebrow {
    font-family: var(--font-sans);
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.16em;
    color: rgba(0, 0, 0, 0.45);
    margin-bottom: 1.5rem;
    text-transform: uppercase;
}

.title-large {
    font-family: var(--font-sans);
    font-size: clamp(3rem, 6vw, 5.5rem);
    color: #000;
    line-height: 1.1;
    margin-bottom: 1.8rem;
    font-weight: 300;
    max-width: 1100px;
}

.italic-serif {
    font-family: var(--font-display);
    font-style: italic;
    font-weight: 400;
}

.header-badge-row {
    display: flex;
    align-items: center;
    gap: 1.2rem;
    flex-wrap: wrap;
}

.pill-badge {
    display: inline-block;
    padding: 0.75rem 1.5rem;
    background: #000;
    border: 1px solid rgba(0, 0, 0, 0.1);
    border-radius: 100px;
    font-family: var(--font-sans);
    font-size: 0.9rem;
    color: #fff;
    letter-spacing: 0.02em;
}

.experience-years-tag {
    font-family: var(--font-sans);
    font-size: 0.85rem;
    color: rgba(0, 0, 0, 0.55);
    font-weight: 500;
    letter-spacing: 0.03em;
}

/* Subtle Kinetic Scroll Cue */
.scroll-cue {
    margin-top: 3.5rem;
    display: flex;
    align-items: center;
    gap: 1.2rem;
}

.scroll-cue-text {
    font-family: var(--font-sans);
    font-size: 0.72rem;
    letter-spacing: 0.18em;
    font-weight: 600;
    color: rgba(0, 0, 0, 0.45);
}

.scroll-cue-line {
    width: 50px;
    height: 1px;
    background: rgba(0, 0, 0, 0.15);
    position: relative;
    overflow: hidden;
}

.scroll-cue-dot {
    position: absolute;
    top: 0;
    left: 0;
    width: 16px;
    height: 1px;
    background: #000;
    animation: scrollCueSweep 2.2s infinite ease-in-out;
}

@keyframes scrollCueSweep {
    0% { transform: translateX(-16px); opacity: 0; }
    40% { opacity: 1; }
    100% { transform: translateX(50px); opacity: 0; }
}

/* =========================================
   3D SCROLLYTELLING EXPERIENCE LIST & CARDS
   ========================================= */
.experience-list {
    display: flex;
    flex-direction: column;
    width: 100%;
    position: relative;
    padding-bottom: 8rem;
}

.full-width-card {
    width: 100%;
    background: #0a0a0c;
    border-radius: 32px;
    overflow: hidden;
    position: sticky;
    top: calc(var(--nav-height, 64px) + 12px);
    box-shadow: 0 -25px 70px rgba(0, 0, 0, 0.9), 0 30px 80px -10px rgba(0, 0, 0, 0.8);
    border: 1px solid rgba(255, 255, 255, 0.1);
    margin-bottom: 22vh;
    padding-bottom: 0.5rem;
    transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1),
                filter 0.6s cubic-bezier(0.16, 1, 0.3, 1), 
                opacity 0.6s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: transform, filter, opacity;
}

/* Specular Hairline Top Highlight */
.full-width-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 8%;
    right: 8%;
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.5), transparent);
    z-index: 25;
    pointer-events: none;
}

/* Subtle Specular Bottom Highlight */
.full-width-card::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 12%;
    right: 12%;
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.15), transparent);
    z-index: 25;
    pointer-events: none;
}

.full-width-card:last-child {
    margin-bottom: 0;
    border-radius: 32px;
    padding-bottom: 1.5rem;
}

/* Stacking depth effect when the next card slides up */
.full-width-card.is-passed-company {
    transform: scale(0.96) translateY(-16px);
    filter: brightness(0.6) blur(0.5px);
    opacity: 0.75;
}

.full-width-card.is-active-company {
    transform: scale(1) translateY(0);
    filter: brightness(1) blur(0px);
    opacity: 1;
}

/* Volumetric Atmospheric Backlights */
.card-ambient-glow {
    position: absolute;
    top: -50px;
    right: -50px;
    width: 550px;
    height: 550px;
    border-radius: 9999px;
    filter: blur(140px);
    pointer-events: none;
    z-index: 0;
    opacity: 0.12;
    transition: opacity 0.8s ease;
}

/* Company 0: Accenture - Twilight Azure Glow */
.glow-0 {
    background: radial-gradient(circle, #3b82f6 0%, #6366f1 45%, transparent 75%);
}

/* Company 1: Deloitte - Deep Emerald Glow */
.glow-1 {
    background: radial-gradient(circle, #10b981 0%, #06b6d4 45%, transparent 75%);
}

.glow-2 {
    background: radial-gradient(circle, #a855f7 0%, #ec4899 45%, transparent 75%);
}

/* Sticky Card Header */
.card-header {
    background: rgba(10, 10, 12, 0.94);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    padding: 1.25rem 3rem;
    min-height: 68px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 20;
    transition: all 0.3s ease;
}

.header-content {
    display: flex;
    align-items: center;
    gap: 1.2rem;
    flex-wrap: wrap;
}

.company-num-badge {
    font-family: var(--font-sans);
    font-size: 0.82rem;
    font-weight: 700;
    color: rgba(255, 255, 255, 0.5);
    letter-spacing: 0.06em;
    padding: 0.22rem 0.65rem;
    border-radius: 9999px;
    background: rgba(255, 255, 255, 0.06);
    border: 1px solid rgba(255, 255, 255, 0.1);
}

.company-name {
    font-family: var(--font-display);
    font-size: 2.25rem;
    color: #fff;
    margin: 0;
    letter-spacing: -0.01em;
}

.role-badge {
    background: rgba(255, 255, 255, 0.08);
    padding: 0.38rem 1rem;
    border-radius: 50px;
    font-size: 0.88rem;
    color: rgba(255, 255, 255, 0.92);
    font-family: var(--font-sans);
    border: 1px solid rgba(255, 255, 255, 0.1);
}

/* Pulsing Live Dot for Current Role */
.status-live-dot {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 10px;
    height: 10px;
    margin-left: -0.5rem;
}

.live-dot-ping {
    position: absolute;
    width: 100%;
    height: 100%;
    border-radius: 9999px;
    background-color: #10b981;
    opacity: 0.75;
    animation: livePing 1.5s cubic-bezier(0, 0, 0.2, 1) infinite;
}

.live-dot-core {
    position: relative;
    display: inline-block;
    width: 8px;
    height: 8px;
    border-radius: 9999px;
    background-color: #10b981;
}

@keyframes livePing {
    75%, 100% {
        transform: scale(2.2);
        opacity: 0;
    }
}

.header-right {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 0.25rem;
}

.period {
    font-family: var(--font-sans);
    color: rgba(255, 255, 255, 0.85);
    font-size: 1.05rem;
    font-weight: 400;
}

.location-tag {
    font-family: var(--font-sans);
    font-size: 0.8rem;
    color: rgba(255, 255, 255, 0.45);
    letter-spacing: 0.05em;
    text-transform: uppercase;
}

/* Scrollytelling Progress Bar along bottom of Sticky Header */
.card-progress-track {
    position: absolute;
    bottom: 0;
    left: 0;
    width: 100%;
    height: 2px;
    background: rgba(255, 255, 255, 0.08);
    overflow: hidden;
}

.card-progress-bar {
    height: 100%;
    background: linear-gradient(90deg, rgba(255, 255, 255, 0.4) 0%, #ffffff 100%);
    box-shadow: 0 0 10px rgba(255, 255, 255, 0.6);
    transition: width 0.1s linear;
}

.card-content {
    padding: 1.75rem 3rem 2.25rem;
    background: #0a0a0c;
    position: relative;
}

/* Monumental Ghost Epoch Watermark */
.ghost-watermark {
    position: absolute;
    right: 2.5rem;
    bottom: 1.5rem;
    font-family: var(--font-display);
    font-style: italic;
    font-size: clamp(4.5rem, 11vw, 10rem);
    font-weight: 700;
    color: #ffffff;
    opacity: 0.025;
    line-height: 0.85;
    pointer-events: none;
    user-select: none;
    z-index: 0;
    white-space: nowrap;
    letter-spacing: -0.04em;
    overflow: hidden;
}

/* =========================================
   CINEMATIC BENTO ARTIFACTS
   ========================================= */
.categories-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.25rem;
    padding: 0;
    position: relative;
    z-index: 1;
}

.category-card {
    background: rgba(255, 255, 255, 0.035);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 20px;
    padding: 1.45rem 1.75rem;
    transition: transform 0.5s cubic-bezier(0.16, 1, 0.3, 1),
                background 0.3s ease,
                border-color 0.3s ease,
                opacity 0.6s cubic-bezier(0.16, 1, 0.3, 1),
                filter 0.6s cubic-bezier(0.16, 1, 0.3, 1);
    height: 100%;
    display: flex;
    flex-direction: column;
    position: relative;
    overflow: hidden;
    /* Scrollytelling Progressive Reveal */
    opacity: 0.3;
    transform: translateY(16px);
    filter: blur(4px);
}

/* Interactive Cursor Radial Reflection */
.category-card::after {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(
        350px circle at var(--mouse-x, 50%) var(--mouse-y, 50%),
        rgba(255, 255, 255, 0.07),
        transparent 70%
    );
    opacity: 0;
    transition: opacity 0.3s ease;
    pointer-events: none;
    border-radius: inherit;
}

.category-card:hover::after {
    opacity: 1;
}

.category-card.is-revealed {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0px);
}

.category-card:hover {
    background: rgba(255, 255, 255, 0.065);
    border-color: rgba(255, 255, 255, 0.18);
    transform: translateY(-2px);
}

.category-header-wrap {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    margin-bottom: 0.75rem;
}

.category-pillar-label {
    font-family: var(--font-sans);
    font-size: 0.7rem;
    font-weight: 700;
    letter-spacing: 0.16em;
    color: rgba(255, 255, 255, 0.45);
    display: block;
    margin-bottom: 0.25rem;
}

.category-title {
    font-family: var(--font-sans);
    font-size: 1.32rem;
    color: #fff;
    margin: 0;
    font-weight: 600;
}

.category-number {
    font-family: var(--font-sans);
    font-size: 0.78rem;
    font-weight: 600;
    color: rgba(255, 255, 255, 0.35);
    letter-spacing: 0.05em;
    padding: 0.22rem 0.65rem;
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 9999px;
}

/* Hero Impact Metric Chip */
.category-hero-metric {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.35rem 0.8rem;
    background: rgba(255, 255, 255, 0.07);
    border: 1px solid rgba(255, 255, 255, 0.14);
    border-radius: 8px;
    margin-bottom: 0.9rem;
    width: fit-content;
}

.category-hero-metric .metric-icon {
    color: rgba(255, 255, 255, 0.75);
    font-size: 0.75rem;
}

.category-hero-metric .metric-text {
    font-family: var(--font-sans);
    font-size: 0.82rem;
    font-weight: 600;
    color: #ffffff;
    letter-spacing: 0.02em;
}

.category-items {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 0.65rem;
    flex-grow: 1;
}

.category-items li {
    font-family: var(--font-sans);
    font-size: 0.92rem;
    color: rgba(255, 255, 255, 0.86);
    line-height: 1.55;
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.06);
    border-radius: 12px;
    padding: 0.8rem 1.1rem;
    transition: transform 0.25s ease, background 0.25s ease, border-color 0.25s ease;
}

.category-items li:hover {
    transform: translateY(-2px);
    background: rgba(255, 255, 255, 0.08);
    border-color: rgba(255, 255, 255, 0.14);
}

.category-items li::before {
    display: none;
}

/* Micro Tech-Stack Ribbon */
.category-tech-ribbon {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem;
    margin-top: 0.9rem;
    padding-top: 0.8rem;
    border-top: 1px solid rgba(255, 255, 255, 0.07);
}

.tech-chip {
    font-family: var(--font-sans);
    font-size: 0.72rem;
    color: rgba(255, 255, 255, 0.6);
    background: rgba(255, 255, 255, 0.04);
    border: 1px solid rgba(255, 255, 255, 0.07);
    padding: 0.22rem 0.6rem;
    border-radius: 6px;
    letter-spacing: 0.02em;
    transition: all 0.2s ease;
}

.tech-chip:hover {
    color: #ffffff;
    background: rgba(255, 255, 255, 0.1);
    border-color: rgba(255, 255, 255, 0.16);
}

/* =========================================
   SKILLS SECTION (COMMAND MATRIX)
   ========================================= */
.skills-section {
    margin-top: 5rem;
    padding: 0 2rem;
    max-width: 1400px;
    margin-left: auto;
    margin-right: auto;
}

.skills-header {
    margin-bottom: 4rem;
}

.skills-eyebrow {
    font-family: var(--font-sans);
    font-size: 0.8rem;
    font-weight: 600;
    letter-spacing: 0.15em;
    color: rgba(0, 0, 0, 0.45);
    display: block;
    margin-bottom: 1rem;
    text-transform: uppercase;
}

.section-title {
    font-family: var(--font-sans);
    font-size: 3rem;
    color: #000;
    margin: 0;
    text-align: left;
}

.skills-grid {
    display: flex;
    flex-direction: column;
    gap: 3rem;
}

.skill-card {
    display: flex;
    align-items: flex-start;
    padding-bottom: 3rem;
    border-bottom: 1px solid rgba(0, 0, 0, 0.08);
    background: transparent;
    border-radius: 0;
    padding: 0 0 3rem 0;
}

.skill-card:last-child {
    border-bottom: none;
}

.skill-title-block {
    width: 32%;
    flex-shrink: 0;
    padding-right: 2rem;
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
}

.skill-idx {
    font-family: var(--font-sans);
    font-size: 0.78rem;
    font-weight: 700;
    color: rgba(0, 0, 0, 0.35);
    letter-spacing: 0.06em;
}

.skill-title {
    font-family: var(--font-display);
    font-size: 1.8rem;
    color: #000;
    margin: 0;
}

.skill-tags {
    display: flex;
    flex-wrap: wrap;
    gap: 0.8rem;
    width: 68%;
}

.skill-pill {
    font-family: var(--font-sans);
    font-size: 0.95rem;
    color: rgba(0, 0, 0, 0.82);
    background: transparent;
    border: 1px solid rgba(0, 0, 0, 0.18);
    padding: 0.6rem 1.4rem;
    border-radius: 100px;
    transition: all 0.25s ease;
}

.skill-pill:hover {
    background: #000;
    color: #fff;
    border-color: #000;
    transform: translateY(-2px);
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.15);
}

/* =========================================
   RESPONSIVE ADJUSTMENTS
   ========================================= */
@media (max-width: 1024px) {
    .header {
        padding-left: 3rem;
        padding-right: 2rem;
    }

    .card-header {
        padding: 1.1rem 2.2rem;
    }

    .company-name {
        font-size: 2rem;
    }

    .card-content {
        padding: 1.5rem 2.2rem 2rem;
    }

    .categories-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 1.1rem;
    }

    .category-card {
        padding: 1.25rem 1.45rem;
    }

    .category-title {
        font-size: 1.22rem;
    }

    .category-items li {
        font-size: 0.88rem;
        padding: 0.7rem 0.95rem;
    }
}

/* Height-adaptive tuning for laptop displays / short viewports */
@media (max-height: 780px) {
    .full-width-card {
        top: calc(var(--nav-height, 64px) + 6px);
        margin-bottom: 16vh;
    }

    .card-header {
        padding: 0.9rem 2.2rem;
        min-height: 58px;
    }

    .company-name {
        font-size: 1.95rem;
    }

    .card-content {
        padding: 1.25rem 2.2rem 1.75rem;
    }

    .categories-grid {
        gap: 0.95rem;
    }

    .category-card {
        padding: 1.15rem 1.35rem;
        border-radius: 16px;
    }

    .category-header-wrap {
        margin-bottom: 0.55rem;
    }

    .category-title {
        font-size: 1.18rem;
    }

    .category-hero-metric {
        padding: 0.28rem 0.7rem;
        margin-bottom: 0.65rem;
    }

    .category-hero-metric .metric-text {
        font-size: 0.76rem;
    }

    .category-items {
        gap: 0.5rem;
    }

    .category-items li {
        padding: 0.6rem 0.9rem;
        font-size: 0.86rem;
        line-height: 1.45;
    }

    .category-tech-ribbon {
        margin-top: 0.65rem;
        padding-top: 0.6rem;
        gap: 0.35rem;
    }

    .tech-chip {
        font-size: 0.68rem;
        padding: 0.18rem 0.5rem;
    }
}

@media (max-width: 768px) {
    .header {
        height: auto;
        min-height: 380px;
        padding-left: 1.25rem;
        padding-right: 1.25rem;
        padding-top: 2rem;
        margin-bottom: 2rem;
    }

    .full-width-card {
        position: relative !important;
        top: auto !important;
        border-radius: 24px 24px 0 0;
        padding-bottom: 2rem;
        margin-bottom: 2rem !important;
        transform: none !important;
    }

    .card-header {
        padding: 1.5rem 1.25rem;
        flex-direction: column;
        align-items: flex-start;
        gap: 1rem;
    }

    .header-content {
        flex-direction: column;
        align-items: flex-start;
        gap: 0.5rem;
    }

    .header-right {
        align-items: flex-start;
    }

    .card-content {
        padding: 2rem 1rem;
    }

    .title-large {
        font-size: 2.8rem;
    }

    .company-name {
        font-size: 2rem;
    }

    .categories-grid {
        grid-template-columns: 1fr;
        padding: 0 0.5rem;
    }

    .ghost-watermark {
        display: none;
    }

    .skills-section {
        padding: 0 1rem;
        margin-top: 5rem;
    }

    .section-title {
        font-size: 2.5rem;
        margin-bottom: 2rem;
    }

    .skill-card {
        flex-direction: column;
        gap: 1.5rem;
        padding-bottom: 2rem;
    }

    .skill-title-block {
        width: 100%;
        padding-right: 0;
    }

    .skill-tags {
        width: 100%;
    }
}
</style>
