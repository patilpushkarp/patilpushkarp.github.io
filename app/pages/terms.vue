<template>
    <div class="page-legal" data-theme="light">
        <div class="container section">
            <!-- Header Section -->
            <header class="legal-hero blur-load">
                <div class="hero-top-row">
                    <span class="status-badge">
                        <span class="status-dot"></span>
                        Active Agreement &bull; October 2026
                    </span>

                    <!-- Legal Tab Switcher -->
                    <div class="legal-tabs">
                        <NuxtLink to="/privacy" class="tab-item">Privacy Policy</NuxtLink>
                        <NuxtLink to="/terms" class="tab-item active">Terms of Service</NuxtLink>
                    </div>
                </div>

                <h1 class="hero-title">
                    Terms of <span class="italic-serif">Service</span>.
                </h1>

                <p class="hero-desc">
                    Clear guidelines governing intellectual property, portfolio showcases, fair recruitment use, and technology consulting disclaimers.
                </p>
            </header>

            <!-- Highlights / Summary at a Glance -->
            <section class="highlights-grid blur-load delay-100">
                <div class="highlight-card">
                    <div class="card-icon-box">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z"/>
                            <polyline points="14 2 14 8 20 8"/>
                            <path d="m9 15 2 2 4-4"/>
                        </svg>
                    </div>
                    <h3 class="card-title">Intellectual Property</h3>
                    <p class="card-text">
                        All original architecture case studies, writing, and custom software code remain the property of Pushkar Patil.
                    </p>
                </div>

                <div class="highlight-card">
                    <div class="card-icon-box">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
                            <polyline points="7 10 12 15 17 10"/>
                            <line x1="12" x2="12" y1="15" y2="3"/>
                        </svg>
                    </div>
                    <h3 class="card-title">Hiring & Fair Use</h3>
                    <p class="card-text">
                        Full authorization to download the resume PDF, share links, and review credentials for employment evaluation.
                    </p>
                </div>

                <div class="highlight-card">
                    <div class="card-icon-box">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <circle cx="12" cy="12" r="10"/>
                            <line x1="12" x2="12" y1="8" y2="12"/>
                            <line x1="12" x2="12.01" y1="16" y2="16"/>
                        </svg>
                    </div>
                    <h3 class="card-title">Advisory Disclaimer</h3>
                    <p class="card-text">
                        Case studies and articles reflect individual experience and personal insights, not formal corporate liability.
                    </p>
                </div>

                <div class="highlight-card">
                    <div class="card-icon-box">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M12 2a10 10 0 1 0 10 10H12V2z"/>
                            <path d="M12 2a10 10 0 0 1 10 10h-10V2z"/>
                            <path d="M12 12 2.1 12a10 10 0 0 0 9.9 10V12z"/>
                        </svg>
                    </div>
                    <h3 class="card-title">Jurisdiction</h3>
                    <p class="card-text">
                        Governed under the laws of India, with legal jurisdiction situated in Pune, Maharashtra.
                    </p>
                </div>
            </section>

            <!-- Main Content Layout (Sidebar + Article Sections) -->
            <div class="content-layout blur-load delay-200">
                <!-- Sticky Table of Contents -->
                <aside class="sidebar-wrapper">
                    <div class="sidebar-sticky">
                        <div class="toc-header">
                            <span class="toc-title">Table of Contents</span>
                            <span class="toc-count">8 Sections</span>
                        </div>
                        <nav class="toc-nav" aria-label="Terms sections">
                            <a 
                                v-for="(section, index) in sections" 
                                :key="section.id" 
                                :href="`#${section.id}`"
                                class="toc-link"
                                :class="{ active: activeSection === section.id }"
                                @click.prevent="scrollTo(section.id)"
                            >
                                <span class="toc-num">{{ String(index + 1).padStart(2, '0') }}</span>
                                <span class="toc-text">{{ section.title }}</span>
                            </a>
                        </nav>

                        <div class="sidebar-card">
                            <span class="sidebar-card-title">Consulting Inquiries</span>
                            <p class="sidebar-card-sub">Discussing technology strategy, FinOps, or custom engineering engagements.</p>
                            <a :href="`mailto:${email}`" class="sidebar-action-btn">
                                Contact Pushkar &rarr;
                            </a>
                        </div>
                    </div>
                </aside>

                <!-- Detailed Terms Sections -->
                <article class="article-body">
                    <!-- 1. Agreement to Terms -->
                    <section id="agreement" class="doc-card">
                        <div class="doc-header">
                            <span class="doc-num">01</span>
                            <h2 class="doc-title">Agreement to Terms</h2>
                        </div>
                        <p>
                            By accessing or browsing this website (<NuxtLink to="/" class="editorial-link">patilpushkarp.github.io</NuxtLink>), you signify that you have read, recognized, and accepted these Terms of Service in full.
                        </p>
                        <p>
                            These terms establish a mutual understanding regarding the use of this digital portfolio, its underlying software, downloadable resume documents, and any professional interactions initiated through this platform.
                        </p>
                        <div class="callout-box">
                            <span class="callout-label">Summary</span>
                            <p class="callout-text">
                                If you do not agree with these conditions, you may respectfully discontinue your session and refrain from downloading or redistributing site assets.
                            </p>
                        </div>
                    </section>

                    <!-- 2. Intellectual Property & Case Studies -->
                    <section id="intellectual-property" class="doc-card">
                        <div class="doc-header">
                            <span class="doc-num">02</span>
                            <h2 class="doc-title">Intellectual Property & Portfolio Showcases</h2>
                        </div>
                        <p>
                            All original materials presented on this website—including technical whitepapers, system architecture flowcharts, frontend visual designs, custom interactive UI components, and case writeups—are the intellectual property of <strong>Pushkar Patil</strong>.
                        </p>
                        <div class="info-categories">
                            <div class="category-item">
                                <h4 class="category-name">Third-Party Trademarks & Past Clients</h4>
                                <p class="category-desc">
                                    References to external brands, client engagements (e.g., Accenture Strategy, Deloitte USI), academic institutions (e.g., VJTI, IIM Udaipur), or cloud technologies (e.g., AWS, Databricks, IBM Apptio) are made solely to describe factual historical career milestones and skills. All third-party trademarks remain the property of their respective holders.
                                </p>
                            </div>
                        </div>
                    </section>

                    <!-- 3. Permitted Use & Resume Access -->
                    <section id="permitted-use" class="doc-card">
                        <div class="doc-header">
                            <span class="doc-num">03</span>
                            <h2 class="doc-title">Permitted Use & Resume Download</h2>
                        </div>
                        <p>
                            You are granted a limited, revocable, and non-exclusive license to use this site for legitimate personal and professional evaluation:
                        </p>
                        <ul class="custom-bullet-list">
                            <li><strong>Recruitment & Hiring Evaluation:</strong> You are explicitly authorized to download, save, and review the curriculum vitae (resume PDF) for candidate evaluation, speaking opportunities, or consulting engagements.</li>
                            <li><strong>Sharing & Referrals:</strong> You may share direct links to case studies or portfolio pages provided attribution to Pushkar Patil is preserved.</li>
                            <li><strong>Restricted Conduct:</strong> Automated scraping, unauthorized mirroring, malicious vulnerability scanning, or copying bespoke UI code for commercial resale is strictly prohibited.</li>
                        </ul>
                    </section>

                    <!-- 4. Consulting & Advisory Disclaimer -->
                    <section id="consulting-disclaimer" class="doc-card">
                        <div class="doc-header">
                            <span class="doc-num">04</span>
                            <h2 class="doc-title">Consulting & Advisory Disclaimer</h2>
                        </div>
                        <p>
                            The insights, code snippets, financial metrics, and architectural patterns shared on this site are for demonstrative and portfolio purposes.
                        </p>
                        <p>
                            While every effort is made to provide accurate and innovative engineering perspectives, the content does not constitute formal corporate financial, investment, or legal counsel. Formal advisory engagements require a mutually executed written consulting statement of work.
                        </p>
                    </section>

                    <!-- 5. Third-Party Links & Open Source Repositories -->
                    <section id="third-party" class="doc-card">
                        <div class="doc-header">
                            <span class="doc-num">05</span>
                            <h2 class="doc-title">Third-Party Platforms & Code Repositories</h2>
                        </div>
                        <p>
                            Certain portfolio features link directly to third-party services—including GitHub repositories and professional profiles on LinkedIn.
                        </p>
                        <p>
                            I bear no responsibility for the uptime, terms, or privacy practices of these third-party platforms. Code distributed under specific open-source licenses (e.g., MIT, Apache 2.0) on GitHub is governed by the terms specified in those respective repositories.
                        </p>
                    </section>

                    <!-- 6. Limitation of Liability -->
                    <section id="liability" class="doc-card">
                        <div class="doc-header">
                            <span class="doc-num">06</span>
                            <h2 class="doc-title">Limitation of Liability</h2>
                        </div>
                        <p>
                            This website is provided on an "as is" and "as available" basis without warranties of any kind, whether statutory, express, or implied.
                        </p>
                        <p>
                            To the maximum extent permitted by applicable law, Pushkar Patil shall not be held liable for any direct, indirect, incidental, special, or consequential damages resulting from your use of, or inability to access, this website or reliance on its content.
                        </p>
                    </section>

                    <!-- 7. Governing Law & Jurisdiction -->
                    <section id="governing-law" class="doc-card">
                        <div class="doc-header">
                            <span class="doc-num">07</span>
                            <h2 class="doc-title">Governing Law & Legal Jurisdiction</h2>
                        </div>
                        <p>
                            These Terms of Service, along with any disputes or legal proceedings arising from your access to or use of this website, shall be governed by and construed in accordance with the laws of <strong>India</strong>.
                        </p>
                        <p>
                            Any legal dispute or claim arising under these terms shall be submitted to the exclusive jurisdiction of the competent courts of law in <strong>Pune, Maharashtra, India</strong>.
                        </p>
                    </section>

                    <!-- 8. Modifications & Contact -->
                    <section id="contact" class="doc-card">
                        <div class="doc-header">
                            <span class="doc-num">08</span>
                            <h2 class="doc-title">Modifications & Contact Inquiries</h2>
                        </div>
                        <p>
                            I reserve the right to revise or update these Terms of Service periodically to reflect changes in legal standards, consulting offerings, or site architecture. Updates will be denoted by the revised Effective Date at the top of this page.
                        </p>
                        <div class="identity-card">
                            <div class="identity-meta">
                                <span class="id-name">Pushkar Patil</span>
                                <span class="id-role">Technology Strategy Consultant</span>
                                <span class="id-location">Pune, Maharashtra, India</span>
                            </div>
                            <div class="identity-actions">
                                <a :href="`mailto:${email}`" class="contact-pill-btn">
                                    <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2">
                                        <rect width="20" height="16" x="2" y="4" rx="2"/>
                                        <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/>
                                    </svg>
                                    {{ email }}
                                </a>
                            </div>
                        </div>
                    </section>
                </article>
            </div>

            <!-- Bottom Cross-Navigation Card -->
            <div class="legal-footer-banner blur-load delay-300">
                <div class="banner-content">
                    <span class="banner-tag">Data Transparency</span>
                    <h3 class="banner-title">Questions about your data?</h3>
                    <p class="banner-text">Read my transparent disclosures regarding cookies, data storage, and your rights.</p>
                </div>
                <div class="banner-action">
                    <NuxtLink to="/privacy" class="banner-btn">
                        View Privacy Policy &rarr;
                    </NuxtLink>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts">
const { resume } = useResume()
const email = computed(() => resume.value?.basics?.email || 'patilpushkarp@gmail.com')

const sections = [
    { id: 'agreement', title: 'Agreement to Terms' },
    { id: 'intellectual-property', title: 'Intellectual Property' },
    { id: 'permitted-use', title: 'Permitted Use & Resume' },
    { id: 'consulting-disclaimer', title: 'Consulting Disclaimer' },
    { id: 'third-party', title: 'Third-Party Links' },
    { id: 'liability', title: 'Limitation of Liability' },
    { id: 'governing-law', title: 'Governing Law' },
    { id: 'contact', title: 'Modifications & Contact' },
]

const activeSection = ref('agreement')

const scrollTo = (id: string) => {
    const el = document.getElementById(id)
    if (el) {
        const offset = 100
        const bodyRect = document.body.getBoundingClientRect().top
        const elementRect = el.getBoundingClientRect().top
        const elementPosition = elementRect - bodyRect
        const offsetPosition = elementPosition - offset

        window.scrollTo({
            top: offsetPosition,
            behavior: 'smooth'
        })
        activeSection.value = id
    }
}

onMounted(() => {
    const observer = new IntersectionObserver(
        (entries) => {
            for (const entry of entries) {
                if (entry.isIntersecting) {
                    activeSection.value = entry.target.id
                }
            }
        },
        { rootMargin: '-120px 0px -60% 0px' }
    )

    sections.forEach((s) => {
        const el = document.getElementById(s.id)
        if (el) observer.observe(el)
    })

    onUnmounted(() => observer.disconnect())
})

useHead({
    title: 'Terms of Service | Pushkar Patil',
    meta: [
        { name: 'description', content: 'Terms of Service for accessing and reviewing Pushkar Patil’s personal portfolio and technology consulting website.' }
    ]
})
</script>

<style scoped>
.page-legal {
    min-height: 100vh;
    padding-top: calc(var(--nav-height) + 2rem);
    background-color: #fafafa;
    color: #111111;
    padding-bottom: 6rem;
}

/* =========================================
   HERO HEADER
   ========================================= */
.legal-hero {
    padding-top: 2rem;
    padding-bottom: 3.5rem;
    border-bottom: 1px solid #e5e5e5;
    margin-bottom: 3rem;
}

.hero-top-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1.5rem;
    flex-wrap: wrap;
    margin-bottom: 1.75rem;
}

.status-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.4rem 1rem;
    border-radius: 9999px;
    background: #ffffff;
    border: 1px solid #e5e5e5;
    font-size: 0.8rem;
    font-weight: 600;
    color: #555555;
    letter-spacing: 0.03em;
    text-transform: uppercase;
}

.status-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background-color: #10b981;
    box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.2);
}

/* Luxury Segmented Tabs */
.legal-tabs {
    display: inline-flex;
    align-items: center;
    background: #ebebeb;
    padding: 4px;
    border-radius: 9999px;
}

.tab-item {
    padding: 0.45rem 1.25rem;
    border-radius: 9999px;
    font-size: 0.85rem;
    font-weight: 600;
    color: #666666;
    text-decoration: none;
    transition: all 0.25s ease;
}

.tab-item.active {
    background: #111111;
    color: #ffffff;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);
}

.tab-item:not(.active):hover {
    color: #000000;
}

.hero-title {
    font-size: clamp(2.8rem, 6vw, 4.8rem);
    font-weight: 700;
    line-height: 1.08;
    color: #111111;
    margin-bottom: 1.25rem;
    letter-spacing: -0.02em;
}

.italic-serif {
    font-family: var(--font-display);
    font-style: italic;
    font-weight: 400;
}

.hero-desc {
    font-size: clamp(1.05rem, 2vw, 1.25rem);
    line-height: 1.6;
    color: #555555;
    max-width: 780px;
}

/* =========================================
   HIGHLIGHTS GRID
   ========================================= */
.highlights-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem;
    margin-bottom: 4rem;
}

.highlight-card {
    background: #ffffff;
    border: 1px solid #ebebeb;
    border-radius: 1.25rem;
    padding: 1.75rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.highlight-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 28px rgba(0, 0, 0, 0.05);
}

.card-icon-box {
    width: 44px;
    height: 44px;
    border-radius: 12px;
    background: #f4f4f4;
    color: #111111;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 0.25rem;
}

.card-icon-box svg {
    width: 22px;
    height: 22px;
}

.card-title {
    font-size: 1.05rem;
    font-weight: 700;
    color: #111111;
    margin: 0;
}

.card-text {
    font-size: 0.9rem;
    line-height: 1.55;
    color: #666666;
    margin: 0;
}

/* =========================================
   LAYOUT: SIDEBAR + ARTICLE
   ========================================= */
.content-layout {
    display: grid;
    grid-template-columns: 280px 1fr;
    gap: 4rem;
    align-items: flex-start;
}

/* Sticky Sidebar */
.sidebar-sticky {
    position: sticky;
    top: calc(var(--nav-height) + 2rem);
    display: flex;
    flex-direction: column;
    gap: 1.75rem;
}

.toc-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-bottom: 0.75rem;
    border-bottom: 1px solid #e5e5e5;
}

.toc-title {
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #888888;
}

.toc-count {
    font-size: 0.75rem;
    font-weight: 600;
    color: #aaaaaa;
}

.toc-nav {
    display: flex;
    flex-direction: column;
    gap: 0.25rem;
}

.toc-link {
    display: flex;
    align-items: baseline;
    gap: 0.75rem;
    padding: 0.55rem 0.75rem;
    border-radius: 8px;
    text-decoration: none;
    font-size: 0.9rem;
    color: #666666;
    transition: all 0.2s ease;
}

.toc-num {
    font-size: 0.75rem;
    font-family: monospace;
    color: #aaaaaa;
    transition: color 0.2s ease;
}

.toc-text {
    font-weight: 500;
}

.toc-link:hover {
    background: rgba(0, 0, 0, 0.04);
    color: #000000;
}

.toc-link.active {
    background: #ffffff;
    color: #111111;
    font-weight: 700;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
    border: 1px solid #ebebeb;
}

.toc-link.active .toc-num {
    color: #3b82f6;
    font-weight: 700;
}

.sidebar-card {
    background: #ffffff;
    border: 1px solid #ebebeb;
    border-radius: 1rem;
    padding: 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
}

.sidebar-card-title {
    font-size: 0.95rem;
    font-weight: 700;
    color: #111111;
}

.sidebar-card-sub {
    font-size: 0.82rem;
    color: #666666;
    line-height: 1.45;
    margin: 0;
}

.sidebar-action-btn {
    display: inline-block;
    margin-top: 0.5rem;
    font-size: 0.85rem;
    font-weight: 700;
    color: #111111;
    text-decoration: none;
    transition: transform 0.2s ease;
}

.sidebar-action-btn:hover {
    transform: translateX(4px);
}

/* =========================================
   ARTICLE SECTIONS
   ========================================= */
.article-body {
    display: flex;
    flex-direction: column;
    gap: 2.5rem;
    max-width: 860px;
}

.doc-card {
    background: #ffffff;
    border: 1px solid #ebebeb;
    border-radius: 1.5rem;
    padding: clamp(2rem, 4vw, 3rem);
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
    transition: border-color 0.3s ease;
    scroll-margin-top: calc(var(--nav-height) + 2rem);
}

.doc-card:hover {
    border-color: #dcdcdc;
}

.doc-header {
    display: flex;
    align-items: baseline;
    gap: 1rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid #f0f0f0;
}

.doc-num {
    font-size: 0.95rem;
    font-weight: 700;
    font-family: monospace;
    color: #3b82f6;
    letter-spacing: 0.05em;
}

.doc-title {
    font-family: var(--font-sans);
    font-size: clamp(1.4rem, 2.5vw, 1.8rem);
    font-weight: 700;
    color: #111111;
    margin: 0;
    letter-spacing: -0.01em;
}

.doc-card p {
    font-size: 1.05rem;
    line-height: 1.75;
    color: #444444;
    margin: 0;
}

.editorial-link {
    color: #111111;
    font-weight: 600;
    text-decoration: underline;
    text-underline-offset: 4px;
}

/* Custom Callout Box */
.callout-box {
    margin-top: 0.75rem;
    padding: 1.5rem 1.75rem;
    border-radius: 1rem;
    background: #f4f4f5;
    border: 1px solid #e4e4e7;
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
}

.callout-label {
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: #18181b;
}

.callout-text {
    font-size: 0.95rem !important;
    line-height: 1.6 !important;
    color: #555555 !important;
}

/* Info Categories Grid */
.info-categories {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.25rem;
    margin-top: 0.5rem;
}

.category-item {
    background: #f9f9f9;
    border: 1px solid #eeeeee;
    border-radius: 1rem;
    padding: 1.5rem;
}

.category-name {
    font-size: 1rem;
    font-weight: 700;
    color: #111111;
    margin: 0 0 0.5rem 0;
}

.category-desc {
    font-size: 0.95rem !important;
    line-height: 1.65 !important;
    color: #555555 !important;
}

/* Custom Bullet List */
.custom-bullet-list {
    list-style: none;
    padding: 0;
    margin: 0.5rem 0;
    display: flex;
    flex-direction: column;
    gap: 1rem;
}

.custom-bullet-list li {
    font-size: 1.02rem;
    line-height: 1.65;
    color: #444444;
    position: relative;
    padding-left: 1.75rem;
}

.custom-bullet-list li::before {
    content: '';
    position: absolute;
    left: 0;
    top: 0.55rem;
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: var(--accent-gradient);
}

/* Identity Card */
.identity-card {
    margin-top: 0.75rem;
    background: #111111;
    color: #ffffff;
    border-radius: 1.25rem;
    padding: 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 2rem;
    flex-wrap: wrap;
}

.identity-meta {
    display: flex;
    flex-direction: column;
    gap: 0.3rem;
}

.id-name {
    font-size: 1.35rem;
    font-weight: 700;
    color: #ffffff;
}

.id-role {
    font-size: 0.95rem;
    color: #a3a3a3;
}

.id-location {
    font-size: 0.85rem;
    color: #777777;
}

.contact-pill-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    padding: 0.85rem 1.6rem;
    border-radius: 9999px;
    background: #ffffff;
    color: #111111;
    font-size: 0.9rem;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.25s ease;
}

.contact-pill-btn:hover {
    background: var(--accent-gradient);
    color: #ffffff;
    transform: translateY(-2px);
}

/* =========================================
   BOTTOM BANNER
   ========================================= */
.legal-footer-banner {
    margin-top: 5rem;
    background: #ffffff;
    border: 1px solid #e5e5e5;
    border-radius: 1.5rem;
    padding: 2.5rem 3rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 2rem;
    flex-wrap: wrap;
}

.banner-content {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
    max-width: 600px;
}

.banner-tag {
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: #888888;
}

.banner-title {
    font-size: 1.45rem;
    font-weight: 700;
    color: #111111;
    margin: 0;
}

.banner-text {
    font-size: 0.95rem;
    color: #666666;
    margin: 0;
}

.banner-btn {
    display: inline-block;
    padding: 0.9rem 1.8rem;
    border-radius: 9999px;
    background: #111111;
    color: #ffffff;
    font-size: 0.9rem;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.25s ease;
}

.banner-btn:hover {
    background: #333333;
    transform: translateX(4px);
}

/* =========================================
   RESPONSIVE
   ========================================= */
@media (max-width: 1100px) {
    .highlights-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 900px) {
    .content-layout {
        grid-template-columns: 1fr;
    }

    .sidebar-wrapper {
        display: none;
    }

    .legal-footer-banner {
        flex-direction: column;
        align-items: flex-start;
        padding: 2rem;
    }
}

@media (max-width: 640px) {
    .highlights-grid {
        grid-template-columns: 1fr;
    }

    .hero-top-row {
        flex-direction: column;
        align-items: flex-start;
    }

    .identity-card {
        flex-direction: column;
        align-items: flex-start;
    }
}
</style>
