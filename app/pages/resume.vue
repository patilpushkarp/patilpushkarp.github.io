<template>
    <div class="page-resume" data-theme="dark">
        <!-- Top Action Toolbar -->
        <div class="resume-toolbar container">
            <div class="toolbar-left">
                <NuxtLink to="/" class="toolbar-btn back-btn">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <line x1="19" y1="12" x2="5" y2="12"></line>
                        <polyline points="12 19 5 12 12 5"></polyline>
                    </svg>
                    <span>Back to Home</span>
                </NuxtLink>
            </div>

            <div class="toolbar-actions">
                <button @click="showPhoto = !showPhoto" class="toolbar-btn secondary-btn" :title="showPhoto ? 'Hide photo for plain layout' : 'Show photo'">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
                        <circle cx="8.5" cy="8.5" r="1.5"></circle>
                        <polyline points="21 15 16 10 5 21"></polyline>
                    </svg>
                    <span>{{ showPhoto ? 'Hide Photo' : 'Show Photo' }}</span>
                </button>

                <button @click="printResume" class="toolbar-btn secondary-btn" title="Print or save as PDF via browser">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <polyline points="6 9 6 2 18 2 18 9"></polyline>
                        <path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"></path>
                        <rect x="6" y="14" width="12" height="8"></rect>
                    </svg>
                    <span>Print</span>
                </button>

                <a :href="resumePdfLink" download="Pushkar_Patil_Resume.pdf" class="toolbar-btn primary-btn">
                    <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                        <polyline points="7 10 12 15 17 10"></polyline>
                        <line x1="12" y1="15" x2="12" y2="3"></line>
                    </svg>
                    <span>Download PDF</span>
                </a>
            </div>
        </div>

        <!-- Resume Paper Stage -->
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
                                <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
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
                        
                        <!-- SUMMARY SECTION -->
                        <section class="resume-section section-summary">
                            <h3 class="section-title">SUMMARY</h3>
                            <div class="summary-body">
                                <p>{{ resume.basics.summary }}</p>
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

                        <!-- PROJECTS SECTION -->
                        <section class="resume-section section-projects" v-if="resume.projects && resume.projects.length">
                            <h3 class="section-title">PROJECTS</h3>
                            <div class="projects-list">
                                <div v-for="(project, pIdx) in resume.projects" :key="pIdx" class="project-entry">
                                    <span class="project-name">{{ project.name }}:</span>
                                    <span class="project-desc"> {{ project.description }}</span>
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
                                <h4 class="degree-title">{{ edu.area }}</h4>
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

                            <!-- Frameworks & Tools -->
                            <div class="skills-group">
                                <h4 class="skills-subheading">Frameworks & Libraries</h4>
                                <ul class="skills-bullets">
                                    <li>FastAPI & Flask</li>
                                    <li>Pandas, NumPy & Plotly</li>
                                    <li>Vue.js & Nuxt.js</li>
                                </ul>
                            </div>

                            <!-- Cloud & DevOps -->
                            <div class="skills-group">
                                <h4 class="skills-subheading">Cloud & DevOps</h4>
                                <ul class="skills-bullets">
                                    <li>AWS (S3, Redshift, RDS, EC2)</li>
                                    <li>AWS Lambda & Lakehouse</li>
                                    <li>GCP Functions & Azure</li>
                                    <li>Docker, CI/CD & Git</li>
                                </ul>
                            </div>

                            <!-- Strategy & Management -->
                            <div class="skills-group">
                                <h4 class="skills-subheading">Strategy & FinOps</h4>
                                <ul class="skills-bullets">
                                    <li>Cloud Cost Optimization</li>
                                    <li>IT Financial Management</li>
                                    <li>Gen AI Solutions & PoCs</li>
                                    <li>Agile & Scrum Methodologies</li>
                                </ul>
                            </div>

                            <!-- Languages -->
                            <div class="skills-group">
                                <h4 class="skills-subheading">Languages</h4>
                                <ul class="skills-bullets">
                                    <li>English: Fluent</li>
                                    <li>Hindi: Native</li>
                                    <li>Marathi: Native</li>
                                </ul>
                            </div>
                        </section>

                    </aside>

                </div>

            </article>
        </div>

        <!-- Sticky / Bottom Floating Action Bar inspired by reference design -->
        <div class="bottom-action-banner">
            <a :href="resumePdfLink" download="Pushkar_Patil_Resume.pdf" class="banner-cta-btn">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                    <polyline points="7 10 12 15 17 10"></polyline>
                    <line x1="12" y1="15" x2="12" y2="3"></line>
                </svg>
                <span>Download Resume PDF</span>
            </a>
        </div>
    </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';

const { resume } = useResume();
const resumePdfLink = '/Pushkar_Patil_resume.pdf';
const showPhoto = ref(true);

const printResume = () => {
    if (typeof window !== 'undefined') {
        window.print();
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

// Primary website / LinkedIn profile
const websiteUrl = computed(() => {
    const linkedin = resume.value?.basics?.profiles?.find(p => p.network.toLowerCase() === 'linkedin');
    return linkedin?.url || 'https://patilpushkarp.github.io';
});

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

// Curated high-impact highlights for work experience matching reference layout
const formattedWork = computed(() => {
    if (!resume.value?.work) return [];

    return resume.value.work.map(job => {
        const dateRange = `${formatDate(job.startDate)} – ${formatDate(job.endDate)}`;

        // Gather all category items
        let bullets: string[] = [];
        if (job.categories && Array.isArray(job.categories)) {
            bullets = job.categories.flatMap(c => c.items);
        }

        // If categories aren't populated, look for highlights
        if (bullets.length === 0 && (job as any).highlights) {
            bullets = (job as any).highlights;
        }

        return {
            company: job.company,
            position: job.position,
            location: job.location,
            dateRange,
            bullets
        };
    });
});

// Education formatted items
const formattedEducation = computed(() => {
    if (!resume.value?.education) return [];

    return resume.value.education.map(edu => {
        const dateRange = `${formatDate(edu.startDate)} – ${formatDate(edu.endDate)}`;
        return {
            ...edu,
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
    padding: 2.5rem 1rem 6rem;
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

/* Top Toolbar */
.resume-toolbar {
    width: 100%;
    max-width: 860px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 2rem;
    padding: 0 0.5rem;
    gap: 1rem;
    flex-wrap: wrap;
}

.toolbar-left {
    display: flex;
    align-items: center;
}

.toolbar-actions {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    flex-wrap: wrap;
}

.toolbar-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.6rem 1.15rem;
    font-size: 0.85rem;
    font-weight: 500;
    font-family: var(--font-sans);
    border-radius: 9999px;
    cursor: pointer;
    transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
    text-decoration: none;
    border: none;
}

.back-btn {
    background: rgba(255, 255, 255, 0.08);
    color: #d1d5db;
    border: 1px solid rgba(255, 255, 255, 0.12);
}

.back-btn:hover {
    background: rgba(255, 255, 255, 0.15);
    color: #ffffff;
    transform: translateX(-2px);
}

.secondary-btn {
    background: rgba(255, 255, 255, 0.08);
    color: #d1d5db;
    border: 1px solid rgba(255, 255, 255, 0.12);
}

.secondary-btn:hover {
    background: rgba(255, 255, 255, 0.16);
    color: #ffffff;
}

.primary-btn {
    background: #ffffff;
    color: #0d0f12;
    font-weight: 600;
    box-shadow: 0 4px 14px rgba(0, 0, 0, 0.25);
}

.primary-btn:hover {
    background: #f3f4f6;
    transform: translateY(-1px);
    box-shadow: 0 6px 20px rgba(255, 255, 255, 0.15);
}

/* Paper Sheet Wrapper */
.resume-sheet-container {
    width: 100%;
    display: flex;
    justify-content: center;
}

/* The Paper Sheet */
.resume-paper {
    background-color: #ffffff;
    color: #1a1a1a;
    width: 100%;
    max-width: 860px;
    padding: 4rem 3.75rem 4.5rem;
    box-shadow: 0 25px 60px -15px rgba(0, 0, 0, 0.65), 0 0 1px 1px rgba(255, 255, 255, 0.05);
    border-radius: 4px;
    font-family: var(--font-sans);
    line-height: 1.5;
    position: relative;
    box-sizing: border-box;
}

/* Explicit font family override for all resume elements to enforce crisp editorial sans-serif */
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
    padding-bottom: 2.25rem;
    gap: 2rem;
}

/* Left: Identity Block */
.identity-block {
    display: flex;
    align-items: stretch;
    gap: 1.25rem;
    flex: 1;
}

/* Black vertical accent notch bar on the far left */
.accent-notch {
    width: 7px;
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
    font-size: 1.85rem;
    font-weight: 400;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #111111;
    line-height: 1.1;
}

.last-name {
    font-size: 2.25rem;
    font-weight: 800;
    letter-spacing: 0.04em;
    text-transform: uppercase;
    color: #000000;
    line-height: 1.05;
    margin-top: 0.2rem;
}

.role-title {
    font-size: 0.78rem;
    font-weight: 600;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    color: #222222;
    margin-top: 0.85rem;
    line-height: 1.3;
}

/* Right: Contact Card Table */
.contact-card {
    min-width: 250px;
    max-width: 290px;
    display: flex;
    flex-direction: column;
}

.contact-row {
    display: flex;
    align-items: center;
    gap: 0.85rem;
    padding: 0.35rem 0;
    border-bottom: 1px solid #dcdcdc;
    font-size: 0.78rem;
    color: #2a2a2a;
}

.contact-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 16px;
    flex-shrink: 0;
    color: #111111;
}

.contact-icon-text {
    font-weight: 700;
    font-size: 0.85rem;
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
    grid-template-columns: 1fr 270px;
    gap: 3.25rem;
    align-items: start;
}

/* SECTION TITLES */
.section-title {
    font-size: 1.05rem;
    font-weight: 800;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #000000;
    margin-bottom: 0.9rem;
    line-height: 1.2;
}

/* Line extending after section title in sidebar */
.line-title {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    margin-bottom: 1rem;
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
    margin-bottom: 2rem;
}

.summary-body {
    border-left: 2px solid #8e9297;
    padding-left: 1.15rem;
}

.summary-body p {
    font-size: 0.84rem;
    line-height: 1.6;
    color: #404040;
    font-weight: 400;
    text-align: justify;
}

/* WORK EXPERIENCE */
.section-experience {
    margin-bottom: 1.75rem;
}

.experience-item {
    margin-bottom: 1.65rem;
}

.experience-item:last-child {
    margin-bottom: 0;
}

.item-meta {
    margin-bottom: 0.55rem;
}

.job-role {
    font-size: 0.92rem;
    font-weight: 800;
    letter-spacing: 0.03em;
    text-transform: uppercase;
    color: #111111;
    line-height: 1.25;
}

.job-company-date {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.82rem;
    color: #555555;
    margin-top: 0.15rem;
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
    padding-left: 0.25rem;
    margin: 0;
}

.bullet-list li {
    position: relative;
    padding-left: 1.15rem;
    font-size: 0.81rem;
    line-height: 1.55;
    color: #3e3e3e;
    margin-bottom: 0.4rem;
    font-weight: 400;
}

.bullet-list li::before {
    content: '•';
    position: absolute;
    left: 0.15rem;
    top: -0.05rem;
    font-size: 0.95rem;
    color: #111111;
}

/* PROJECTS SECTION */
.section-projects {
    margin-top: 0.75rem;
}

.projects-list {
    display: flex;
    flex-direction: column;
    gap: 0.65rem;
}

.project-entry {
    font-size: 0.81rem;
    line-height: 1.55;
    color: #3e3e3e;
}

.project-name {
    font-weight: 700;
    color: #111111;
}

.project-desc {
    color: #404040;
}

/* RIGHT COLUMN (Sidebar) */
.col-sidebar {
    display: flex;
    flex-direction: column;
}

/* Photo Styling */
.photo-container {
    display: flex;
    justify-content: center;
    margin-bottom: 2rem;
}

.photo-frame {
    width: 100%;
    max-width: 210px;
    aspect-ratio: 1 / 1.15;
    overflow: hidden;
    border-radius: 3px;
    background: #eef0f2;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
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
    margin-bottom: 2rem;
}

.education-item {
    margin-bottom: 1.15rem;
}

.education-item:last-child {
    margin-bottom: 0;
}

.degree-title {
    font-size: 0.86rem;
    font-weight: 700;
    color: #111111;
    line-height: 1.3;
}

.institution-name {
    font-size: 0.81rem;
    color: #555555;
    margin-top: 0.15rem;
}

.edu-date-score {
    font-size: 0.76rem;
    color: #777777;
    margin-top: 0.15rem;
}

/* SKILLS */
.section-skills {
    display: flex;
    flex-direction: column;
}

.skills-group {
    margin-bottom: 1.15rem;
}

.skills-group:last-child {
    margin-bottom: 0;
}

.skills-subheading {
    font-size: 0.86rem;
    font-weight: 700;
    color: #111111;
    margin-bottom: 0.4rem;
}

.skills-bullets {
    list-style: none;
    padding-left: 0;
    margin: 0;
}

.skills-bullets li {
    position: relative;
    padding-left: 1.1rem;
    font-size: 0.8rem;
    line-height: 1.6;
    color: #404040;
    font-weight: 400;
}

.skills-bullets li::before {
    content: '•';
    position: absolute;
    left: 0.15rem;
    top: -0.05rem;
    font-size: 0.9rem;
    color: #111111;
}

/* BOTTOM ACTION BANNER (Inspired by "Download Your Template Now!" in reference) */
.bottom-action-banner {
    position: fixed;
    bottom: 1.5rem;
    left: 50%;
    transform: translateX(-50%);
    z-index: 50;
    display: flex;
    justify-content: center;
}

.banner-cta-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.65rem;
    background: #141416;
    color: #ffffff;
    font-size: 0.95rem;
    font-weight: 600;
    font-family: var(--font-sans);
    padding: 0.85rem 2rem;
    border-radius: 9999px;
    border: 1px solid rgba(255, 255, 255, 0.2);
    box-shadow: 0 12px 35px rgba(0, 0, 0, 0.8), 0 0 0 1px rgba(255, 255, 255, 0.08);
    text-decoration: none;
    transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.banner-cta-btn:hover {
    background: #222225;
    border-color: rgba(255, 255, 255, 0.35);
    transform: translateY(-2px);
    box-shadow: 0 16px 40px rgba(0, 0, 0, 0.9), 0 0 0 1px rgba(255, 255, 255, 0.2);
    color: #ffffff;
}

/* RESPONSIVE STYLES */
@media (max-width: 860px) {
    .resume-paper {
        padding: 2.5rem 1.75rem 3rem;
    }

    .resume-header {
        flex-direction: column;
        align-items: stretch;
        gap: 1.5rem;
        padding-bottom: 1.75rem;
    }

    .contact-card {
        max-width: 100%;
        min-width: 0;
    }

    .resume-grid {
        grid-template-columns: 1fr;
        gap: 2.5rem;
    }

    .photo-container {
        justify-content: flex-start;
    }

    .photo-frame {
        max-width: 180px;
    }

    .first-name {
        font-size: 1.5rem;
    }

    .last-name {
        font-size: 1.85rem;
    }

    .bottom-action-banner {
        bottom: 1rem;
        width: 90%;
    }

    .banner-cta-btn {
        width: 100%;
        justify-content: center;
        padding: 0.75rem 1.5rem;
        font-size: 0.9rem;
    }
}

/* PRINT MEDIA STYLES (A4 Crisp Clean Output) */
@media print {
    /* Hide everything on page except the resume paper */
    :global(nav),
    :global(header),
    :global(footer),
    :global(.TheNavBar),
    :global(.TheFooter),
    .resume-toolbar,
    .bottom-action-banner {
        display: none !important;
    }

    body,
    .page-resume {
        background: #ffffff !important;
        padding: 0 !important;
        margin: 0 !important;
    }

    .resume-sheet-container {
        width: 100% !important;
    }

    .resume-paper {
        box-shadow: none !important;
        border-radius: 0 !important;
        max-width: 100% !important;
        padding: 0 !important;
        margin: 0 !important;
        background: #ffffff !important;
        color: #000000 !important;
    }

    .experience-item,
    .education-item,
    .skills-group,
    .resume-section {
        break-inside: avoid;
        page-break-inside: avoid;
    }

    a {
        text-decoration: none !important;
        color: inherit !important;
    }

    .contact-value:hover {
        text-decoration: none !important;
    }

    @page {
        size: A4 portrait;
        margin: 12mm 15mm;
    }
}
</style>
