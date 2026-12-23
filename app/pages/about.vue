<template>
    <div class="page-about" data-theme="light">
        <!-- 1. Hero Section (Pitch Black Background, Dark Theme) -->
        <section class="about-hero-section" data-theme="dark">
            <div class="container hero-container">
                <!-- Header -->
                <div class="header">
                    <h1 class="title-large story-step story-slide-blur">Hey, I am <span class="italic-serif name-gradient">Pushkar</span>.</h1>
                    <div class="pill-badge story-step story-fade-blur">Story & Background</div>
                </div>

                <!-- Overlapping Hero Stage: Portrait Photo Card + Overlapping Yellow Landscape Card -->
                <div class="hero-overlap-stage">
                    <!-- Portrait Photo Card (In Front) -->
                    <div class="photo-card-portrait story-step story-slide-blur">
                        <img src="/pushkar-portrait.jpg" alt="Pushkar Patil" class="photo-portrait-img" />
                    </div>

                    <!-- Yellow Landscape Card (Overlaps Backward) -->
                    <div class="card-landscape-yellow story-step story-slide-blur">
                        <div class="yellow-card-inner">
                            <span class="yellow-card-label">ABOUT ME</span>
                            <p class="about-paraphrased-text">
                                {{ aboutMeSummary }}
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Connect Cards Row -->
                <div class="connect-cards-container">
                    <div class="connect-cards-row">
                        <!-- Email -->
                        <div class="connect-card-wrapper story-step story-slide-up">
                            <a :href="`mailto:${resume?.basics?.email}`" class="connect-card">
                                <div class="card-dot blue"></div>
                                <div class="card-info">
                                    <span class="card-title">Email</span>
                                    <span class="card-desc">Drop me a line</span>
                                </div>
                                <div class="card-arrow">↗</div>
                            </a>
                        </div>

                        <!-- LinkedIn -->
                        <div v-if="resume?.basics?.profiles?.find(p => p.network.toLowerCase() === 'linkedin')"
                            class="connect-card-wrapper story-step story-slide-up">
                            <a :href="resume?.basics?.profiles?.find(p => p.network.toLowerCase() === 'linkedin')?.url"
                                target="_blank" rel="noopener noreferrer" class="connect-card">
                                <div class="card-dot blue"></div>
                                <div class="card-info">
                                    <span class="card-title">LinkedIn</span>
                                    <span class="card-desc">Let's connect</span>
                                </div>
                                <div class="card-arrow">↗</div>
                            </a>
                        </div>

                        <!-- GitHub -->
                        <div v-if="resume?.basics?.profiles?.find(p => p.network.toLowerCase() === 'github')"
                            class="connect-card-wrapper story-step story-slide-up">
                            <a :href="resume?.basics?.profiles?.find(p => p.network.toLowerCase() === 'github')?.url"
                                target="_blank" rel="noopener noreferrer" class="connect-card">
                                <div class="card-dot pink"></div>
                                <div class="card-info">
                                    <span class="card-title">GitHub</span>
                                    <span class="card-desc">Check my code</span>
                                </div>
                                <div class="card-arrow">↗</div>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 2. Projects Section (Full Width of Screen, Dark) -->
        <section class="projects-section" data-theme="dark">
            <div class="projects-container">
                <div class="projects-header story-step story-fade-blur">
                    <span class="projects-label">PROJECTS</span>
                    <NuxtLink to="/projects" class="projects-view-all">
                        View All <span class="arrow">&rarr;</span>
                    </NuxtLink>
                </div>

                <div class="projects-list" v-if="topProjects.length > 0">
                    <NuxtLink v-for="(project, index) in topProjects" :key="index" to="/projects"
                        class="project-row story-step story-slide-blur">
                        <div class="project-left">
                            <span class="project-number">{{ String(index + 1).padStart(2, '0') }}</span>
                            <h3 class="project-title">{{ project.name }}</h3>
                        </div>
                        <div class="project-right">
                            <p class="project-desc">{{ project.description }}</p>
                        </div>
                    </NuxtLink>
                </div>

                <!-- Explore Others Button -->
                <div class="projects-explore-container story-step story-slide-up">
                    <NuxtLink to="/projects" class="btn-explore-others">
                        <span>Explore Others</span>
                        <span class="btn-explore-arrow">&rarr;</span>
                    </NuxtLink>
                </div>
            </div>
        </section>

        <!-- 3. How I Work Section (Sticky Scrollytelling Stack - Light Theme) -->
        <section class="principles-section" data-theme="light">
            <div class="principles-container">
                <!-- Sticky Header with Label and Dynamic Number Counter -->
                <div class="principles-label-wrapper" :style="{ '--card-count': principles.length }">
                    <div class="principles-sticky-header">
                        <p class="principles-label story-step story-fade-blur">How I work</p>
                        <div class="principles-num-wrapper story-step story-slide-blur">
                            <span class="principles-num-fixed">0</span>
                            <div class="principles-num-roller">
                                <div class="principles-num-strip" :style="{ transform: `translateY(-${activeCardIndex * 25}%)` }">
                                    <span v-for="n in principles.length" :key="n" class="principles-num-digit">{{ n }}</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Stacked Sticky Cards -->
                <div class="principles-cards-wrapper">
                    <div v-for="(card, index) in principles" :key="index"
                        :ref="(el) => setCardRef(el, index)"
                        class="principles-card"
                        :class="{ 'is-active': activeCardIndex === index }"
                        :style="{ zIndex: index + 1 }">
                        <div class="principles-card-inner">
                            <h3 class="principles-title">{{ card.title }}</h3>
                            <p class="principles-body">{{ card.body }}</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- 4. Education Section (Sticky Cards - Light Theme) -->
        <section class="education-outer-section" data-theme="light">
            <div class="container section">
                <div class="education-section">
                    <h2 class="section-title story-step story-slide-blur">Education <span class="italic-serif">& Alma Mater</span></h2>
                    <div class="education-stack">
                        <div v-for="(edu, index) in resume?.education" :key="index" class="education-card story-step story-slide-up"
                            :style="getCardStyle(index, edu.institution)">
                            <div class="card-content">
                                <div class="edu-header">
                                    <h3 class="edu-institution">{{ edu.institution }}</h3>
                                    <div class="edu-date">{{ edu.startDate }} — {{ edu.endDate }}</div>
                                </div>
                                <div class="edu-body">
                                    <div class="edu-degree">{{ edu.area }}</div>
                                    <div class="edu-score" v-if="edu.score">Score: {{ edu.score }}</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>
</template>

<script setup lang="ts">
const { resume } = useResume();

useHead({
    title: 'About | Pushkar Patil',
    meta: [
        {
            name: 'description',
            content: 'Background, working principles, education, and selected projects of Pushkar Patil, Technology Strategy Consultant.'
        }
    ]
});

const aboutMeSummary = computed(() => {
    if (resume.value?.basics?.about_me && resume.value.basics.about_me.length > 0) {
        return resume.value.basics.about_me[0];
    }
    return 'I operate at the intersection of technology and business strategy, translating complex data ecosystems into measurable commercial direction. A foundation in electronics engineering from VJTI and hands-on data engineering at Deloitte evolved into strategic leadership with an MBA from IIM Udaipur. Today, as a Technology Strategy Consultant at Accenture Strategy, I advise enterprise leaders on technology economics, cloud optimization, and modern data platforms, bridging technical execution directly with executive goals. Formed by the contrasting energies of Mumbai and Pune, I bring an agile, cross-functional fluency to every initiative, using intelligent automation not simply to cut overhead, but to give teams the freedom to drive higher-order innovation.';
});

const topProjects = computed(() => {
    return resume.value?.projects?.slice(0, 3) || [];
});

const getSchoolImage = (institution: string) => {
    if (institution.includes('IIM')) return '/schools/iim.jpg';
    if (institution.includes('VJTI')) return '/schools/vjti.jpg';
    return '';
};

// const getCardStyle = (index: number, institution: string) => {
//     // Reduced gap: ~120px (heading height ~80px + padding/border ~40px)
//     const topValue = 150 + (index * 120);
//     return {
//         top: `${topValue}px`,
//         zIndex: index + 1,
//         backgroundImage: `linear-gradient(rgba(0,0,0,0.2), rgba(0,0,0,0.2)), url(${getSchoolImage(institution)})`
//     };
// };
const getCardStyle = (index: number, institution: string) => {
    const headerHeight = 120;  // Your .edu-header height
    return {
        top: `${150 + (index * headerHeight)}px`,  // Each card sticks below previous header
        zIndex: index + 1,
        backgroundImage: `linear-gradient(180deg, rgba(0,0,0,0.75) 0%, rgba(0,0,0,0.38) 55%, rgba(0,0,0,0.68) 100%), url(${getSchoolImage(institution)})`
    };
};

// 3. How I Work Section Principles
interface PrincipleCard {
    title: string;
    body: string;
}

const principles: PrincipleCard[] = [
    {
        title: "I start with business economics, not technical deliverables.",
        body: "Before prescribing cloud architectures or modern data platforms, I evaluate the commercial thesis. We get under the skin of your unit economics, user value, and what measurable success looks like before deciding what needs to be built."
    },
    {
        title: "You will always know what is happening and why.",
        body: "Strategic clarity requires radical transparency. Structured updates, clear financial models, and rapid feedback loops give leadership predictable progress and the space to course-correct together."
    },
    {
        title: "I bring a decisive point of view, not just execution.",
        body: "Advisory is about conviction, not presenting ten options and walking away. I evaluate the tradeoffs, make a clear recommendation backed by data, and partner with you to make the final call."
    },
    {
        title: "I bridge boardroom strategy and engineering reality.",
        body: "Every enterprise has its own operating rhythm. Drawing from both hands-on engineering and executive business strategy, I align cross-functional teams around solutions that scale sustainably."
    }
];

const activeCardIndex = ref(0);
const cardElements = ref<(HTMLElement | null)[]>([]);

function setCardRef(el: any, index: number) {
    if (el) {
        cardElements.value[index] = el as HTMLElement;
    }
}

let principlesRaf: number | null = null;

function handlePrinciplesScroll() {
    if (principlesRaf) return;
    principlesRaf = requestAnimationFrame(() => {
        principlesRaf = null;
        if (!cardElements.value.length) return;

        const headerEl = document.querySelector<HTMLElement>('.principles-sticky-header');
        const headerRect = headerEl?.getBoundingClientRect();
        const triggerY = headerRect ? headerRect.bottom + 80 : (window.innerHeight * 0.28 + 30);

        let activeIdx = 0;
        for (let i = 0; i < cardElements.value.length; i++) {
            const card = cardElements.value[i];
            if (card) {
                const rect = card.getBoundingClientRect();
                if (rect.top <= triggerY) {
                    activeIdx = i;
                }
            }
        }
        if (activeCardIndex.value !== activeIdx) {
            activeCardIndex.value = activeIdx;
        }
    });
}

// Storytelling Scroll Animations Choreography (Slowed Down & Cinematic)
let heroTimeouts: ReturnType<typeof setTimeout>[] = [];
let projectsTimeouts: ReturnType<typeof setTimeout>[] = [];
let principlesTimeouts: ReturnType<typeof setTimeout>[] = [];
let educationTimeouts: ReturnType<typeof setTimeout>[] = [];

const isHeroRevealed = ref(false);
const isPrinciplesRevealed = ref(false);
const isEducationRevealed = ref(false);

function clearListTimeouts(list: ReturnType<typeof setTimeout>[]) {
    list.forEach(clearTimeout);
    list.length = 0;
}

function playHeroStory() {
    if (isHeroRevealed.value) return;
    isHeroRevealed.value = true;
    clearListTimeouts(heroTimeouts);

    const heroEl = document.querySelector<HTMLElement>('.about-hero-section');
    if (!heroEl) return;

    // Slowed-down, deliberate sequence with generous breathing room
    const steps = [
        { sel: '.title-large', delay: 350 },
        { sel: '.pill-badge', delay: 1100 },
        { sel: '.photo-card-portrait', delay: 1850 },
        { sel: '.card-landscape-yellow', delay: 2650 },
        { sel: '.connect-card-wrapper:nth-child(1)', delay: 3500 },
        { sel: '.connect-card-wrapper:nth-child(2)', delay: 4100 },
        { sel: '.connect-card-wrapper:nth-child(3)', delay: 4700 }
    ];

    steps.forEach(({ sel, delay }) => {
        const el = heroEl.querySelector<HTMLElement>(sel);
        if (el) {
            const timer = setTimeout(() => {
                el.classList.add('is-revealed');
            }, delay);
            heroTimeouts.push(timer);
        }
    });
}

function playPrinciplesStory() {
    if (isPrinciplesRevealed.value) return;
    isPrinciplesRevealed.value = true;
    clearListTimeouts(principlesTimeouts);

    const sectionEl = document.querySelector<HTMLElement>('.principles-section');
    if (!sectionEl) return;

    const steps = [
        { sel: '.principles-label', delay: 250 },
        { sel: '.principles-num-wrapper', delay: 850 },
        { sel: '.principles-card:first-child', delay: 1450 }
    ];

    steps.forEach(({ sel, delay }) => {
        const el = sectionEl.querySelector<HTMLElement>(sel);
        if (el) {
            const timer = setTimeout(() => {
                el.classList.add('is-revealed');
            }, delay);
            principlesTimeouts.push(timer);
        }
    });
}

function playEducationStory() {
    if (isEducationRevealed.value) return;
    isEducationRevealed.value = true;
    clearListTimeouts(educationTimeouts);

    const eduEl = document.querySelector<HTMLElement>('.education-outer-section');
    if (!eduEl) return;

    const titleEl = eduEl.querySelector<HTMLElement>('.section-title');
    if (titleEl) {
        const t1 = setTimeout(() => {
            titleEl.classList.add('is-revealed');
        }, 300);
        educationTimeouts.push(t1);
    }

    const cards = eduEl.querySelectorAll<HTMLElement>('.education-card');
    cards.forEach((card, idx) => {
        const timer = setTimeout(() => {
            card.classList.add('is-revealed');
        }, 950 + (idx * 800));
        educationTimeouts.push(timer);
    });
}

let observers: IntersectionObserver[] = [];

onMounted(() => {
    if (typeof window !== 'undefined' && 'IntersectionObserver' in window) {
        // 1. Hero Section Observer
        const heroEl = document.querySelector<HTMLElement>('.about-hero-section');
        if (heroEl) {
            const heroObs = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        playHeroStory();
                        heroObs.unobserve(entry.target);
                    }
                });
            }, { threshold: 0.1 });
            heroObs.observe(heroEl);
            observers.push(heroObs);
        }

        // 2. Projects Section: Header Observer
        const projHeaderEl = document.querySelector<HTMLElement>('.projects-header');
        if (projHeaderEl) {
            const headerObs = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const timer = setTimeout(() => {
                            projHeaderEl.classList.add('is-revealed');
                        }, 250);
                        projectsTimeouts.push(timer);
                        headerObs.unobserve(entry.target);
                    }
                });
            }, { threshold: 0.1, rootMargin: '0px 0px -30px 0px' });
            headerObs.observe(projHeaderEl);
            observers.push(headerObs);
        }

        // 3. Projects Section: Individual Project Rows Observer as user scrolls down!
        const projectRows = document.querySelectorAll<HTMLElement>('.project-row');
        if (projectRows.length > 0) {
            const rowObs = new IntersectionObserver((entries) => {
                const intersecting = entries.filter(e => e.isIntersecting);
                intersecting.forEach((entry, idx) => {
                    const row = entry.target as HTMLElement;
                    const timer = setTimeout(() => {
                        row.classList.add('is-revealed');
                    }, idx * 280);
                    projectsTimeouts.push(timer);
                    rowObs.unobserve(row);
                });
            }, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });

            projectRows.forEach(row => rowObs.observe(row));
            observers.push(rowObs);
        }

        const exploreBtnEl = document.querySelector<HTMLElement>('.projects-explore-container');
        if (exploreBtnEl) {
            const exploreObs = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        const timer = setTimeout(() => {
                            exploreBtnEl.classList.add('is-revealed');
                        }, 250);
                        projectsTimeouts.push(timer);
                        exploreObs.unobserve(entry.target);
                    }
                });
            }, { threshold: 0.1, rootMargin: '0px 0px -30px 0px' });
            exploreObs.observe(exploreBtnEl);
            observers.push(exploreObs);
        }

        // 4. Principles Section (How I Work) Observer
        const principlesEl = document.querySelector<HTMLElement>('.principles-section');
        if (principlesEl) {
            const principlesObs = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting && entry.intersectionRatio >= 0.1) {
                        playPrinciplesStory();
                        principlesObs.unobserve(entry.target);
                    }
                });
            }, { threshold: [0.1] });
            principlesObs.observe(principlesEl);
            observers.push(principlesObs);
        }

        // 5. Education Section Observer
        const eduEl = document.querySelector<HTMLElement>('.education-outer-section');
        if (eduEl) {
            const eduObs = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting && entry.intersectionRatio >= 0.1) {
                        playEducationStory();
                        eduObs.unobserve(entry.target);
                    }
                });
            }, { threshold: [0.1] });
            eduObs.observe(eduEl);
            observers.push(eduObs);
        }

        window.addEventListener('scroll', handlePrinciplesScroll, { passive: true });
        window.addEventListener('resize', handlePrinciplesScroll, { passive: true });
        handlePrinciplesScroll();
    } else {
        playHeroStory();
        playPrinciplesStory();
        playEducationStory();
        const rows = document.querySelectorAll<HTMLElement>('.project-row, .projects-header, .projects-explore-container, .principles-label, .principles-num-wrapper, .principles-card');
        rows.forEach(r => r.classList.add('is-revealed'));
    }
});

onUnmounted(() => {
    observers.forEach(obs => obs.disconnect());
    observers = [];
    clearListTimeouts(heroTimeouts);
    clearListTimeouts(projectsTimeouts);
    clearListTimeouts(principlesTimeouts);
    clearListTimeouts(educationTimeouts);

    if (typeof window !== 'undefined') {
        window.removeEventListener('scroll', handlePrinciplesScroll);
        window.removeEventListener('resize', handlePrinciplesScroll);
    }
    if (principlesRaf) {
        cancelAnimationFrame(principlesRaf);
        principlesRaf = null;
    }
});
</script>

<style scoped>
.page-about {
    width: 100%;
    min-height: 100vh;
    background-color: #ffffff;
    color: #0a0a0a;
    position: relative;
    overflow-x: clip;
}

.about-hero-section {
    width: 100%;
    background-color: #000000;
    color: #ffffff;
    padding-top: var(--nav-height);
    padding-bottom: clamp(5rem, 8vh, 7rem);
    position: relative;
    box-sizing: border-box;
}

.hero-container {
    width: 100%;
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 clamp(2rem, 5vw, 5rem);
    box-sizing: border-box;
}

.section {
    position: relative;
    z-index: 1;
    width: 100%;
    margin: 0 auto;
    padding: 0 2rem;
}

/* Header */
.header {
    margin-bottom: 3.5rem;
    padding-top: 4rem;
    text-align: left;
    max-width: 1200px;
    margin-left: auto;
    margin-right: auto;
}

.title-large {
    font-family: var(--font-sans);
    font-size: clamp(3rem, 6vw, 5.5rem);
    color: #ffffff;
    line-height: 1.1;
    margin-bottom: 2rem;
    font-weight: 300;
}

.title-large.story-step {
    opacity: 0;
    transform: translateY(50px);
    filter: blur(20px);
    transition: opacity 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.6s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, transform, filter;
}

.title-large.story-step.is-revealed {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0px);
}

.italic-serif {
    font-family: var(--font-display);
    font-style: italic;
    font-weight: 400;
}

.name-gradient {
    background: var(--accent-gradient);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
    display: inline;
}

.pill-badge {
    display: inline-block;
    padding: 0.75rem 1.5rem;
    background: rgba(255, 255, 255, 0.08);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 100px;
    font-family: var(--font-sans);
    font-size: 0.9rem;
    color: #ffffff;
    letter-spacing: 0.02em;
}

.pill-badge.story-step {
    opacity: 0;
    filter: blur(18px);
    transition: opacity 1.5s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.5s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, filter;
}

.pill-badge.story-step.is-revealed {
    opacity: 1;
    filter: blur(0px);
}

/* Hero Overlap Stage */
.hero-overlap-stage {
    position: relative;
    display: flex;
    align-items: center;
    max-width: 1200px;
    margin: 3rem auto 5rem auto;
    width: 100%;
    box-sizing: border-box;
}

/* Portrait Photo Card (In Front) */
.photo-card-portrait {
    position: relative;
    z-index: 2;
    width: clamp(360px, 32vw, 420px);
    height: clamp(520px, 45vw, 600px);
    border-radius: 2rem;
    overflow: hidden;
    box-shadow: 0 25px 60px -15px rgba(0, 0, 0, 0.8),
                0 0 0 1px rgba(255, 255, 255, 0.08);
    flex-shrink: 0;
    background-color: #1a1a1a;
}

.photo-card-portrait.story-step {
    opacity: 0;
    transform: translateY(60px);
    filter: blur(20px);
    transition: opacity 1.8s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.8s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.8s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, transform, filter;
}

.photo-card-portrait.story-step.is-revealed {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0px);
    transition: transform 0.4s ease, box-shadow 0.4s ease;
}

.photo-card-portrait.is-revealed:hover {
    transform: translateY(-4px) scale(1.01);
}

.photo-portrait-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center 20%;
    display: block;
}

/* Monochrome Landscape Card (Overlaps Backward) */
.card-landscape-yellow {
    position: relative;
    z-index: 1;
    flex: 1;
    margin-left: -120px;
    background: #f4f4f5;
    border: 1px solid #e4e4e7;
    border-radius: 2rem;
    padding: clamp(2.2rem, 3vw, 3rem) clamp(2.5rem, 3.5vw, 3.5rem) clamp(2.2rem, 3vw, 3rem) 150px;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
    display: flex;
    flex-direction: column;
    justify-content: center;
    box-sizing: border-box;
}

.card-landscape-yellow.story-step {
    opacity: 0;
    transform: translateY(60px);
    filter: blur(20px);
    transition: opacity 1.8s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.8s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.8s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, transform, filter;
}

.card-landscape-yellow.story-step.is-revealed {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0px);
}

.yellow-card-inner {
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

.yellow-card-label {
    font-family: var(--font-sans);
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: rgba(10, 10, 10, 0.5);
}

.about-paraphrased-text {
    font-family: var(--font-sans);
    font-size: clamp(0.95rem, 1.1vw, 1.1rem);
    font-weight: 400;
    line-height: 1.72;
    color: #0a0a0a;
    margin: 0;
    letter-spacing: -0.01em;
}

/* Connect Cards Container & Row */
.connect-cards-container {
    max-width: 1200px;
    margin: 0 auto 5rem auto;
    width: 100%;
    box-sizing: border-box;
}

.connect-cards-row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.5rem;
    width: 100%;
}

.connect-card-wrapper {
    width: 100%;
}

.connect-card-wrapper.story-step {
    opacity: 0;
    transform: translateY(50px);
    transition: opacity 1.5s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.5s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, transform;
}

.connect-card-wrapper.story-step.is-revealed {
    opacity: 1;
    transform: translateY(0);
}

.connect-card {
    display: flex;
    align-items: center;
    background: #141414;
    padding: 1.5rem 2rem;
    border-radius: 12px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    text-decoration: none;
    transition: transform 0.25s cubic-bezier(0.16, 1, 0.3, 1),
                box-shadow 0.25s cubic-bezier(0.16, 1, 0.3, 1),
                border-color 0.25s ease;
    cursor: pointer;
    width: 100%;
}

.connect-card:hover {
    transform: translateY(-4px);
    border-color: rgba(255, 255, 255, 0.3);
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.6);
}

.card-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    margin-right: 1.5rem;
}

.card-dot.blue {
    background-color: #3b82f6;
}

.card-dot.pink {
    background-color: #ec4899;
}

.card-dot.orange {
    background-color: #f97316;
}

.card-dot.black {
    background-color: #ffffff;
}

.card-dot.green {
    background-color: #22c55e;
}

.card-info {
    flex: 1;
    display: flex;
    flex-direction: column;
}

.card-title {
    font-family: var(--font-sans);
    font-size: 1.1rem;
    font-weight: 500;
    color: #ffffff;
}

.card-desc {
    font-family: var(--font-sans);
    font-size: 0.9rem;
    color: #a3a3a3;
    margin-top: 0.2rem;
}

.card-arrow {
    font-size: 1.2rem;
    color: #666;
    transition: transform 0.25s ease, color 0.25s ease;
}

.connect-card:hover .card-arrow {
    transform: translate(4px, -4px);
    color: #ffffff;
}

.section-title {
    font-family: var(--font-sans);
    font-size: clamp(2.2rem, 4vw, 3.5rem);
    color: #0a0a0a;
    font-weight: 300;
    margin-bottom: 3rem;
}

.section-title.story-step {
    opacity: 0;
    transform: translateY(50px);
    filter: blur(20px);
    transition: opacity 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.6s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, transform, filter;
}

.section-title.story-step.is-revealed {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0px);
}

/* 2. Projects Section (Full Width Dark Editorial List) */
.projects-section {
    width: 100%;
    background-color: #000000;
    color: #ffffff;
    border-radius: 0;
    margin: 0;
    padding: clamp(5rem, 8vw, 8rem) 0;
    box-sizing: border-box;
    box-shadow: none;
}

.projects-container {
    width: 100%;
    max-width: 100%;
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

.projects-header {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 clamp(2rem, 5vw, 6rem) 2.2rem clamp(2rem, 5vw, 6rem);
    border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    box-sizing: border-box;
}

.projects-header.story-step {
    opacity: 0;
    filter: blur(18px);
    transition: opacity 1.5s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.5s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, filter;
}

.projects-header.story-step.is-revealed {
    opacity: 1;
    filter: blur(0px);
}

.projects-label {
    font-family: var(--font-sans);
    font-size: 0.75rem;
    font-weight: 600;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.5);
}

.projects-view-all {
    font-family: var(--font-sans);
    font-size: 0.85rem;
    font-weight: 500;
    color: rgba(255, 255, 255, 0.55);
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    transition: color 0.25s ease, gap 0.25s ease;
}

.projects-view-all:hover {
    color: #ffffff;
    gap: 0.7rem;
}

.projects-view-all .arrow {
    transition: transform 0.25s ease;
}

.projects-view-all:hover .arrow {
    transform: translateX(3px);
}

.projects-list {
    width: 100%;
    display: flex;
    flex-direction: column;
}

.project-row {
    width: 100%;
    min-height: clamp(260px, 32vh, 360px);
    display: grid;
    grid-template-columns: 1.15fr 1fr;
    gap: 4rem;
    align-items: center;
    padding: clamp(5rem, 7.5vh, 7.5rem) clamp(2rem, 5vw, 6rem);
    border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    text-decoration: none;
    color: inherit;
    box-sizing: border-box;
}

.project-row.story-step {
    opacity: 0;
    transform: translateY(60px);
    filter: blur(20px);
    transition: opacity 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.6s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, transform, filter;
}

.project-row.story-step.is-revealed {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0px);
}

.project-row.is-revealed:hover {
    border-bottom-color: rgba(255, 255, 255, 0.3);
    transition: border-color 0.3s ease;
}

.project-left {
    display: grid;
    grid-template-columns: 70px 1fr;
    gap: 1.5rem;
    align-items: baseline;
}

.project-number {
    font-family: var(--font-sans);
    font-size: 0.95rem;
    font-weight: 400;
    letter-spacing: 0.05em;
    color: rgba(255, 255, 255, 0.4);
    transition: color 0.3s ease;
}

.project-row:hover .project-number {
    color: rgba(255, 255, 255, 0.8);
}

.project-title {
    font-family: var(--font-sans);
    font-size: clamp(1.4rem, 2.2vw, 2rem);
    font-weight: 400;
    color: #ffffff;
    line-height: 1.25;
    letter-spacing: -0.015em;
    margin: 0;
    transition: color 0.3s ease;
}

.project-right {
    display: flex;
    align-items: start;
}

.project-desc {
    font-family: var(--font-sans);
    font-size: clamp(0.95rem, 1.1vw, 1.05rem);
    font-weight: 300;
    color: rgba(255, 255, 255, 0.65);
    line-height: 1.7;
    margin: 0;
    max-width: 820px;
    transition: color 0.3s ease;
}

.project-row:hover .project-desc {
    color: rgba(255, 255, 255, 0.9);
}

/* Explore Others Button at End of Projects Section */
.projects-explore-container {
    width: 100%;
    display: flex;
    justify-content: center;
    padding: clamp(4rem, 7vh, 6rem) clamp(2rem, 5vw, 6rem) clamp(1rem, 2vh, 2rem) clamp(2rem, 5vw, 6rem);
    box-sizing: border-box;
}

.projects-explore-container.story-step {
    opacity: 0;
    transform: translateY(40px);
    transition: opacity 1.5s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.5s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, transform;
}

.projects-explore-container.story-step.is-revealed {
    opacity: 1;
    transform: translateY(0);
}

.btn-explore-others {
    display: inline-flex;
    align-items: center;
    gap: 0.85rem;
    padding: 1.05rem 2.6rem;
    border-radius: 9999px;
    background: #ffffff;
    color: #000000;
    font-family: var(--font-sans);
    font-size: 0.95rem;
    font-weight: 500;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    text-decoration: none;
    transition: all 0.35s cubic-bezier(0.16, 1, 0.3, 1);
    border: 1px solid #ffffff;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
    cursor: pointer;
}

.btn-explore-others:hover {
    background: transparent;
    color: #ffffff;
    border-color: rgba(255, 255, 255, 0.6);
    transform: translateY(-3px);
    box-shadow: 0 10px 30px rgba(255, 255, 255, 0.12);
    gap: 1.2rem;
}

.btn-explore-arrow {
    font-size: 1.2rem;
    line-height: 1;
    transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.btn-explore-others:hover .btn-explore-arrow {
    transform: translateX(4px);
}

/* =========================================
   3. HOW I WORK SECTION (SCROLLYTELLING STACK)
   ========================================= */
.principles-section {
    position: relative;
    background-color: #ffffff;
    color: #0a0a0a;
    padding-top: clamp(6rem, 10vh, 9rem);
    padding-bottom: clamp(4rem, 6vh, 6rem);
    box-sizing: border-box;
    overflow: clip;
}

.principles-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 clamp(1.5rem, 5vw, 4rem);
    box-sizing: border-box;
    position: relative;
}

.principles-label-wrapper {
    height: calc(var(--card-count, 4) * 55vh - 55vh + 140px);
    margin-bottom: calc(55vh - var(--card-count, 4) * 55vh + 1rem);
    pointer-events: none;
}

.principles-sticky-header {
    z-index: 15;
    position: sticky;
    top: calc(26vh - 120px);
    pointer-events: auto;
}

.principles-label {
    font-family: var(--font-sans);
    font-size: 0.75rem;
    font-weight: 700;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: #737373;
    margin-bottom: 0.85rem;
}

.principles-label.story-step {
    opacity: 0;
    filter: blur(15px);
    transition: opacity 1.5s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.5s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, filter;
}

.principles-label.story-step.is-revealed {
    opacity: 1;
    filter: blur(0px);
}

.principles-num-wrapper {
    display: inline-flex;
    align-items: center;
    gap: 0.02em;
    font-family: var(--font-display);
    font-size: clamp(2.4rem, 4.5vw, 3.8rem);
    font-weight: 700;
    color: #2563eb;
    line-height: 1;
    letter-spacing: 0.02em;
    user-select: none;
    margin-bottom: 0.75rem;
}

.principles-num-wrapper.story-step {
    opacity: 0;
    transform: translateY(30px);
    filter: blur(15px);
    transition: opacity 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.6s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, transform, filter;
}

.principles-num-wrapper.story-step.is-revealed {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0px);
}

.principles-num-fixed {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    height: 1.25em;
    line-height: 1.25;
    font-family: inherit;
    font-size: inherit;
    font-weight: inherit;
    color: inherit;
    padding: 0;
}

.principles-num-roller {
    display: inline-flex;
    flex-direction: column;
    height: 1.25em;
    line-height: 1.25;
    overflow: hidden;
    position: relative;
    padding: 0;
}

.principles-num-strip {
    display: flex;
    flex-direction: column;
    transition: transform 0.55s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: transform;
}

.principles-num-digit {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 1.25em;
    line-height: 1.25;
    font-family: inherit;
    font-size: inherit;
    font-weight: inherit;
    color: inherit;
    padding: 0 0.02em;
}

.principles-cards-wrapper {
    position: relative;
    width: 100%;
}

.principles-card {
    background: #ffffff;
    transform-origin: top;
    will-change: transform;
    flex-direction: column;
    width: 100%;
    height: 55vh;
    display: flex;
    position: sticky;
    top: calc(26vh + 30px);
    padding-top: 1.5rem;
    box-sizing: border-box;
}

.principles-card-inner {
    display: flex;
    flex-direction: column;
    width: 100%;
}

.principles-title {
    font-family: var(--font-display);
    font-size: clamp(2.2rem, 3.8vw, 3.8rem);
    font-weight: 400;
    color: #0a0a0a;
    letter-spacing: -0.025em;
    line-height: 1.18;
    margin: 0 0 1.5rem 0;
    max-width: 25ch;
}

.principles-body {
    font-family: var(--font-sans);
    font-size: clamp(1.15rem, 1.6vw, 1.5rem);
    color: #555555;
    max-width: 38ch;
    font-weight: 300;
    line-height: 1.65;
    margin: 0;
}

@media (max-width: 768px) {
    .principles-section {
        padding: 4rem 0 2rem 0;
        overflow: clip;
    }

    .principles-label-wrapper {
        height: calc(var(--card-count, 4) * 85svh - 85svh + 120px);
        margin-bottom: calc(85svh - var(--card-count, 4) * 85svh + 1rem);
    }

    .principles-sticky-header {
        top: 80px;
    }

    .principles-card {
        height: 85svh;
        top: 195px;
    }

    .principles-title {
        font-size: clamp(1.6rem, 5.5vw, 2.2rem);
        max-width: 100%;
        margin-bottom: 1rem;
        line-height: 1.25;
    }

    .principles-body {
        font-size: 1.05rem;
        max-width: 100%;
        line-height: 1.6;
    }
}

/* 4. Education Section (Light Background) */
.education-outer-section {
    width: 100%;
    background-color: #ffffff;
    color: #0a0a0a;
    padding: clamp(5rem, 8vw, 8rem) 0 4rem 0;
    box-sizing: border-box;
}

/* Education Stack */
.education-stack {
    position: relative;
    display: flex;
    flex-direction: column;
    gap: 2.5rem;
    padding-bottom: 3rem;
}

.education-card {
    position: sticky;
    width: min(86vw, 1100px);
    min-height: 420px;
    height: clamp(420px, 58vh, 560px);
    margin: 0 auto;
    background: #141414;
    background-size: cover;
    background-position: center;
    border-radius: 1.5rem;
    padding: 3rem;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.14);
    color: #fff;
}

.education-card.story-step {
    opacity: 0;
    transform: translateY(60px);
    transition: opacity 1.7s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.7s cubic-bezier(0.16, 1, 0.3, 1);
    will-change: opacity, transform;
}

.education-card.story-step.is-revealed {
    opacity: 1;
    transform: none;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.education-card.story-step.is-revealed:hover {
    transform: translateY(-5px);
}

.card-content {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.edu-header {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 1rem;
    padding-bottom: 1.5rem;
    border-bottom: 1px solid rgba(0, 0, 0, 0.05);
}

.edu-institution {
    font-family: var(--font-display);
    font-size: 2rem;
    color: #fff;
    margin: 0;
    line-height: 1.2;
}

.edu-date {
    font-family: var(--font-mono);
    font-size: 0.9rem;
    color: #eee;
    text-transform: uppercase;
    letter-spacing: 0.05em;
}

.edu-degree {
    font-family: var(--font-sans);
    font-size: 1.3rem;
    color: #ddd;
    margin-bottom: 0.5rem;
}

.edu-score {
    display: inline-block;
    padding: 0.5rem 1rem;
    background: #000;
    color: #fff;
    font-size: 0.9rem;
    border-radius: 6px;
    font-family: var(--font-mono);
}

/* Animation */


/* Responsive */
@media (max-width: 1024px) {
    .photo-card-portrait {
        width: 330px;
        height: 510px;
    }

    .card-landscape-yellow {
        margin-left: -90px;
        padding-left: 120px;
    }
}

@media (max-width: 820px) {
    .hero-overlap-stage {
        flex-direction: column;
        align-items: center;
        margin: 2rem auto 3.5rem auto;
    }

    .photo-card-portrait {
        width: 290px;
        max-width: 85%;
        height: 380px;
        border-radius: 1.5rem;
    }

    .card-landscape-yellow {
        width: 100%;
        margin-left: 0;
        margin-top: -50px;
        padding: 4.5rem 1.75rem 2.25rem 1.75rem;
        border-radius: 1.75rem;
        min-height: auto;
    }

    .connect-cards-row {
        grid-template-columns: 1fr;
        gap: 1rem;
    }
}

@media (max-width: 768px) {
    .header {
        padding-top: 2rem;
        margin-bottom: 2.5rem;
    }

    .title-large {
        font-size: 2.75rem;
    }

    .section-title {
        font-size: 2rem;
    }

    .edu-header {
        flex-direction: column;
        align-items: flex-start;
        gap: 0.5rem;
    }

    .education-card {
        padding: 2rem;
    }

    .projects-section {
        margin: 0;
        padding: 4rem 0;
        border-radius: 0;
    }

    .projects-container {
        padding: 0;
    }

    .projects-header {
        padding: 0 1.5rem 1.8rem 1.5rem;
    }

    .project-row {
        min-height: auto;
        grid-template-columns: 1fr;
        gap: 1.5rem;
        padding: clamp(3.2rem, 5vh, 4.5rem) 1.5rem;
    }

    .project-left {
        grid-template-columns: 48px 1fr;
        gap: 1rem;
    }

    .projects-explore-container {
        padding: 3rem 1.5rem 1rem 1.5rem;
    }

    .btn-explore-others {
        width: 100%;
        max-width: 320px;
        justify-content: center;
        padding: 0.95rem 1.8rem;
        font-size: 0.88rem;
    }
}

@media (max-width: 600px) {
    .projects-section {
        margin: 0;
        padding: 3rem 0;
        border-radius: 0;
    }

    .projects-container {
        padding: 0;
    }

    .projects-header {
        padding: 0 1.25rem 1.5rem 1.25rem;
    }

    .project-row {
        padding: clamp(2.75rem, 4.5vh, 3.75rem) 1.25rem;
    }

    .project-left {
        grid-template-columns: 36px 1fr;
        gap: 0.75rem;
    }

    .project-title {
        font-size: 1.35rem;
    }

    .project-desc {
        font-size: 0.95rem;
        line-height: 1.6;
    }
}

@media (prefers-reduced-motion: reduce) {
    .connect-card-wrapper.blur-load,
    .connect-card.blur-load,
    .projects-section.blur-load,
    .projects-explore-container.story-step,
    .principles-num-strip,
    .principles-card,
    .principles-label.story-step,
    .principles-num-wrapper.story-step {
        opacity: 1 !important;
        filter: none !important;
        transform: none !important;
        transition: none !important;
    }
}
</style>
