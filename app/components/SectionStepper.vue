<template>
    <nav class="section-stepper" aria-label="Section Stepper Navigation">
        <!-- Up Button -->
        <button 
            type="button" 
            class="stepper-nav-btn prev-btn" 
            :disabled="activeIndex <= 0" 
            @click="navigateStep(-1)" 
            aria-label="Previous Section"
        >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <polyline points="18 15 12 9 6 15"></polyline>
            </svg>
        </button>

        <!-- Vertical Rail with Dots -->
        <div class="stepper-rail">
            <button
                v-for="(section, index) in sections"
                :key="section.id"
                type="button"
                class="stepper-dot-btn"
                :class="{ active: activeSectionId === section.id }"
                @click="scrollToSection(section.id)"
                :aria-label="section.label"
                :aria-current="activeSectionId === section.id ? 'true' : 'false'"
            >
                <span class="stepper-indicator"></span>
                <span class="stepper-tooltip">
                    <span class="tooltip-num">{{ section.num }}</span>
                    <span class="tooltip-label">{{ section.name }}</span>
                </span>
            </button>
        </div>

        <!-- Down Button -->
        <button 
            type="button" 
            class="stepper-nav-btn next-btn" 
            :disabled="activeIndex >= sections.length - 1" 
            @click="navigateStep(1)" 
            aria-label="Next Section"
        >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <polyline points="6 9 12 15 18 9"></polyline>
            </svg>
        </button>
    </nav>
</template>

<script setup lang="ts">
interface SectionItem {
    id: string;
    num: string;
    name: string;
    label: string;
}

const props = defineProps<{
    activeSectionId?: string;
}>();

const emit = defineEmits<{
    (e: 'navigate', id: string): void;
}>();

const sections: SectionItem[] = [
    { id: 'hero', num: '01', name: 'Intro', label: '01 Intro' },
    { id: 'milestones', num: '02', name: 'Milestones', label: '02 Milestones' },
    { id: 'vision', num: '03', name: 'Vision', label: '03 Vision' },
    { id: 'philosophy', num: '04', name: 'Philosophy', label: '04 Philosophy' },
    { id: 'contact', num: '05', name: 'Contact', label: '05 Contact' }
];

const activeIndex = computed(() => {
    const idx = sections.findIndex(s => s.id === props.activeSectionId);
    return idx >= 0 ? idx : 0;
});

function scrollToSection(id: string) {
    const el = document.getElementById(id);
    if (el) {
        el.scrollIntoView({ behavior: 'smooth' });
    }
    emit('navigate', id);
}

function navigateStep(direction: number) {
    const targetIdx = Math.max(0, Math.min(sections.length - 1, activeIndex.value + direction));
    scrollToSection(sections[targetIdx].id);
}
</script>

<style scoped>
.section-stepper {
    position: fixed;
    right: clamp(1.2rem, 2.5vw, 2.2rem);
    top: 50%;
    transform: translateY(-50%);
    z-index: 999;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.65rem;
    padding: 0.75rem 0.5rem;
    border-radius: 9999px;
    background: rgba(14, 14, 18, 0.68);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border: 1px solid rgba(255, 255, 255, 0.12);
    box-shadow: 0 10px 35px rgba(0, 0, 0, 0.35);
    user-select: none;
    transition: all 0.3s ease;
}

.stepper-nav-btn {
    background: transparent;
    border: none;
    color: rgba(255, 255, 255, 0.5);
    width: 22px;
    height: 22px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    cursor: pointer;
    transition: all 0.25s ease;
    padding: 0;
}

.stepper-nav-btn svg {
    width: 14px;
    height: 14px;
}

.stepper-nav-btn:hover:not(:disabled) {
    color: #ffffff;
    background: rgba(255, 255, 255, 0.12);
}

.stepper-nav-btn:disabled {
    opacity: 0.2;
    cursor: not-allowed;
}

.stepper-rail {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.7rem;
    padding: 0.25rem 0;
}

.stepper-dot-btn {
    position: relative;
    background: transparent;
    border: none;
    padding: 4px;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    outline: none;
}

.stepper-indicator {
    display: block;
    width: 7px;
    height: 7px;
    border-radius: 9999px;
    background: rgba(255, 255, 255, 0.32);
    transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}

.stepper-dot-btn:hover .stepper-indicator {
    background: rgba(255, 255, 255, 0.75);
    transform: scale(1.3);
}

.stepper-dot-btn.active .stepper-indicator {
    height: 22px;
    background: #ffffff;
    box-shadow: 0 0 12px rgba(255, 255, 255, 0.7);
    border-radius: 9999px;
}

/* Tooltip on Hover */
.stepper-tooltip {
    position: absolute;
    right: calc(100% + 14px);
    top: 50%;
    transform: translateY(-50%) translateX(6px);
    background: rgba(10, 10, 14, 0.88);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.12);
    color: #ffffff;
    padding: 0.35rem 0.75rem;
    border-radius: 6px;
    font-family: var(--font-sans);
    font-size: 0.76rem;
    white-space: nowrap;
    pointer-events: none;
    opacity: 0;
    transition: opacity 0.25s ease, transform 0.25s ease;
    display: flex;
    align-items: center;
    gap: 0.45rem;
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
}

.stepper-dot-btn:hover .stepper-tooltip {
    opacity: 1;
    transform: translateY(-50%) translateX(0);
}

.tooltip-num {
    font-weight: 700;
    color: rgba(255, 255, 255, 0.55);
}

.tooltip-label {
    font-weight: 500;
}

/* Hidden on tablets/mobile to prevent blocking content */
@media (max-width: 1120px) {
    .section-stepper {
        display: none !important;
    }
}
</style>
