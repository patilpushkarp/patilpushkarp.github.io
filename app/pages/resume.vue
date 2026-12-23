<template>
    <div class="page-resume" data-theme="dark">
        <!-- Main Layout Wrapper with Side Action Docks -->
        <div class="resume-layout-wrapper">
            
            <!-- LEFT SIDE DOCK -->
            <aside class="resume-side-nav side-nav-left" aria-label="Page Navigation">
                <NuxtLink to="/" class="side-btn back-btn" title="Back to Home">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <line x1="19" y1="12" x2="5" y2="12"></line>
                        <polyline points="12 19 5 12 12 5"></polyline>
                    </svg>
                    <span>Back to Home</span>
                </NuxtLink>
            </aside>

            <!-- CENTER: Resume Paper Stage (Strict 1-Page Layout) -->
            <div class="resume-sheet-container">
                <article class="resume-paper blur-load" v-if="resume" data-theme="light">
                    
                    <!-- TOP HEADER -->
                    <header class="resume-header">
                        <!-- Left: Identity Block with Accent Bar -->
                        <div class="identity-block">
                            <div class="accent-notch" aria-hidden="true"></div>
                            <div class="name-meta">
                                <h1 class="first-name">{{ nameParts.first }}</h1>
                                <h2 class="last-name">{{ nameParts.rest }}</h2>
                                <p class="role-title">{{ resume.basics.label }}</p>
                            </div>
                        </div>

                        <!-- Right: Contact Card Table with Underlines -->
                        <div class="contact-card">
                            <div class="contact-row" v-if="resume.basics.phone">
                                <span class="contact-icon contact-icon-text">M</span>
                                <a :href="`tel:${resume.basics.phone}`" class="contact-value">{{ formattedPhone }}</a>
                            </div>

                            <div class="contact-row" v-if="resume.basics.email">
                                <span class="contact-icon contact-icon-text">@</span>
                                <a :href="`mailto:${resume.basics.email}`" class="contact-value">{{ resume.basics.email }}</a>
                            </div>

                            <div class="contact-row" v-if="websiteUrl">
                                <span class="contact-icon contact-icon-text">W</span>
                                <a :href="websiteUrl" target="_blank" rel="noopener noreferrer" class="contact-value">{{ websiteDisplay }}</a>
                            </div>

                            <div class="contact-row" v-if="locationDisplay">
                                <span class="contact-icon">
                                    <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                                        <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path>
                                        <circle cx="12" cy="10" r="3"></circle>
                                    </svg>
                                </span>
                                <span class="contact-value">{{ locationDisplay }}</span>
                            </div>
                        </div>
                    </header>

                    <!-- 2-COLUMN MAIN BODY -->
                    <div class="resume-grid">
                        
                        <!-- LEFT COLUMN (Main Content) -->
                        <div class="col-main">
                            
                            <!-- SUMMARY SECTION (Concise 2-3 lines) -->
                            <section class="resume-section section-summary">
                                <h3 class="section-title">SUMMARY</h3>
                                <div class="summary-body">
                                    <p>{{ conciseSummary }}</p>
                                </div>
                            </section>

                            <!-- WORK EXPERIENCE SECTION -->
                            <section class="resume-section section-experience">
                                <h3 class="section-title">WORK EXPERIENCE</h3>

                                <div v-for="(job, idx) in formattedWork" :key="idx" class="experience-item">
                                    <div class="item-meta">
                                        <h4 class="job-role">{{ job.position }}</h4>
                                        <div class="job-company-date">
                                            <span class="company-name">{{ job.company }}</span>
                                            <span class="separator">|</span>
                                            <span class="job-dates">{{ job.dateRange }}</span>
                                        </div>
                                    </div>

                                    <ul class="bullet-list">
                                        <li v-for="(bullet, bIdx) in job.bullets" :key="bIdx">
                                            {{ bullet }}
                                        </li>
                                    </ul>
                                </div>
                            </section>

                            <!-- PROJECTS SECTION (Strictly First 3 Projects, 1 Line Each) -->
                            <section class="resume-section section-projects" v-if="displayProjects.length">
                                <h3 class="section-title">PROJECTS</h3>
                                <div class="projects-list">
                                    <div v-for="(project, pIdx) in displayProjects" :key="pIdx" class="project-entry">
                                        <span class="project-name">{{ project.name }}:{{ '\u00A0' }}</span>
                                        <span class="project-desc">{{ project.description }}</span>
                                        <a v-if="project.url" :href="project.url" target="_blank" rel="noopener noreferrer" class="project-link">
                                            [{{ project.linkText }}]
                                        </a>
                                    </div>
                                </div>
                            </section>

                        </div>

                        <!-- RIGHT COLUMN (Sidebar) -->
                        <aside class="col-sidebar">
                            
                            <!-- PROFILE PHOTO (Right column, above education) -->
                            <div class="photo-container" v-if="showPhoto">
                                <div class="photo-frame">
                                    <img 
                                        src="/pushkar-portrait.jpg" 
                                        :alt="resume.basics.name" 
                                        class="profile-photo"
                                        loading="eager"
                                    />
                                </div>
                            </div>

                            <!-- EDUCATION SECTION -->
                            <section class="resume-section section-education">
                                <h3 class="section-title line-title">
                                    <span>EDUCATION</span>
                                </h3>

                                <div v-for="(edu, eIdx) in formattedEducation" :key="eIdx" class="education-item">
                                    <h4 class="degree-title">{{ edu.degreeClean }}</h4>
                                    <div class="institution-name">{{ edu.institution }}</div>
                                    <div class="edu-date-score">
                                        <span class="edu-dates">{{ edu.dateRange }}</span>
                                        <span v-if="edu.score" class="edu-score">· Score: {{ edu.score }}</span>
                                    </div>
                                </div>
                            </section>

                            <!-- SKILLS SECTION -->
                            <section class="resume-section section-skills">
                                <h3 class="section-title line-title">
                                    <span>SKILLS</span>
                                </h3>

                                <!-- Technical -->
                                <div class="skills-group">
                                    <h4 class="skills-subheading">Technical & Data</h4>
                                    <ul class="skills-bullets">
                                        <li>System Architecture</li>
                                        <li>Python, SQL & JavaScript</li>
                                        <li>Databricks & ELT Pipelines</li>
                                        <li>IBM Apptio & Matillion</li>
                                        <li>RESTful APIs & Microservices</li>
                                    </ul>
                                </div>

                                <!-- Cloud & DevOps -->
                                <div class="skills-group">
                                    <h4 class="skills-subheading">Cloud & DevOps</h4>
                                    <ul class="skills-bullets">
                                        <li>AWS (S3, Redshift, EC2, Lambda)</li>
                                        <li>Google Cloud Functions & Azure</li>
                                        <li>Docker, CI/CD & Git</li>
                                    </ul>
                                </div>

                                <!-- Frameworks & Tools -->
                                <div class="skills-group">
                                    <h4 class="skills-subheading">Frameworks & Libraries</h4>
                                    <ul class="skills-bullets">
                                        <li>FastAPI & Flask</li>
                                        <li>Pandas, NumPy & Plotly</li>
                                        <li>Vue.js & Nuxt 3</li>
                                    </ul>
                                </div>

                                <!-- Strategy & Management -->
                                <div class="skills-group">
                                    <h4 class="skills-subheading">Strategy & FinOps</h4>
                                    <ul class="skills-bullets">
                                        <li>Cloud Cost Optimization & FinOps</li>
                                        <li>IT Financial Management</li>
                                        <li>Gen AI Solutions & PoCs</li>
                                        <li>Agile & Scrum Methodologies</li>
                                    </ul>
                                </div>

                                <!-- Languages -->
                                <div class="skills-group">
                                    <h4 class="skills-subheading">Languages</h4>
                                    <ul class="skills-bullets">
                                        <li>English (Fluent), Hindi, Marathi</li>
                                    </ul>
                                </div>
                            </section>

                        </aside>

                    </div>

                </article>
            </div>

            <!-- RIGHT SIDE DOCK -->
            <aside class="resume-side-nav side-nav-right" aria-label="Resume Actions">
                <a :href="resumePdfLink" download="Pushkar_Patil_Resume.pdf" class="side-btn primary-btn" title="Download PDF resume">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                        <polyline points="7 10 12 15 17 10"></polyline>
                        <line x1="12" y1="15" x2="12" y2="3"></line>
                    </svg>
                    <span>Download PDF</span>
                </a>

                <button @click="showPhoto = !showPhoto" class="side-btn secondary-btn" :title="showPhoto ? 'Hide photo' : 'Show photo'">
                    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
                        <circle cx="8.5" cy="8.5" r="1.5"></circle>
                        <polyline points="21 15 16 10 5 21"></polyline>
                    </svg>
                    <span>{{ showPhoto ? 'Hide Photo' : 'Show Photo' }}</span>
                </button>

                <button @click="downloadAsPdf" class="side-btn secondary-btn" title="Print or save this 1-page view as PDF">
                    <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
                        <polyline points="14 2 14 8 20 8"></polyline>
                        <line x1="12" y1="18" x2="12" y2="12"></line>
                        <polyline points="9 15 12 18 15 15"></polyline>
                    </svg>
                    <span>Print / Save PDF</span>
                </button>
            </aside>

        </div>

        <!-- Mobile Floating Action Bar (Only visible on screens <= 1120px) -->
        <nav class="mobile-actions-bar" aria-label="Mobile Actions">
            <NuxtLink to="/" class="mobile-action-btn" title="Back to Home">
                <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <line x1="19" y1="12" x2="5" y2="12"></line>
                    <polyline points="12 19 5 12 12 5"></polyline>
                </svg>
                <span>Home</span>
            </NuxtLink>

            <button @click="showPhoto = !showPhoto" class="mobile-action-btn" :title="showPhoto ? 'Hide photo' : 'Show photo'">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
                    <circle cx="8.5" cy="8.5" r="1.5"></circle>
                    <polyline points="21 15 16 10 5 21"></polyline>
                </svg>
                <span>Photo</span>
            </button>

            <button @click="downloadAsPdf" class="mobile-action-btn" title="Print or save as PDF">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
                    <polyline points="14 2 14 8 20 8"></polyline>
                    <line x1="12" y1="18" x2="12" y2="12"></line>
                </svg>
                <span>Print</span>
            </button>

            <a :href="resumePdfLink" download="Pushkar_Patil_Resume.pdf" class="mobile-action-btn primary" title="Download PDF">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                    <polyline points="7 10 12 15 17 10"></polyline>
                    <line x1="12" y1="15" x2="12" y2="3"></line>
                </svg>
                <span>Download PDF</span>
            </a>
        </nav>
    </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

const { resume } = useResume();

useHead({
    title: 'Resume | Pushkar Patil',
    meta: [
        {
            name: 'description',
            content: 'One-page printable resume and downloadable PDF for Pushkar Patil, Technology Strategy Consultant.'
        }
    ]
});
const resumePdfLink = '/Pushkar_Patil_resume.pdf';
const showPhoto = ref(true);

// Triggers browser print-to-PDF configured strictly for 1-page output
const downloadAsPdf = () => {
    if (typeof window !== 'undefined') {
        const originalTitle = document.title;
        document.title = 'Pushkar_Patil_Resume';
        window.print();
        setTimeout(() => {
            document.title = originalTitle;
        }, 1500);
    }
};

// Split name into First Name and Rest (Last Name) to match reference layout
const nameParts = computed(() => {
    const rawName = resume.value?.basics?.name || 'Pushkar Patil';
    const parts = rawName.trim().split(/\s+/);
    if (parts.length <= 1) {
        return { first: parts[0] || '', rest: '' };
    }
    return {
        first: parts[0],
        rest: parts.slice(1).join(' ')
    };
});

// Concise 2-3 line summary tailored to fit single-page constraint perfectly
const conciseSummary = computed(() => {
    return 'Technology Strategy Consultant specializing in enterprise FinOps, cloud optimization, and modern data platforms. Track record managing ~$100M monthly IT spend, architecting automated Databricks pipelines, and deploying Gen AI solutions that accelerate executive business outcomes.';
});

// Clean formatted phone number: +91 75066 06405
const formattedPhone = computed(() => {
    const p = resume.value?.basics?.phone || '';
    if (p.startsWith('+91') && p.length === 13) {
        return `+91 ${p.slice(3, 8)} ${p.slice(8)}`;
    }
    return p;
});

// Location display: Pune, Maharashtra, India
const locationDisplay = computed(() => {
    const loc = resume.value?.basics?.location;
    if (!loc) return '';
    return [loc.city, loc.region, loc.country].filter(Boolean).join(', ');
});

// Primary website URL
const websiteUrl = computed(() => 'https://patilpushkarp.github.io');

const websiteDisplay = computed(() => {
    const url = websiteUrl.value;
    return url.replace(/^https?:\/\/(www\.)?/, '').replace(/\/$/, '');
});

// Date formatting helper: 2023-07 -> Jul 2023
const formatDate = (dateStr: string) => {
    if (!dateStr) return '';
    if (dateStr.toLowerCase() === 'present') return 'Present';
    const parts = dateStr.split('-');
    if (parts.length >= 2) {
        const year = parts[0];
        const monthNum = parseInt(parts[1], 10);
        const months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
        if (monthNum >= 1 && monthNum <= 12) {
            return `${months[monthNum - 1]} ${year}`;
        }
    }
    return dateStr;
};

// Curated top 3-4 high-impact highlights per job to guarantee strict 1-page fit
const formattedWork = computed(() => {
    if (!resume.value?.work) return [];

    const curatedHighlights: Record<string, string[]> = {
        'Accenture Strategy': [
            'Managed ~$100M monthly IT spend, establishing cost transparency across 64 applications and driving $5M in CIO cost savings.',
            'Built Databricks pipelines automating financial data ingestion from SAP, GCP, and Azure into IBM Apptio, saving 80% resource time.',
            'Developed Gen AI (Copilot) PoC automating platform evaluations, reducing technical debt and manual analysis time.',
            'Designed and optimized ELT pipelines transforming data across global geographies, cutting transformation duration by 66%.'
        ],
        'Deloitte USI': [
            'Mined and wrangled massive medical insurance datasets on AWS for Value-Based Contracts, resulting in $20M in client savings.',
            'Created ETL pipelines and reusable Python library for Pharmacovigilance documents, reducing processing time by 66%.',
            'Architected Data Science software solution that reduced cloud infrastructure costs by 50% and improved revenue by 3x.',
            'Engineered dedicated microservices for Exploratory Data Analysis (EDA) and automated test reporting, cutting cycles by 75%.'
        ]
    };

    return resume.value.work.map(job => {
        const dateRange = `${formatDate(job.startDate)} – ${formatDate(job.endDate)}`;
        const bullets = curatedHighlights[job.company] || (job.categories ? job.categories.flatMap(c => c.items).slice(0, 4) : []);

        return {
            company: job.company,
            position: job.position,
            location: job.location,
            dateRange,
            bullets
        };
    });
});

// Strictly keep only the first 3 projects, each formatted as a concise single line
const displayProjects = computed(() => {
    if (!resume.value?.projects) return [];

    // Curated concise 1-sentence descriptions matching inspiration image format
    const curatedProjects = [
        {
            name: 'Technology Value Intelligence',
            description: 'High-throughput local-first analytics engine unifying TBM and multi-cloud FinOps through Knowledge Graphs.',
            url: 'https://github.com/patilpushkarp/technology-value-intelligence',
            linkText: 'GitHub'
        },
        {
            name: 'ITI-H',
            description: 'Enterprise geospatial remote-sensing platform combining satellite telemetry for predictive crop intelligence.',
            url: 'https://www.iti-h.com',
            linkText: 'Live'
        },
        {
            name: 'Madaatih',
            description: 'Minimalist editorial publishing platform built with Nuxt 3 and Supabase with distraction-free reading.',
            url: 'https://www.madaatih.com',
            linkText: 'Live'
        }
    ];

    return curatedProjects;
});

// Education formatted items with clean degree titles
const formattedEducation = computed(() => {
    if (!resume.value?.education) return [];

    return resume.value.education.map(edu => {
        const dateRange = `${formatDate(edu.startDate)} – ${formatDate(edu.endDate)}`;
        let degreeClean = edu.area;
        if (degreeClean.includes('Eletronics')) {
            degreeClean = 'B.Tech (Electronics Engineering)';
        }
        return {
            ...edu,
            degreeClean,
            dateRange
        };
    });
});
</script>

<style scoped>
/* Page container on completely black background */
.page-resume {
    min-height: 100vh;
    background-color: #000000;
    background: #000000;
    padding: 3rem 1.5rem 6rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    position: relative;
    color: #e5e7eb;
}

:global(body:has(.page-resume)),
:global(html:has(.page-resume)) {
    background-color: #000000 !important;
}

/* Overall layout wrapper: Centers paper, flanks with side navigation docks */
.resume-layout-wrapper {
    width: 100%;
    max-width: 1320px;
    margin: 0 auto;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    gap: 2.5rem;
    position: relative;
}

/* Side Navigation Docks (Sticky beside the paper) */
.resume-side-nav {
    position: sticky;
    top: 5.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    z-index: 30;
}

.side-nav-left {
    width: 155px;
    flex-shrink: 0;
    align-items: flex-start;
}

.side-nav-right {
    width: 215px;
    flex-shrink: 0;
    align-items: stretch;
}

/* Side Buttons Styling */
.side-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.55rem;
    padding: 0.65rem 1.15rem;
    font-size: 0.82rem;
    font-weight: 500;
    font-family: var(--font-sans);
    border-radius: 9999px;
    cursor: pointer;
    transition: all 0.22s cubic-bezier(0.16, 1, 0.3, 1);
    text-decoration: none;
    box-sizing: border-box;
    white-space: nowrap;
}

.side-btn.back-btn {
    background: rgba(255, 255, 255, 0.08);
    color: #d1d5db;
    border: 1px solid rgba(255, 255, 255, 0.14);
}

.side-btn.back-btn:hover {
    background: rgba(255, 255, 255, 0.16);
    color: #ffffff;
    border-color: rgba(255, 255, 255, 0.3);
    transform: translateX(-3px);
}

.side-btn.primary-btn {
    background: #ffffff;
    color: #000000;
    font-weight: 600;
    border: none;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45), 0 0 0 1px rgba(255, 255, 255, 0.2);
    justify-content: center;
}

.side-btn.primary-btn:hover {
    background: #f3f4f6;
    transform: translateY(-2px);
    box-shadow: 0 12px 28px rgba(0, 0, 0, 0.6), 0 0 0 1px rgba(255, 255, 255, 0.35);
}

.side-btn.secondary-btn {
    background: rgba(255, 255, 255, 0.08);
    color: #d1d5db;
    border: 1px solid rgba(255, 255, 255, 0.14);
    justify-content: center;
}

.side-btn.secondary-btn:hover {
    background: rgba(255, 255, 255, 0.16);
    color: #ffffff;
    border-color: rgba(255, 255, 255, 0.3);
    transform: translateY(-1px);
}

/* Paper Sheet Wrapper */
.resume-sheet-container {
    width: 100%;
    max-width: 820px;
    display: flex;
    justify-content: center;
    flex-shrink: 0;
}

/* The Paper Sheet - Proportioned strictly to fit 1 single A4 / Letter page */
.resume-paper {
    background-color: #ffffff;
    color: #1a1a1a;
    width: 100%;
    max-width: 820px;
    padding: 2.75rem 3rem 2.5rem;
    box-shadow: 0 25px 60px -15px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(255, 255, 255, 0.08);
    border-radius: 3px;
    font-family: var(--font-sans);
    line-height: 1.45;
    position: relative;
    box-sizing: border-box;
}

/* Font resets inside resume */
.resume-paper h1,
.resume-paper h2,
.resume-paper h3,
.resume-paper h4,
.resume-paper h5,
.resume-paper p,
.resume-paper span,
.resume-paper a,
.resume-paper li {
    font-family: var(--font-sans);
    margin: 0;
    padding: 0;
}

/* HEADER SECTION */
.resume-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    padding-bottom: 1.35rem;
    gap: 1.75rem;
}

/* Left: Identity Block */
.identity-block {
    display: flex;
    align-items: stretch;
    gap: 1.15rem;
    flex: 1;
}

/* Black vertical accent notch bar on the far left */
.accent-notch {
    width: 6px;
    background-color: #000000;
    border-radius: 1px;
    flex-shrink: 0;
    align-self: stretch;
}

.name-meta {
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.first-name {
    font-size: 1.65rem;
    font-weight: 400;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #111111;
    line-height: 1.1;
}

.last-name {
    font-size: 2.05rem;
    font-weight: 800;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: #000000;
    line-height: 1.05;
    margin-top: 0.15rem;
}

.role-title {
    font-size: 0.74rem;
    font-weight: 600;
    letter-spacing: 0.32em;
    text-transform: uppercase;
    color: #222222;
    margin-top: 0.65rem;
    line-height: 1.25;
}

/* Right: Contact Card Table */
.contact-card {
    min-width: 240px;
    max-width: 275px;
    display: flex;
    flex-direction: column;
}

.contact-row {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 0.28rem 0;
    border-bottom: 1px solid #dcdcdc;
    font-size: 0.75rem;
    color: #2a2a2a;
}

.contact-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 14px;
    flex-shrink: 0;
    color: #111111;
}

.contact-icon-text {
    font-weight: 700;
    font-size: 0.8rem;
    letter-spacing: -0.02em;
}

.contact-value {
    color: #2a2a2a;
    text-decoration: none;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    font-weight: 400;
    transition: color 0.15s ease;
}

.contact-value:hover {
    color: #000000;
    text-decoration: underline;
}

/* 2-COLUMN GRID */
.resume-grid {
    display: grid;
    grid-template-columns: 1fr 245px;
    gap: 2.25rem;
    align-items: start;
}

/* SECTION TITLES */
.section-title {
    font-size: 0.95rem;
    font-weight: 800;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #000000;
    margin-bottom: 0.55rem;
    line-height: 1.2;
}

/* Line extending after section title in sidebar */
.line-title {
    display: flex;
    align-items: center;
    gap: 0.65rem;
    margin-bottom: 0.65rem;
}

.line-title::after {
    content: '';
    flex: 1;
    height: 1px;
    background-color: #111111;
}

/* LEFT COLUMN STYLES */
.col-main {
    display: flex;
    flex-direction: column;
}

.section-summary {
    margin-bottom: 1.25rem;
}

.summary-body {
    border-left: 2px solid #8e9297;
    padding-left: 0.95rem;
}

.summary-body p {
    font-size: 0.78rem;
    line-height: 1.5;
    color: #404040;
    font-weight: 400;
    text-align: justify;
}

/* WORK EXPERIENCE */
.section-experience {
    margin-bottom: 1.25rem;
}

.experience-item {
    margin-bottom: 1rem;
}

.experience-item:last-child {
    margin-bottom: 0;
}

.item-meta {
    margin-bottom: 0.35rem;
}

.job-role {
    font-size: 0.88rem;
    font-weight: 800;
    letter-spacing: 0.02em;
    text-transform: uppercase;
    color: #111111;
    line-height: 1.2;
}

.job-company-date {
    display: flex;
    align-items: center;
    gap: 0.45rem;
    font-size: 0.78rem;
    color: #555555;
    margin-top: 0.1rem;
    font-weight: 400;
}

.job-company-date .separator {
    color: #999999;
}

.job-company-date .job-dates {
    color: #555555;
}

/* Bullet list styling */
.bullet-list {
    list-style: none;
    padding-left: 0.15rem;
    margin: 0;
}

.bullet-list li {
    position: relative;
    padding-left: 1rem;
    font-size: 0.76rem;
    line-height: 1.45;
    color: #3e3e3e;
    margin-bottom: 0.25rem;
    font-weight: 400;
}

.bullet-list li:last-child {
    margin-bottom: 0;
}

.bullet-list li::before {
    content: '•';
    position: absolute;
    left: 0.1rem;
    top: -0.05rem;
    font-size: 0.9rem;
    color: #111111;
}

/* PROJECTS SECTION (First 3 Projects) */
.section-projects {
    margin-top: 0;
}

.projects-list {
    display: flex;
    flex-direction: column;
    gap: 0.45rem;
}

.project-entry {
    font-size: 0.76rem;
    line-height: 1.45;
    color: #3e3e3e;
}

.project-name {
    font-weight: 700;
    color: #111111;
}

.project-desc {
    color: #404040;
}

.project-link {
    display: inline-block;
    color: #111111;
    font-weight: 600;
    font-size: 0.72rem;
    margin-left: 0.35em;
    text-decoration: underline;
    opacity: 0.85;
    transition: opacity 0.15s ease;
}

.project-link:hover {
    opacity: 1;
}

/* RIGHT COLUMN (Sidebar) */
.col-sidebar {
    display: flex;
    flex-direction: column;
}

/* Photo Styling - Compact for 1-Page Layout */
.photo-container {
    display: flex;
    justify-content: center;
    margin-bottom: 1.25rem;
}

.photo-frame {
    width: 100%;
    max-width: 135px;
    aspect-ratio: 1 / 1.15;
    overflow: hidden;
    border-radius: 2px;
    background: #eef0f2;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
}

.profile-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center 22%;
    filter: grayscale(100%) contrast(1.08) brightness(1.02);
    display: block;
    transition: filter 0.3s ease;
}

.photo-frame:hover .profile-photo {
    filter: grayscale(80%) contrast(1.05) brightness(1.02);
}

/* EDUCATION */
.section-education {
    margin-bottom: 1.25rem;
}

.education-item {
    margin-bottom: 0.75rem;
}

.education-item:last-child {
    margin-bottom: 0;
}

.degree-title {
    font-size: 0.82rem;
    font-weight: 700;
    color: #111111;
    line-height: 1.25;
}

.institution-name {
    font-size: 0.77rem;
    color: #555555;
    margin-top: 0.1rem;
}

.edu-date-score {
    font-size: 0.73rem;
    color: #777777;
    margin-top: 0.1rem;
}

/* SKILLS */
.section-skills {
    display: flex;
    flex-direction: column;
}

.skills-group {
    margin-bottom: 0.75rem;
}

.skills-group:last-child {
    margin-bottom: 0;
}

.skills-subheading {
    font-size: 0.82rem;
    font-weight: 700;
    color: #111111;
    margin-bottom: 0.25rem;
}

.skills-bullets {
    list-style: none;
    padding-left: 0;
    margin: 0;
}

.skills-bullets li {
    position: relative;
    padding-left: 0.95rem;
    font-size: 0.75rem;
    line-height: 1.45;
    color: #404040;
    font-weight: 400;
}

.skills-bullets li::before {
    content: '•';
    position: absolute;
    left: 0.1rem;
    top: -0.05rem;
    font-size: 0.85rem;
    color: #111111;
}

/* Mobile Actions Bar (Only visible on screens <= 1120px) */
.mobile-actions-bar {
    display: none;
}

/* RESPONSIVE STYLES */
@media (max-width: 1120px) {
    .resume-side-nav {
        display: none !important;
    }

    .resume-layout-wrapper {
        gap: 0;
    }

    .resume-sheet-container {
        max-width: 100%;
    }

    .mobile-actions-bar {
        position: sticky;
        bottom: 1rem;
        margin: 1.5rem auto 0;
        z-index: 50;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-wrap: wrap;
        gap: 0.4rem;
        background: rgba(18, 18, 20, 0.92);
        backdrop-filter: blur(14px);
        -webkit-backdrop-filter: blur(14px);
        padding: 0.45rem 0.65rem;
        border-radius: 9999px;
        border: 1px solid rgba(255, 255, 255, 0.18);
        box-shadow: 0 12px 35px rgba(0, 0, 0, 0.75);
        width: fit-content;
        max-width: calc(100% - 1rem);
    }

    .mobile-action-btn {
        display: inline-flex;
        align-items: center;
        gap: 0.4rem;
        padding: 0.5rem 0.85rem;
        font-size: 0.78rem;
        font-weight: 500;
        color: #d1d5db;
        background: transparent;
        border: none;
        border-radius: 9999px;
        text-decoration: none;
        cursor: pointer;
        transition: all 0.2s ease;
    }

    .mobile-action-btn:hover {
        background: rgba(255, 255, 255, 0.12);
        color: #ffffff;
    }

    .mobile-action-btn.primary {
        background: #ffffff;
        color: #000000;
        font-weight: 600;
    }

    .mobile-action-btn.primary:hover {
        background: #f0f0f0;
    }
}

@media (max-width: 860px) {
    .page-resume {
        padding: 1.5rem 0.75rem 5.5rem;
    }

    .resume-paper {
        padding: 2rem 1.5rem 2.25rem;
    }

    .resume-header {
        flex-direction: column;
        align-items: stretch;
        gap: 1.25rem;
        padding-bottom: 1.35rem;
    }

    .contact-card {
        max-width: 100%;
        min-width: 0;
    }

    .resume-grid {
        grid-template-columns: 1fr;
        gap: 2rem;
    }

    .photo-container {
        justify-content: flex-start;
    }

    .photo-frame {
        max-width: 120px;
    }

    .first-name {
        font-size: 1.4rem;
    }

    .last-name {
        font-size: 1.75rem;
    }

    .mobile-actions-bar {
        bottom: 0.75rem;
        padding: 0.35rem 0.5rem;
        gap: 0.35rem;
    }

    .mobile-action-btn {
        padding: 0.45rem 0.7rem;
        font-size: 0.74rem;
    }
}

/* PRINT MEDIA STYLES - STRICT 1-PAGE GUARANTEE */
@media print {
    @page {
        size: A4 portrait;
        margin: 8mm 12mm;
    }

    *, *:before, *:after {
        -webkit-print-color-adjust: exact !important;
        print-color-adjust: exact !important;
    }

    html, body {
        width: 100% !important;
        height: 100% !important;
        margin: 0 !important;
        padding: 0 !important;
        background: #ffffff !important;
        color: #000000 !important;
        overflow: hidden !important;
    }

    .page-resume {
        padding: 0 !important;
        margin: 0 !important;
        background: #ffffff !important;
        min-height: 0 !important;
        height: auto !important;
        max-height: 100% !important;
        overflow: hidden !important;
    }

    .resume-layout-wrapper {
        display: block !important;
        width: 100% !important;
        max-width: 100% !important;
        margin: 0 !important;
        padding: 0 !important;
    }

    .resume-sheet-container {
        padding: 0 !important;
        margin: 0 !important;
        width: 100% !important;
        max-width: 100% !important;
    }

    .resume-paper {
        box-shadow: none !important;
        border: none !important;
        border-radius: 0 !important;
        width: 100% !important;
        max-width: 100% !important;
        padding: 0 !important;
        margin: 0 !important;
        background: #ffffff !important;
        color: #000000 !important;
        page-break-after: avoid !important;
        page-break-inside: avoid !important;
        break-inside: avoid !important;
    }

    .experience-item,
    .education-item,
    .skills-group,
    .resume-section {
        break-inside: avoid !important;
        page-break-inside: avoid !important;
    }

    a {
        text-decoration: none !important;
        color: inherit !important;
    }

    .contact-value:hover {
        text-decoration: none !important;
    }

    /* Hide UI navigation, footer, side navs and mobile bars during print */
    :global(nav),
    :global(header),
    :global(footer),
    :global(.TheNavBar),
    :global(.TheFooter),
    .resume-side-nav,
    .mobile-actions-bar {
        display: none !important;
    }
}
</style>
