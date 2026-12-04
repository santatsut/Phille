<script setup>
import projects from './data/projects.json'

const projectImages = {
}

const imageFor = (project) => {
  const fileName = project.image?.split('/').pop()
  return fileName ? projectImages[fileName] : undefined
}
</script>

<template>
  <section id="work" class="work-section">
    <div class="section-heading">
      <div>
        <p class="eyebrow">A few things I’ve made</p>
        <h2>Selected work<span>.</span></h2>
      </div>
      <p class="section-intro">
        From student projects to playful concepts, each one is a chance to learn by building.
      </p>
    </div>

    <div class="project-grid">
      <article v-for="(project, index) in projects" :key="project.title" class="project-card">
        <div class="project-visual">
          <img
            v-if="imageFor(project)"
            :src="imageFor(project)"
            :alt="`${project.title} project preview`"
            loading="lazy"
          />
          <div v-else class="project-placeholder" aria-label="Project preview unavailable">
            <span>{{ String(index + 1).padStart(2, '0') }}</span>
            <strong>{{ project.title }}</strong>
          </div>
          <span class="project-number">{{ String(index + 1).padStart(2, '0') }}</span>
        </div>
        <div class="project-content">
          <div class="project-title-row">
            <h3>{{ project.title }}</h3>
            <span class="project-arrow" aria-hidden="true">↗</span>
          </div>
          <p>{{ project.description }}</p>
          <ul class="tech-stack" :aria-label="`${project.title} technologies`">
            <li v-for="tech in project.techStack" :key="tech">{{ tech }}</li>
          </ul>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.work-section {
  padding: clamp(74px, 10vw, 128px) 0;
  border-top: 1px solid var(--line);
  scroll-margin-top: 84px;
}

.section-heading {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 30px;
  margin-bottom: 38px;
}

.eyebrow {
  margin: 0 0 9px;
  color: var(--accent-dark);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

h2 {
  margin: 0;
  font-family: var(--font-display);
  font-size: clamp(2.35rem, 5vw, 3.75rem);
  font-weight: 700;
  letter-spacing: -0.065em;
  line-height: 1.1;
}

h2 span {
  color: var(--accent);
}

.section-intro {
  max-width: 355px;
  margin: 0 0 4px;
  color: var(--muted);
  font-size: 0.92rem;
  line-height: 1.8;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 26px;
}

.project-card {
  min-width: 0;
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: var(--surface);
  transition: transform 220ms ease, box-shadow 220ms ease, border-color 220ms ease;
}

.project-card:hover {
  transform: translateY(-5px);
  border-color: #c9d0c8;
  box-shadow: 0 18px 40px rgba(39, 49, 42, 0.09);
}

.project-visual {
  position: relative;
  height: clamp(190px, 25vw, 280px);
  overflow: hidden;
  background: #e8ece6;
}

.project-visual img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 500ms ease;
}

.project-card:hover .project-visual img {
  transform: scale(1.035);
}

.project-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 28px;
  color: #667168;
  background:
    radial-gradient(ellipse at 70% 20%, rgba(200, 93, 67, 0.13), transparent 40%),
    linear-gradient(135deg, #edf0ea, #e1e7df);
  text-align: center;
}

.project-placeholder span {
  color: var(--accent);
  font-family: var(--font-display);
  font-size: 2rem;
  font-weight: 800;
}

.project-placeholder strong {
  max-width: 260px;
  font-family: var(--font-display);
  font-size: clamp(1.3rem, 3vw, 2rem);
  letter-spacing: -0.04em;
}

.project-number {
  position: absolute;
  top: 14px;
  left: 14px;
  padding: 5px 9px;
  border: 1px solid rgba(255, 255, 255, 0.5);
  border-radius: 5px;
  color: white;
  background: rgba(32, 37, 34, 0.66);
  font-size: 0.7rem;
  font-weight: 600;
  backdrop-filter: blur(8px);
}

.project-content {
  padding: 20px 21px 22px;
}

.project-title-row {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
}

h3 {
  margin: 0;
  font-family: var(--font-display);
  font-size: 1.08rem;
  font-weight: 700;
  letter-spacing: -0.025em;
  line-height: 1.4;
}

.project-arrow {
  flex: 0 0 auto;
  color: var(--accent);
  font-size: 1.15rem;
}

.project-content > p {
  min-height: 48px;
  margin: 9px 0 16px;
  color: var(--muted);
  font-size: 0.83rem;
  line-height: 1.7;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  padding: 0;
  margin: 0;
  list-style: none;
}

.tech-stack li {
  padding: 5px 9px;
  border-radius: 5px;
  color: #56615a;
  background: var(--soft-surface);
  font-size: 0.68rem;
  font-weight: 600;
}

@media (max-width: 700px) {
  .section-heading {
    display: block;
  }

  .section-intro {
    margin-top: 14px;
  }

  .project-grid {
    gap: 16px;
  }

  .project-visual {
    height: clamp(150px, 36vw, 230px);
  }

  .project-content {
    padding: 16px;
  }
}

@media (max-width: 520px) {
  .project-grid {
    grid-template-columns: 1fr;
  }

  .project-visual {
    height: 220px;
  }

  .project-content > p {
    min-height: 0;
  }
}
</style>
