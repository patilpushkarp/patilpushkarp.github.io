<script setup lang="ts">
const isDark = ref(false) // Default to light theme since home page is white
const isAtTop = ref(true)
const isLogoHovered = ref(false)
const route = useRoute()
const { resume } = useResume()

// Menu button state & animation
const isButtonCross = ref(false)
const isMenuOpen = ref(false)
const isAnimating = ref(false)

const toggleMenu = () => {
    if (isAnimating.value) return

    if (!isMenuOpen.value) {
        // Step 1: Animate the lines to cross first (slowed down for deliberate choreography)
        isAnimating.value = true
        isButtonCross.value = true

        // Step 2: Then expand the main menu from the top edge
        setTimeout(() => {
            isMenuOpen.value = true
            isAnimating.value = false
        }, 500)
    } else {
        // Step 1: Trigger exit animation (links slide down to base & blur, other texts slide to base)
        isAnimating.value = true
        isMenuOpen.value = false

        // Step 2: Lines revert back to parallel as menu finishes retracting
        setTimeout(() => {
            isButtonCross.value = false
            isAnimating.value = false
        }, 550)
    }
}

const closeMenu = () => {
    if (!isMenuOpen.value && !isButtonCross.value) return
    isMenuOpen.value = false
    setTimeout(() => {
        isButtonCross.value = false
    }, 550)
}

const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && (isMenuOpen.value || isButtonCross.value)) {
        closeMenu()
    }
}

// Lock/unlock body scroll when menu opens/closes
watch(isMenuOpen, (open) => {
    if (typeof document !== 'undefined') {
        if (open) {
            document.body.style.overflow = 'hidden'
        } else {
            document.body.style.overflow = ''
        }
    }
})

// Automatically close menu when route changes
watch(() => route.fullPath, () => {
    closeMenu()
})

onMounted(() => {
    const updateTheme = () => {
        // Find the section currently under the top of the viewport
        const sections = Array.from(document.querySelectorAll('section, header, footer, div[data-theme]')).reverse()
        let currentTheme = 'light' // Default for white background

        // Check scroll position for logo
        isAtTop.value = window.scrollY < 20

        // Check which element is at the navbar position (offset by a bit)
        const checkPoint = window.scrollY + 50

        for (const section of sections) {
            const rect = section.getBoundingClientRect()
            const absoluteTop = rect.top + window.scrollY
            const absoluteBottom = absoluteTop + rect.height

            if (checkPoint >= absoluteTop && checkPoint < absoluteBottom) {
                if (section.hasAttribute('data-theme')) {
                    currentTheme = section.getAttribute('data-theme') || 'light'
                } else {
                    const bg = window.getComputedStyle(section).backgroundColor
                    if (bg === 'rgb(0, 0, 0)' || bg === '#000000' || bg.includes('rgba(0, 0, 0')) {
                        currentTheme = 'dark'
                    } else if (bg === 'rgb(255, 255, 255)' || bg === '#ffffff') {
                        currentTheme = 'light'
                    }
                }
                break
            }
        }
        isDark.value = currentTheme !== 'light'
    }

    window.addEventListener('scroll', updateTheme)
    window.addEventListener('keydown', handleKeyDown)

    // Watch for route changes to update theme after navigation
    watch(() => route.path, () => {
        setTimeout(updateTheme, 100)
        setTimeout(updateTheme, 300)
    })

    // Run immediately
    updateTheme()
    setTimeout(updateTheme, 50)

    onUnmounted(() => {
        window.removeEventListener('scroll', updateTheme)
        window.removeEventListener('keydown', handleKeyDown)
        if (typeof document !== 'undefined') {
            document.body.style.overflow = ''
        }
    })
})
</script>

<template>
    <nav 
        class="navbar" 
        :class="{ 
            'theme-dark': isDark || isMenuOpen, 
            'theme-light': !isDark && !isMenuOpen,
            'is-scrolled': !isAtTop && !isMenuOpen,
            'menu-open': isMenuOpen
        }"
    >
        <div class="nav-container">
            <!-- Left: Logo (kept intact as requested) -->
            <div class="nav-left">
                <NuxtLink 
                    to="/" 
                    class="logo" 
                    @mouseenter="isLogoHovered = true" 
                    @mouseleave="isLogoHovered = false"
                    @click="closeMenu"
                >
                    P<span class="logo-suffix" :class="{ 'collapsed': !isAtTop && !isLogoHovered }">ushkar</span>
                </NuxtLink>
            </div>

            <!-- Right: 2 Parallel Lines Menu Button (upper long, lower short) -->
            <div class="nav-right">
                <button 
                    class="menu-btn" 
                    :class="{ 'is-active': isButtonCross }" 
                    @click="toggleMenu"
                    type="button"
                    aria-label="Toggle navigation menu"
                    :aria-expanded="isMenuOpen"
                >
                    <span class="menu-line line-top"></span>
                    <span class="menu-line line-bottom"></span>
                </button>
            </div>
        </div>
    </nav>

    <!-- Main Menu Overlay expanding from the top edge -->
    <div 
        class="menu-overlay" 
        :class="{ 'is-open': isMenuOpen }"
        :aria-hidden="!isMenuOpen"
    >
        <div class="menu-wrapper">
            <!-- Main Content Row -->
            <div class="menu-main-row">
                <!-- Left: Large Navigation Links with Slide-In From Base & Blur Out -->
                <nav class="menu-nav-links" aria-label="Main navigation">
                    <NuxtLink to="/about" class="nav-large-item" @click="closeMenu">
                        <span class="link-label">About</span>
                    </NuxtLink>
                    <NuxtLink to="/projects" class="nav-large-item" @click="closeMenu">
                        <span class="link-label">Projects</span>
                    </NuxtLink>
                    <NuxtLink to="/experience" class="nav-large-item" @click="closeMenu">
                        <span class="link-label">Experience</span>
                    </NuxtLink>
                    <NuxtLink to="/contact" class="nav-large-item" @click="closeMenu">
                        <span class="link-label">Contact</span>
                    </NuxtLink>
                </nav>

                <!-- Right: Other texts with Slide-In From Base -->
                <div class="menu-info-column">
                    <div class="info-block">
                        <h4 class="info-heading">Resume / CV</h4>
                        <NuxtLink to="/resume" class="info-link resume-accent" @click="closeMenu">
                            View Resume ↗
                        </NuxtLink>
                        <a 
                            href="/Pushkar_Patil_resume.pdf" 
                            download="Pushkar_Patil_Resume.pdf" 
                            class="info-link resume-sublink"
                        >
                            Download PDF ↓
                        </a>
                    </div>

                    <div class="info-block">
                        <h4 class="info-heading">Contact Details</h4>
                        <a 
                            :href="'mailto:' + (resume?.basics?.email || 'patilpushkarp@gmail.com')" 
                            class="info-link email-accent"
                        >
                            {{ resume?.basics?.email || 'patilpushkarp@gmail.com' }}
                        </a>
                        <a 
                            :href="'tel:' + (resume?.basics?.phone || '+917506606405')" 
                            class="info-link phone-accent"
                        >
                            +91 75066 06405
                        </a>
                    </div>

                    <div class="info-block">
                        <h4 class="info-heading">Address</h4>
                        <p class="info-text">
                            <template v-if="resume?.basics?.location">
                                {{ resume.basics.location.city }}, {{ resume.basics.location.region }}<br>
                                {{ resume.basics.location.country }}
                            </template>
                            <template v-else>
                                Pune, Maharashtra<br>
                                India
                            </template>
                        </p>
                    </div>
                </div>
            </div>

            <!-- Bottom Divider & Footer Row with Slide-In From Base -->
            <div class="menu-footer-row">
                <div class="menu-socials">
                    <a 
                        href="https://www.linkedin.com/in/patilpushkarp/" 
                        target="_blank" 
                        rel="noopener noreferrer" 
                        class="social-item"
                    >
                        LinkedIn
                    </a>
                    <a 
                        href="https://github.com/patilpushkarp" 
                        target="_blank" 
                        rel="noopener noreferrer" 
                        class="social-item"
                    >
                        GitHub
                    </a>
                </div>
                <div class="menu-legal">
                    <NuxtLink to="/privacy" class="legal-link" @click="closeMenu">Privacy Policy</NuxtLink>
                    <span class="legal-separator">•</span>
                    <NuxtLink to="/terms" class="legal-link" @click="closeMenu">Terms</NuxtLink>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
/* =========================================
   NAVBAR WRAPPER
   ========================================= */
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 1002; /* Sits comfortably above menu overlay (1001) */
    padding: 1.5rem 0;
    transition: background-color 0.3s ease;
    background: transparent;
    pointer-events: none; /* Allows clicks to pass through empty regions */
}

.nav-container {
    max-width: 100%;
    padding: 0 clamp(2rem, 5vw, 5rem);
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: relative;
    pointer-events: auto; /* Buttons & logo remain interactive */
}

/* =========================================
   THEME STYLES (DARK / LIGHT / OPEN)
   ========================================= */
.navbar.is-scrolled.theme-dark {
    background: rgba(0, 0, 0, 0.72);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    padding: 0.9rem 0;
    border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.navbar.is-scrolled.theme-light {
    background: rgba(255, 255, 255, 0.84);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    padding: 0.9rem 0;
    border-bottom: 1px solid rgba(0, 0, 0, 0.06);
}

.navbar.theme-dark .logo {
    color: #ffffff;
}

.navbar.theme-dark .menu-line {
    background-color: #ffffff;
}

.navbar.theme-light .logo {
    color: #000000;
}

.navbar.theme-light .menu-line {
    background-color: #000000;
}

/* When menu is open, it sits over dark overlay, so items are always white */
.navbar.menu-open .logo {
    color: #ffffff;
}

.navbar.menu-open .menu-line {
    background-color: #ffffff;
}

/* =========================================
   LEFT: LOGO
   ========================================= */
.nav-left {
    display: flex;
    align-items: center;
}

.logo {
    font-family: 'Monsieur La Doulaise', cursive;
    font-size: 2.5rem;
    font-weight: 400;
    text-decoration: none;
    transition: color 0.3s ease;
    min-width: 40px;
    display: inline-flex;
    align-items: baseline;
    cursor: pointer;
    user-select: none;
}

.logo-suffix {
    display: inline-block;
    max-width: 200px;
    opacity: 1;
    overflow: hidden;
    transition: max-width 0.5s ease, opacity 0.5s ease;
    white-space: nowrap;
}

.logo-suffix.collapsed {
    max-width: 0;
    opacity: 0;
}

/* =========================================
   RIGHT: 2 PARALLEL LINES MENU BUTTON
   ========================================= */
.nav-right {
    display: flex;
    align-items: center;
}

.menu-btn {
    background: transparent;
    border: none;
    cursor: pointer;
    padding: 6px 0;
    width: 44px;
    height: 44px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-end;
    gap: 8px;
    position: relative;
    outline: none;
    -webkit-tap-highlight-color: transparent;
}

.menu-line {
    display: block;
    height: 2px;
    border-radius: 2px;
    transform-origin: center;
    transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1),
                width 0.5s cubic-bezier(0.4, 0, 0.2, 1),
                background-color 0.4s ease;
}

/* Upper line is long */
.line-top {
    width: 32px;
}

/* Below line is short */
.line-bottom {
    width: 20px;
}

/* Subtle hover feedback when closed */
.menu-btn:not(.is-active):hover .line-bottom {
    width: 26px;
    transition: width 0.35s ease;
}

/* Active State: The 2 lines animate to a symmetrical cross (X) */
.menu-btn.is-active .line-top {
    width: 32px;
    transform: translateY(5px) rotate(45deg);
}

.menu-btn.is-active .line-bottom {
    width: 32px;
    transform: translateY(-5px) rotate(-45deg);
}

/* =========================================
   MAIN MENU OVERLAY (EXPANDS FROM TOP EDGE)
   ========================================= */
.menu-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100vh;
    height: 100dvh;
    background-color: #111111;
    z-index: 1001;
    display: flex;
    flex-direction: column;
    transform: translateY(-100%);
    /* On exit, slight delay allows links to play opposite blur-out into base before overlay retracts */
    transition: transform 0.85s cubic-bezier(0.7, 0, 0.3, 1) 0.32s, visibility 0.85s 0.32s;
    visibility: hidden;
    overflow-y: auto;
    overflow-x: hidden;
    -webkit-overflow-scrolling: touch;
    pointer-events: none;
}

.menu-overlay.is-open {
    transform: translateY(0);
    visibility: visible;
    pointer-events: auto;
    transition: transform 0.95s cubic-bezier(0.16, 1, 0.3, 1), visibility 0.95s;
}

.menu-wrapper {
    min-height: 100vh;
    min-height: 100dvh;
    max-width: 1400px;
    width: 100%;
    margin: 0 auto;
    padding: calc(var(--nav-height) + 1.5rem) clamp(2rem, 5vw, 5rem) clamp(1.5rem, 3vw, 2.5rem);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    box-sizing: border-box;
}

/* Main Content Row */
.menu-main-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 4rem;
    margin: auto 0;
    padding: 2rem 0;
}

/* =========================================
   MAIN LINKS: SLIDE IN FROM BASE & BLUR OUT
   OPPOSITE ANIMATION ON EXIT
   ========================================= */
.menu-nav-links {
    display: flex;
    flex-direction: column;
    gap: clamp(0.75rem, 1.8vw, 1.5rem);
}

.nav-large-item {
    text-decoration: none;
    color: rgba(255, 255, 255, 0.88);
    font-size: clamp(2.5rem, 5vw, 4.2rem);
    font-weight: 700;
    letter-spacing: -0.01em;
    line-height: 1.15;
    display: inline-block;
    width: fit-content;

    /* Base state (closed/exit): down at base, heavily blurred, transparent */
    transform: translateY(48px);
    filter: blur(14px);
    opacity: 0;

    /* Default / Exit transition: slowed down opposite slide down to base & blur out */
    transition: transform 0.65s cubic-bezier(0.4, 0, 1, 1),
                filter 0.65s ease-in,
                opacity 0.65s ease-in;
    will-change: transform, filter, opacity;
}

/* Hover effect on inner label so it doesn't conflict with base translateY */
.link-label {
    display: inline-block;
    transition: transform 0.35s ease, color 0.3s ease;
}

.nav-large-item:hover .link-label,
.nav-large-item.router-link-active .link-label {
    color: #ffffff;
    transform: translateX(10px);
}

/* ENTER STATE: Slides up from base and blur clears out completely (slowed down) */
.menu-overlay.is-open .nav-large-item {
    transform: translateY(0);
    filter: blur(0px);
    opacity: 1;
    transition: transform 0.95s cubic-bezier(0.16, 1, 0.3, 1),
                filter 0.95s ease-out,
                opacity 0.9s ease-out;
}

/* Staggered entrance on open */
.menu-overlay.is-open .nav-large-item:nth-child(1) { transition-delay: 0.35s; }
.menu-overlay.is-open .nav-large-item:nth-child(2) { transition-delay: 0.48s; }
.menu-overlay.is-open .nav-large-item:nth-child(3) { transition-delay: 0.61s; }
.menu-overlay.is-open .nav-large-item:nth-child(4) { transition-delay: 0.74s; }

/* OPPOSITE ANIMATION ON EXIT: Reverse stagger descending back to base & blurring */
.menu-overlay:not(.is-open) .nav-large-item:nth-child(4) { transition-delay: 0.00s; }
.menu-overlay:not(.is-open) .nav-large-item:nth-child(3) { transition-delay: 0.07s; }
.menu-overlay:not(.is-open) .nav-large-item:nth-child(2) { transition-delay: 0.14s; }
.menu-overlay:not(.is-open) .nav-large-item:nth-child(1) { transition-delay: 0.21s; }

/* =========================================
   OTHER TEXTS: SLIDE IN FROM BASE
   ========================================= */
.menu-info-column {
    display: flex;
    flex-direction: column;
    gap: 3rem;
    min-width: 240px;
    text-align: left;
}

/* Each info block slides in from base (clean slide without blur) */
.info-block {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;

    /* Base state: down at base */
    transform: translateY(35px);
    opacity: 0;

    /* Exit transition */
    transition: transform 0.55s cubic-bezier(0.4, 0, 1, 1), 
                opacity 0.55s ease-in;
    will-change: transform, opacity;
}

/* Enter state for info blocks */
.menu-overlay.is-open .info-block {
    transform: translateY(0);
    opacity: 1;
    transition: transform 0.9s cubic-bezier(0.16, 1, 0.3, 1), 
                opacity 0.9s ease-out;
}

.menu-overlay.is-open .info-block:nth-child(1) { transition-delay: 0.55s; }
.menu-overlay.is-open .info-block:nth-child(2) { transition-delay: 0.70s; }
.menu-overlay.is-open .info-block:nth-child(3) { transition-delay: 0.85s; }

.menu-overlay:not(.is-open) .info-block:nth-child(3) { transition-delay: 0.00s; }
.menu-overlay:not(.is-open) .info-block:nth-child(2) { transition-delay: 0.07s; }
.menu-overlay:not(.is-open) .info-block:nth-child(1) { transition-delay: 0.14s; }

.info-heading {
    color: #ffffff;
    font-size: 0.95rem;
    font-weight: 700;
    letter-spacing: 0.02em;
    margin: 0 0 0.5rem 0;
}

.info-link {
    text-decoration: none;
    font-size: 0.95rem;
    line-height: 1.5;
    transition: color 0.25s ease, opacity 0.25s ease;
    width: fit-content;
}

/* Monochrome + subtle blue-pink accent hover */
.email-accent,
.phone-accent,
.resume-accent {
    color: #e4e4e7;
}

.email-accent:hover,
.phone-accent:hover,
.resume-accent:hover {
    background: var(--accent-gradient);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: transparent;
}

.resume-sublink {
    color: #888888;
    font-size: 0.85rem;
    transition: color 0.25s ease;
}

.resume-sublink:hover {
    color: #ffffff;
}

.info-link:hover {
    color: #ffffff;
}

.info-text {
    color: #a3a3a3;
    font-size: 0.95rem;
    line-height: 1.6;
    margin: 0;
}

/* Bottom: Footer Row with Divider (slides in from base) */
.menu-footer-row {
    border-top: 1px solid rgba(255, 255, 255, 0.12);
    padding-top: 1.5rem;
    margin-top: 0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 2rem;

    /* Base state: down at base */
    transform: translateY(30px);
    opacity: 0;

    /* Exit transition */
    transition: transform 0.55s cubic-bezier(0.4, 0, 1, 1), 
                opacity 0.55s ease-in;
    will-change: transform, opacity;
}

/* Enter state for footer row */
.menu-overlay.is-open .menu-footer-row {
    transform: translateY(0);
    opacity: 1;
    transition: transform 0.9s cubic-bezier(0.16, 1, 0.3, 1) 0.92s, 
                opacity 0.9s ease-out 0.92s;
}

.menu-overlay:not(.is-open) .menu-footer-row {
    transition-delay: 0.00s;
}

.menu-socials {
    display: flex;
    align-items: center;
    gap: 2rem;
    flex-wrap: wrap;
}

.social-item {
    color: #888888;
    font-size: 0.85rem;
    text-decoration: underline;
    text-underline-offset: 4px;
    transition: color 0.25s ease;
}

.social-item:hover {
    color: #ffffff;
}

.menu-legal {
    display: flex;
    align-items: center;
    gap: 0.75rem;
}

.legal-link {
    color: #888888;
    font-size: 0.85rem;
    text-decoration: underline;
    text-underline-offset: 4px;
    transition: color 0.25s ease;
    cursor: pointer;
}

.legal-link:hover {
    color: #ffffff;
}

.legal-separator {
    color: #555555;
    font-size: 0.75rem;
}

/* =========================================
   RESPONSIVE (TABLET & MOBILE)
   ========================================= */
@media (max-width: 900px) {
    .menu-main-row {
        flex-direction: column;
        align-items: flex-start;
        gap: 2.5rem;
        padding: 1.5rem 0;
    }

    .menu-info-column {
        flex-direction: row;
        flex-wrap: wrap;
        gap: 2.5rem;
        min-width: 100%;
    }
}

@media (max-width: 640px) {
    .menu-wrapper {
        padding: calc(var(--nav-height) + 1.25rem) 1.5rem 1.5rem 1.5rem;
    }

    .nav-container {
        padding: 0 1.5rem;
    }

    .nav-large-item {
        font-size: clamp(2rem, 8vw, 2.75rem);
    }

    .menu-info-column {
        flex-direction: column;
        gap: 2rem;
    }

    .menu-footer-row {
        flex-direction: column;
        align-items: flex-start;
        gap: 1.25rem;
    }
}
</style>
