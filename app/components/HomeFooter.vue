<template>
    <div id="contact" class="home-footer-wrapper section-screen">
        <footer class="home-footer-section story-section" data-theme="dark">
            <div class="home-footer-container">
                <!-- Left Column: Editorial Statement -->
                <div class="home-footer-headline">
                    <p class="home-footer-line footer-line-1 story-step story-slide-blur">
                        Let me understand your values<br>
                        and needs.
                    </p>
                    <p class="home-footer-line footer-line-2 story-step story-slide-blur">
                        Let's create together a unique<br>
                        solution that suits you.
                    </p>
                </div>

                <!-- Right Column: Minimalist Contact Info -->
                <div class="home-footer-contact">
                    <!-- Email Group -->
                    <div class="contact-group contact-email story-step story-slide-up">
                        <span class="contact-label">EMAIL</span>
                        <a :href="'mailto:' + email" class="contact-link">
                            {{ email }}
                        </a>
                    </div>

                    <!-- Phone Group -->
                    <div class="contact-group contact-phone story-step story-slide-up">
                        <span class="contact-label">PHONE</span>
                        <a :href="'tel:' + rawPhone" class="contact-link">
                            {{ formattedPhone }}
                        </a>
                    </div>

                    <!-- Social Group -->
                    <div class="contact-group contact-social story-step story-slide-up">
                        <span class="contact-label">SOCIAL</span>
                        <div class="social-links-row">
                            <a 
                                v-if="linkedInUrl" 
                                :href="linkedInUrl" 
                                target="_blank" 
                                rel="noopener noreferrer" 
                                class="social-link-mark"
                                aria-label="LinkedIn"
                            >
                                LinkedIn
                            </a>
                            <a 
                                v-if="githubUrl" 
                                :href="githubUrl" 
                                target="_blank" 
                                rel="noopener noreferrer" 
                                class="social-link-mark"
                                aria-label="GitHub"
                            >
                                GitHub
                            </a>
                        </div>
                    </div>

                    <!-- Quick Links -->
                    <div class="contact-group contact-links story-step story-slide-up">
                        <span class="contact-label">LINKS</span>
                        <div class="social-links-row">
                            <NuxtLink to="/resume" class="social-link-sub">Resume</NuxtLink>
                            <NuxtLink to="/privacy" class="social-link-sub">Privacy</NuxtLink>
                            <NuxtLink to="/terms" class="social-link-sub">Terms</NuxtLink>
                        </div>
                    </div>
                </div>
            </div>
        </footer>
    </div>
</template>

<script setup lang="ts">
const { resume } = useResume();

const email = computed(() => resume.value?.basics?.email || 'patilpushkarp@gmail.com');

const rawPhone = computed(() => resume.value?.basics?.phone || '+917506606405');

const formattedPhone = computed(() => {
    const p = rawPhone.value.trim();
    if (p.startsWith('+91') && p.length === 13) {
        return `+91 ${p.slice(3, 8)} ${p.slice(8)}`;
    }
    return p;
});

const linkedInUrl = computed(() => {
    const profile = resume.value?.basics?.profiles?.find(p => p.network.toLowerCase() === 'linkedin');
    return profile?.url || 'https://www.linkedin.com/in/patilpushkarp/';
});

const githubUrl = computed(() => {
    const profile = resume.value?.basics?.profiles?.find(p => p.network.toLowerCase() === 'github');
    return profile?.url || 'https://github.com/patilpushkarp';
});

const footerStepSelectors = [
    '.footer-line-1',
    '.footer-line-2',
    '.contact-email',
    '.contact-phone',
    '.contact-social',
    '.contact-links'
];

let footerTimeouts: ReturnType<typeof setTimeout>[] = [];

function clearFooterTimeouts() {
    footerTimeouts.forEach(clearTimeout);
    footerTimeouts = [];
}

function resetFooterStory() {
    clearFooterTimeouts();
    const footerEl = document.querySelector<HTMLElement>('.home-footer-section');
    if (!footerEl) return;
    footerStepSelectors.forEach(sel => {
        const el = footerEl.querySelector<HTMLElement>(sel);
        if (el) el.classList.remove('is-revealed');
    });
}

function playFooterStory() {
    clearFooterTimeouts();
    const footerEl = document.querySelector<HTMLElement>('.home-footer-section');
    if (!footerEl) return;

    // Choreographed sequence with generous, distinct gaps
    const delays = [300, 950, 1600, 2200, 2800, 3200];
    footerStepSelectors.forEach((sel, idx) => {
        const el = footerEl.querySelector<HTMLElement>(sel);
        if (!el) return;
        el.classList.remove('is-revealed');
        const timer = setTimeout(() => {
            el.classList.add('is-revealed');
        }, delays[idx]);
        footerTimeouts.push(timer);
    });
}

let cleanup: (() => void) | null = null;

onMounted(() => {
    function handleSectionChange(e: Event) {
        const customEv = e as CustomEvent<{ id: string }>;
        if (customEv.detail?.id === 'contact') {
            playFooterStory();
        } else {
            resetFooterStory();
        }
    }

    window.addEventListener('section-change', handleSectionChange);

    // Also observe if scrolled into view directly
    const footerEl = document.querySelector<HTMLElement>('.home-footer-section');
    let observer: IntersectionObserver | null = null;
    if (footerEl && 'IntersectionObserver' in window) {
        observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting && entry.intersectionRatio >= 0.5) {
                    playFooterStory();
                }
            });
        }, { threshold: 0.5 });
        observer.observe(footerEl);
    }

    cleanup = () => {
        window.removeEventListener('section-change', handleSectionChange);
        if (observer) observer.disconnect();
        clearFooterTimeouts();
    };
});

onUnmounted(() => {
    if (cleanup) {
        cleanup();
        cleanup = null;
    }
});
</script>

<style scoped>
.home-footer-section {
    width: 100%;
    min-height: 100vh;
    min-height: 100dvh;
    background-color: #000000;
    color: #ffffff;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    padding: clamp(4rem, 8vh, 6rem) 0;
    border-top: 1px solid rgba(255, 255, 255, 0.08);
    box-sizing: border-box;
    overflow: hidden;
}

.home-footer-container {
    width: 100%;
    max-width: 100%;
    padding: 0 clamp(2rem, 6.5vw, 7.5rem);
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-sizing: border-box;
    gap: 4rem;
}

/* Left Side Editorial Typography */
.home-footer-headline {
    display: flex;
    flex-direction: column;
    gap: clamp(1.8rem, 3.2vw, 2.8rem);
    max-width: 820px;
}

.home-footer-line {
    font-family: var(--font-sans);
    font-size: clamp(2rem, 3.6vw, 3.4rem);
    font-weight: 400;
    line-height: 1.22;
    color: #ffffff;
    letter-spacing: -0.025em;
    margin: 0;
}

/* Right Side Metadata List */
.home-footer-contact {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    text-align: right;
    gap: 2.25rem;
    flex-shrink: 0;
}

.contact-group {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 0.35rem;
}

.contact-label {
    font-family: var(--font-sans);
    font-size: 0.72rem;
    font-weight: 500;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: rgba(255, 255, 255, 0.45);
}

.contact-link {
    font-family: var(--font-sans);
    font-size: clamp(1rem, 1.25vw, 1.2rem);
    font-weight: 400;
    color: #ffffff;
    text-decoration: none;
    letter-spacing: -0.01em;
    transition: color 0.25s ease, opacity 0.25s ease;
}

.contact-link:hover {
    color: rgba(255, 255, 255, 0.72);
}

.social-links-row {
    display: flex;
    align-items: center;
    gap: 1.25rem;
}

.social-link-mark {
    font-family: var(--font-sans);
    font-size: 1rem;
    font-weight: 600;
    color: #ffffff;
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 44px;
    letter-spacing: -0.01em;
    transition: transform 0.25s ease, color 0.25s ease;
}

.social-link-sub {
    font-family: var(--font-sans);
    font-size: 0.9rem;
    font-weight: 400;
    color: rgba(255, 255, 255, 0.72);
    text-decoration: none;
    min-height: 44px;
    display: inline-flex;
    align-items: center;
    transition: color 0.25s ease;
}

.social-link-sub:hover {
    color: #ffffff;
}

.social-link-mark:hover {
    color: rgba(255, 255, 255, 0.72);
    transform: translateY(-2px);
}

/* Responsive Breakpoints */
@media (max-width: 900px) {
    .home-footer-section {
        min-height: 100vh;
        min-height: 100dvh;
        padding: 5rem 0 4rem;
        justify-content: center;
    }

    .home-footer-container {
        flex-direction: column;
        align-items: flex-start;
        gap: 3.5rem;
        padding: 0 1.5rem;
    }

    .home-footer-line {
        font-size: clamp(1.75rem, 6vw, 2.4rem);
    }

    .home-footer-contact {
        align-items: flex-start;
        text-align: left;
        gap: 1.8rem;
    }

    .contact-group {
        align-items: flex-start;
    }
}

@media (prefers-reduced-motion: reduce) {
    .home-footer-section * {
        animation: none !important;
        opacity: 1 !important;
        filter: none !important;
        transform: none !important;
    }
}
</style>
