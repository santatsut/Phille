<script setup>
import experiences from './data/experiences.json'
</script>

<template>
  <section id="experience" class="experience-section">
    <div class="section-heading">
      <div>
        <p class="eyebrow">The path so far</p>
        <h2>Experience<span>.</span></h2>
      </div>
      <p class="section-intro">A look at the roles and projects that have shaped my journey.</p>
    </div>

    <div class="experience-list">
      <article
        v-for="experience in experiences"
        :key="experience.id"
        class="experience-card"
      >
        <div class="experience-year">{{ experience.year }}</div>
        <div class="experience-details">
          <h3>{{ experience.role }} <span>at {{ experience.company }}</span></h3>
          <ul>
            <li v-for="detail in experience.details" :key="detail">{{ detail }}</li>
          </ul>
        </div>
        <span class="experience-mark" aria-hidden="true">↗</span>
      </article>
    </div>
  </section>
</template>

<style scoped>
.experience-section {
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

.experience-list {
  border-top: 1px solid var(--line);
}

.experience-card {
  display: grid;
  grid-template-columns: minmax(125px, 0.65fr) minmax(0, 2fr) 24px;
  gap: clamp(20px, 4vw, 48px);
  padding: 28px 4px;
  border-bottom: 1px solid var(--line);
  transition: padding 200ms ease, background 200ms ease;
}

.experience-card:hover {
  padding-right: 12px;
  padding-left: 12px;
  background: rgba(255, 255, 255, 0.52);
}

.experience-year {
  padding-top: 5px;
  color: var(--accent-dark);
  font-size: 0.8rem;
  font-weight: 700;
}

.experience-details h3 {
  margin: 0;
  font-family: var(--font-display);
  font-size: 1.16rem;
  font-weight: 700;
  letter-spacing: -0.03em;
}

.experience-details h3 span {
  color: var(--muted);
  font-weight: 500;
}

.experience-details ul {
  display: grid;
  gap: 8px;
  padding: 0;
  margin: 16px 0 0;
  color: var(--muted);
  font-size: 0.85rem;
  line-height: 1.7;
  list-style: none;
}

.experience-details li {
  position: relative;
  padding-left: 16px;
}

.experience-details li::before {
  position: absolute;
  top: 0.72em;
  left: 0;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: #98a39a;
  content: '';
}

.experience-mark {
  color: #a4ada5;
  font-size: 1rem;
  transition: color 180ms ease, transform 180ms ease;
}

.experience-card:hover .experience-mark {
  transform: translate(2px, -2px);
  color: var(--accent);
}

@media (max-width: 650px) {
  .section-heading {
    display: block;
  }

  .section-intro {
    margin-top: 14px;
  }

  .experience-card {
    grid-template-columns: 1fr 20px;
    gap: 8px 18px;
    padding: 22px 2px;
  }

  .experience-year {
    grid-column: 1;
    grid-row: 1;
  }

  .experience-details {
    grid-column: 1;
    grid-row: 2;
  }

  .experience-mark {
    grid-column: 2;
    grid-row: 1;
  }

  .experience-details h3 {
    font-size: 1.03rem;
  }
}
</style>
