<template>
    <!-- Custom Editorial Footer for Home Page -->
    <HomeFooter v-if="isHomePage" />

    <!-- Editorial Minimalist Footer for Other Pages (Inspired by Sublimio design) -->
    <footer v-else class="footer" data-theme="dark">
        <div class="footer-container">
            <!-- Top Bar: Pushkar Logo & Navigation -->
            <div class="footer-top story-step story-fade-blur">
                <NuxtLink to="/" class="footer-logo" aria-label="Pushkar Patil">
                    Pushkar
                </NuxtLink>

                <nav class="footer-nav" aria-label="Footer Navigation">
                    <NuxtLink to="/about" class="footer-nav-link">About</NuxtLink>
                    <NuxtLink to="/projects" class="footer-nav-link">Projects</NuxtLink>
                    <NuxtLink to="/experience" class="footer-nav-link">Experience</NuxtLink>
                    <NuxtLink to="/resume" class="footer-nav-link">Resume</NuxtLink>
                    <NuxtLink to="/contact" class="footer-nav-link">Contact</NuxtLink>
                </nav>
            </div>

            <!-- Middle Section: Right-offset Editorial Typography & CTA Button -->
            <div class="footer-middle">
                <div class="footer-cta-container">
                    <h2 class="footer-headline story-step story-slide-blur">
                        Got an idea on your hands? <span class="headline-muted">Let’s talk.</span>
                    </h2>
                    <div class="footer-cta-btn-wrap story-step story-slide-up">
                        <NuxtLink :to="isContactPage ? '/resume' : '/contact'" class="footer-btn">
                            {{ isContactPage ? 'VIEW RESUME' : 'GET IN TOUCH' }}
                        </NuxtLink>
                    </div>
                </div>
            </div>

            <!-- Bottom Row: 4-Column Distributed Metadata -->
            <div class="footer-bottom story-step story-fade-blur">
                <div class="bottom-col">
                    <p class="bottom-text">Based in Pune, India</p>
                    <p class="bottom-text copyright">© 2026 Pushkar Patil</p>
                </div>

                <div class="bottom-col">
                    <p class="bottom-text">Strategy & Cloud Architecture</p>
                    <p class="bottom-text">Enterprise FinOps & Data</p>
                </div>

                <div class="bottom-col">
                    <a :href="'mailto:' + email" class="bottom-link">{{ email }}</a>
                    <NuxtLink to="/privacy" class="bottom-link">Privacy policy</NuxtLink>
                    <NuxtLink to="/terms" class="bottom-link">Terms of service</NuxtLink>
                </div>

                <div class="bottom-col bottom-col-social">
                    <div class="social-icons-row">
                        <a 
                            v-if="linkedInUrl" 
                            :href="linkedInUrl" 
                            target="_blank" 
                            rel="noopener noreferrer" 
                            class="social-icon-btn" 
                            aria-label="LinkedIn"
                        >
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
                                <path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/>
                                <rect x="2" y="9" width="4" height="12"/>
                                <circle cx="4" cy="4" r="2"/>
                            </svg>
                        </a>
                        <a 
                            v-if="githubUrl" 
                            :href="githubUrl" 
                            target="_blank" 
                            rel="noopener noreferrer" 
                            class="social-icon-btn" 
                            aria-label="GitHub"
                        >
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
                                <path d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22"/>
                            </svg>
                        </a>
                        <a 
                            :href="'mailto:' + email" 
                            class="social-icon-btn" 
                            aria-label="Email"
                        >
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round">
                                <rect x="2" y="4" width="20" height="16" rx="2"/>
                                <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/>
                            </svg>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </footer>
</template>

<script setup lang="ts">
const route = useRoute();
const isHomePage = computed(() => route.path === '/');
const isContactPage = computed(() => route.path.replace(/\/$/, '') === '/contact');
const { resume } = useResume();

const email = computed(() => resume.value?.basics?.email || 'patilpushkarp@gmail.com');

const linkedInUrl = computed(() => {
    const profile = resume.value?.basics?.profiles?.find(p => p.network.toLowerCase() === 'linkedin');
    return profile?.url || 'https://www.linkedin.com/in/patilpushkarp/';
});

const githubUrl = computed(() => {
    const profile = resume.value?.basics?.profiles?.find(p => p.network.toLowerCase() === 'github');
    return profile?.url || 'https://github.com/patilpushkarp';
});

// Storytelling Scroll Animation Choreography
let footerTimeouts: ReturnType<typeof setTimeout>[] = [];
const isFooterRevealed = ref(false);

function playFooterStory() {
    if (isFooterRevealed.value) return;
    isFooterRevealed.value = true;
    footerTimeouts.forEach(clearTimeout);
    footerTimeouts = [];

    const footerEl = document.querySelector<HTMLElement>('.footer');
    if (!footerEl) return;

    const steps = [
        { sel: '.footer-top', delay: 300 },
        { sel: '.footer-headline', delay: 950 },
        { sel: '.footer-cta-btn-wrap', delay: 1650 },
        { sel: '.footer-bottom', delay: 2350 }
    ];

    steps.forEach(({ sel, delay }) => {
        const el = footerEl.querySelector<HTMLElement>(sel);
        if (el) {
            const timer = setTimeout(() => {
                el.classList.add('is-revealed');
            }, delay);
            footerTimeouts.push(timer);
        }
    });
}

onMounted(() => {
    if (typeof window !== 'undefined' && 'IntersectionObserver' in window) {
        const footerEl = document.querySelector<HTMLElement>('.footer');
        if (footerEl) {
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting && entry.intersectionRatio >= 0.12) {
                        playFooterStory();
                    }
                });
            }, { threshold: [0.12] });
            observer.observe(footerEl);
        }
    } else {
        playFooterStory();
    }
});

onUnmounted(() => {
    footerTimeouts.forEach(clearTimeout);
    footerTimeouts = [];
});
</script>

<style scoped>
.footer {
    background-color: #000000;
    color: #ffffff;
    width: 100%;
    border-top: 1px solid rgba(255, 255, 255, 0.08);
    position: relative;
    box-sizing: border-box;
    font-family: var(--font-sans);
    padding: clamp(3.5rem, 6vw, 5.5rem) 0 clamp(2.5rem, 4.5vw, 4rem);
    border-radius: 0;
}

.footer .story-fade-blur {
    opacity: 0;
    filter: blur(20px);
    transition: opacity 1.5s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.5s cubic-bezier(0.16, 1, 0.3, 1);
}

.footer .story-fade-blur.is-revealed {
    opacity: 1;
    filter: blur(0px);
}

.footer .story-slide-blur {
    opacity: 0;
    transform: translateY(50px);
    filter: blur(18px);
    transition: opacity 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.6s cubic-bezier(0.16, 1, 0.3, 1),
                filter 1.6s cubic-bezier(0.16, 1, 0.3, 1);
}

.footer .story-slide-blur.is-revealed {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0px);
}

.footer .story-slide-up {
    opacity: 0;
    transform: translateY(45px);
    transition: opacity 1.5s cubic-bezier(0.16, 1, 0.3, 1),
                transform 1.5s cubic-bezier(0.16, 1, 0.3, 1);
}

.footer .story-slide-up.is-revealed {
    opacity: 1;
    transform: translateY(0);
}

.footer-container {
    width: 100%;
    max-width: 100%;
    box-sizing: border-box;
    padding: 0 clamp(2rem, 6vw, 7rem);
    margin: 0 auto;
    display: flex;
    flex-direction: column;
}

/* Top Navigation Bar */
.footer-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
}

.footer-logo {
    display: inline-flex;
    align-items: center;
    color: #ffffff;
    text-decoration: none;
    font-family: 'Monsieur La Doulaise', cursive;
    font-size: clamp(2.3rem, 3.6vw, 3rem);
    font-weight: 400;
    line-height: 1;
    transition: opacity 0.3s ease, transform 0.3s ease;
    user-select: none;
    cursor: pointer;
}

.footer-logo:hover {
    opacity: 0.85;
    transform: translateY(-2px);
}

.footer-nav {
    display: flex;
    align-items: center;
    gap: clamp(1.5rem, 2.8vw, 3rem);
}

.footer-nav-link {
    font-family: var(--font-sans);
    font-size: 0.95rem;
    font-weight: 400;
    color: rgba(255, 255, 255, 0.72);
    text-decoration: none;
    letter-spacing: -0.01em;
    transition: color 0.25s ease;
}

.footer-nav-link:hover {
    color: #ffffff;
}

/* Middle Section: Editorial CTA */
.footer-middle {
    display: flex;
    justify-content: flex-end;
    width: 100%;
    margin: clamp(5.5rem, 10vw, 10.5rem) 0 clamp(6rem, 11vw, 11.5rem);
}

.footer-cta-container {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    max-width: 680px;
    gap: 1.75rem;
}

.footer-headline {
    font-family: var(--font-sans);
    font-size: clamp(2rem, 3.8vw, 3.25rem);
    font-weight: 400;
    line-height: 1.25;
    color: #ffffff;
    letter-spacing: -0.025em;
    text-align: right;
    margin: 0;
}

.headline-muted {
    color: rgba(255, 255, 255, 0.45);
    font-weight: 300;
}

.footer-cta-btn-wrap {
    display: flex;
    justify-content: flex-end;
}

.footer-btn {
    display: inline-block;
    font-family: var(--font-sans);
    font-size: 0.72rem;
    font-weight: 500;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    padding: 0.85rem 1.65rem;
    border: 1px solid rgba(255, 255, 255, 0.32);
    border-radius: 0;
    color: #ffffff;
    background-color: transparent;
    text-decoration: none;
    transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.footer-btn:hover {
    background-color: #ffffff;
    color: #000000;
    border-color: #ffffff;
}

/* Bottom Metadata Grid */
.footer-bottom {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 2rem;
    width: 100%;
    align-items: start;
    padding-top: 2.25rem;
    border-top: 1px solid rgba(255, 255, 255, 0.08);
}

.bottom-col {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
}

.bottom-text {
    font-family: var(--font-sans);
    font-size: 0.82rem;
    line-height: 1.5;
    color: rgba(255, 255, 255, 0.52);
    margin: 0;
    letter-spacing: -0.01em;
}

.bottom-link {
    font-family: var(--font-sans);
    font-size: 0.82rem;
    line-height: 1.5;
    color: rgba(255, 255, 255, 0.52);
    text-decoration: none;
    letter-spacing: -0.01em;
    transition: color 0.25s ease;
    width: fit-content;
}

.bottom-link:hover {
    color: #ffffff;
}

.bottom-col-social {
    display: flex;
    justify-content: flex-end;
    align-items: flex-start;
}

.social-icons-row {
    display: flex;
    align-items: center;
    gap: 1.5rem;
}

.social-icon-btn {
    color: rgba(255, 255, 255, 0.65);
    display: inline-flex;
    align-items: center;
    justify-content: center;
    text-decoration: none;
    transition: color 0.25s ease, transform 0.25s ease;
}

.social-icon-btn:hover {
    color: #ffffff;
    transform: translateY(-2px);
}

/* Responsive Styles */
@media (max-width: 900px) {
    .footer-top {
        flex-direction: column;
        align-items: flex-start;
        gap: 1.5rem;
    }

    .footer-nav {
        flex-wrap: wrap;
        gap: 1rem 1.75rem;
    }

    .footer-middle {
        justify-content: flex-start;
        margin: clamp(4rem, 8vw, 6rem) 0 clamp(4.5rem, 9vw, 6.5rem);
    }

    .footer-cta-container {
        align-items: flex-start;
        max-width: 100%;
    }

    .footer-headline {
        text-align: left;
        font-size: clamp(1.75rem, 6.5vw, 2.4rem);
    }

    .footer-cta-btn-wrap {
        justify-content: flex-start;
    }

    .footer-bottom {
        grid-template-columns: 1fr 1fr;
        gap: 2rem 1.5rem;
    }

    .bottom-col-social {
        justify-content: flex-start;
    }
}

@media (max-width: 560px) {
    .footer-container {
        padding: 0 1.5rem;
    }

    .footer-bottom {
        grid-template-columns: 1fr;
        gap: 1.75rem;
    }
}
</style>
