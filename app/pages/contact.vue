<template>
    <div class="page-contact" data-theme="light">
        <div class="contact-viewport">
            <!-- Middle Right Section: Address, Socials, Resume -->
            <section class="middle-section">
                <div class="info-column blur-load delay-100">
                    <!-- Address Block -->
                    <div class="info-group">
                        <h2 class="info-heading">Address</h2>
                        <p class="info-text">
                            <span>{{ locationLine1 }}</span>
                            <span>{{ locationLine2 }}</span>
                        </p>
                    </div>

                    <!-- Direct Email & Phone -->
                    <div class="info-group">
                        <h2 class="info-heading">Direct</h2>
                        <a :href="mailtoUrl" class="info-link">{{ email }}</a>
                        <a :href="`tel:${rawPhone}`" class="info-link">{{ formattedPhone }}</a>
                    </div>

                    <!-- Social Links -->
                    <div class="info-group">
                        <a 
                            v-for="profile in socialProfiles" 
                            :key="profile.network" 
                            :href="profile.url" 
                            target="_blank" 
                            rel="noopener noreferrer" 
                            class="info-link"
                        >
                            {{ profile.network }}
                        </a>
                    </div>

                    <!-- Resume / Careers -->
                    <div class="info-group">
                        <NuxtLink to="/resume" class="info-link">
                            Resume
                        </NuxtLink>
                    </div>
                </div>
            </section>

            <!-- Bottom Section: "Got A Project In Mind?", "LET'S TALK" ↗ and Underline -->
            <footer class="bottom-section blur-load delay-200">
                <p class="project-prompt">Got A Project In Mind?</p>
                <a 
                    :href="mailtoUrl" 
                    class="talk-cta-link" 
                    aria-label="Send an email to Pushkar Patil"
                >
                    <div class="talk-row">
                        <span class="talk-title">LET'S TALK</span>
                        <div class="arrow-container" aria-hidden="true">
                            <svg 
                                class="talk-arrow" 
                                viewBox="0 0 48 48" 
                                fill="none" 
                                stroke="currentColor" 
                                stroke-width="4.5" 
                                stroke-linecap="square" 
                                stroke-linejoin="miter"
                            >
                                <line x1="12" y1="36" x2="36" y2="12" />
                                <polyline points="18 12 36 12 36 30" />
                            </svg>
                        </div>
                    </div>
                    <div class="talk-underline" aria-hidden="true"></div>
                </a>
            </footer>
        </div>
    </div>
</template>

<script setup lang="ts">
useHead({
    title: "Contact | Pushkar Patil",
    meta: [
        { 
            name: "description", 
            content: "Got a project in mind? Let's talk. Contact Pushkar Patil for technology strategy, cloud architecture, FinOps, and Gen AI consulting." 
        }
    ]
})

const { resume } = useResume()

// Extract contact & location information
const email = computed(() => resume.value?.basics?.email || 'patilpushkarp@gmail.com')
const rawPhone = computed(() => resume.value?.basics?.phone || '+917506606405')
const formattedPhone = computed(() => {
    const p = rawPhone.value.trim()
    if (p.startsWith('+91') && p.length === 13) {
        return `+91 ${p.slice(3, 8)} ${p.slice(8)}`
    }
    return p
})

const locationLine1 = computed(() => {
    const loc = resume.value?.basics?.location
    if (loc?.city && loc?.region) {
        return `${loc.city}, ${loc.region}`
    }
    return 'Pune, Maharashtra'
})

const locationLine2 = computed(() => {
    return resume.value?.basics?.location?.country || 'India'
})

// Social Profiles (LinkedIn, GitHub, etc.)
const socialProfiles = computed(() => {
    const profiles = resume.value?.basics?.profiles || []
    if (profiles.length > 0) {
        return profiles
    }
    return [
        { network: 'LinkedIn', url: 'https://www.linkedin.com/in/patilpushkarp/' },
        { network: 'GitHub', url: 'https://github.com/patilpushkarp' }
    ]
})

// Mailto URL with clear inquiry subject
const emailSubject = 'Role / Advisory Inquiry — Pushkar Patil'
const mailtoUrl = computed(() => {
    return `mailto:${email.value}?subject=${encodeURIComponent(emailSubject)}`
})
</script>

<style scoped>
/* =========================================
   PAGE CONTAINER & VIEWPORT
   ========================================= */
.page-contact {
    min-height: 100vh;
    min-height: 100dvh;
    width: 100%;
    background-color: #ffffff;
    color: #000000;
    position: relative;
    box-sizing: border-box;
    display: flex;
    flex-direction: column;
}

.contact-viewport {
    width: 100%;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    box-sizing: border-box;
    padding-top: calc(var(--nav-height, 64px) + clamp(1rem, 2.5vh, 2.5rem));
    padding-bottom: clamp(2rem, 4.5vh, 4rem);
    padding-left: clamp(2rem, 5vw, 5rem);
    padding-right: clamp(2rem, 5vw, 5rem);
}

/* =========================================
   MIDDLE SECTION: CENTER-RIGHT INFO COLUMN
   Starts at ~62% width on desktop to match reference
   ========================================= */
.middle-section {
    flex: 1;
    display: grid;
    grid-template-columns: 1.25fr 0.75fr;
    align-items: center;
    padding: clamp(2rem, 4vh, 4.5rem) 0;
    box-sizing: border-box;
}

.info-column {
    grid-column: 2;
    display: flex;
    flex-direction: column;
    gap: clamp(1.75rem, 3.2vh, 2.4rem);
    text-align: left;
}

.info-group {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
}

.info-heading {
    font-family: var(--font-sans);
    font-size: clamp(0.95rem, 1.1vw, 1.05rem);
    font-weight: 700;
    letter-spacing: -0.01em;
    color: #000000;
    margin: 0 0 0.35rem 0;
    line-height: 1.2;
}

.info-text {
    font-family: var(--font-sans);
    font-size: clamp(0.9rem, 1.05vw, 1rem);
    line-height: 1.5;
    color: #444444;
    margin: 0;
    display: flex;
    flex-direction: column;
    font-weight: 400;
}

.info-link {
    font-family: var(--font-sans);
    font-size: clamp(0.95rem, 1.1vw, 1.05rem);
    font-weight: 600;
    color: #000000;
    text-decoration: none;
    line-height: 1.6;
    width: fit-content;
    display: block;
    transition: opacity 0.2s ease, transform 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.info-link:hover {
    opacity: 0.55;
    transform: translateX(4px);
}

/* =========================================
   BOTTOM SECTION: "GOT A PROJECT IN MIND?", 
   "LET'S TALK", ARROW & HORIZONTAL RULE
   ========================================= */
.bottom-section {
    width: 100%;
    display: flex;
    flex-direction: column;
    box-sizing: border-box;
    margin-top: auto;
}

.project-prompt {
    font-family: var(--font-sans);
    font-size: clamp(1rem, 1.2vw, 1.2rem);
    font-weight: 600;
    color: #000000;
    margin: 0 0 clamp(0.75rem, 1.5vh, 1.25rem) 0;
    letter-spacing: -0.01em;
    line-height: 1.2;
}

.talk-cta-link {
    display: block;
    text-decoration: none;
    color: #000000;
    width: 100%;
    cursor: pointer;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
}

.talk-row {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    width: 100%;
    gap: 1.5rem;
}

.talk-title {
    font-family: var(--font-sans);
    font-size: clamp(3rem, 9.2vw, 8.5rem);
    font-weight: 700;
    letter-spacing: -0.03em;
    line-height: 0.95;
    color: #000000;
    margin: 0;
    white-space: nowrap;
    transition: opacity 0.25s ease, transform 0.35s cubic-bezier(0.16, 1, 0.3, 1);
}

.arrow-container {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    flex-shrink: 0;
    padding-bottom: clamp(0.2rem, 0.8vh, 0.6rem);
}

.talk-arrow {
    width: clamp(2.5rem, 6.5vw, 5.5rem);
    height: clamp(2.5rem, 6.5vw, 5.5rem);
    stroke: #000000;
    transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1);
    transform-origin: center;
}

/* Horizontal underline spanning across the entire container */
.talk-underline {
    width: 100%;
    height: 2.5px;
    background-color: #000000;
    margin-top: clamp(0.75rem, 1.5vw, 1.5rem);
    transition: transform 0.35s ease, opacity 0.25s ease;
}

/* =========================================
   INTERACTIVE HOVER STATES
   ========================================= */
.talk-cta-link:hover .talk-title {
    opacity: 0.8;
}

.talk-cta-link:hover .talk-arrow {
    transform: translate(8px, -8px);
}

/* =========================================
   RESPONSIVE DESIGN (TABLET & MOBILE)
   ========================================= */
@media (max-width: 900px) {
    .middle-section {
        grid-template-columns: 1fr;
        padding: 3rem 0;
    }

    .info-column {
        grid-column: 1;
        gap: 1.75rem;
    }

    .talk-title {
        font-size: clamp(2.6rem, 11vw, 5.5rem);
    }

    .talk-arrow {
        width: clamp(2rem, 8vw, 4rem);
        height: clamp(2rem, 8vw, 4rem);
    }
}

@media (max-width: 640px) {
    .contact-viewport {
        padding-left: 1.5rem;
        padding-right: 1.5rem;
        padding-bottom: 2rem;
    }

    .middle-section {
        padding: 2rem 0;
    }

    .info-column {
        gap: 1.5rem;
    }

    .talk-title {
        font-size: clamp(2.2rem, 11.5vw, 3.5rem);
        letter-spacing: -0.02em;
    }

    .talk-arrow {
        width: clamp(1.8rem, 8vw, 2.75rem);
        height: clamp(1.8rem, 8vw, 2.75rem);
    }

    .talk-underline {
        height: 2px;
        margin-top: 0.75rem;
    }
}
</style>
