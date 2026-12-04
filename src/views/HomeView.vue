<script setup>
import cssLogo from '../components/images/cssLogo.svg'
import htmlLogo from '../components/images/htmlLogo.png'
import jsLogo from '../components/images/jsLogo.png'
import vueLogo from '../components/images/vueLogo.png'

const skills = [
  { name: 'HTML', image: htmlLogo },
  { name: 'CSS', image: cssLogo },
  { name: 'JavaScript', image: jsLogo },
  { name: 'Vue', image: vueLogo },
  { name: 'React' },
  { name: 'Node.js' },
  { name: 'Git' },
  { name: 'Figma' },
]
</script>

<template>
  <section id="home" class="hero">
    <div class="hero-copy">
      <p class="eyebrow"><span class="availability-dot"></span> Based in Linköping, Sweden</p>
      <h1>Hi, I’m <span>Phille.</span><br />I build for the web and world</h1>
      <p class="hero-description">
        Web developer with a passion for useful websites and apps. Skilled in
        HTML, CSS, and JavaScript, with a focus on user experience and accessibility.
      </p>
      <div class="hero-actions">
        <a class="button button-primary" href="#work">Explore my work <span aria-hidden="true">↓</span></a>
        <a class="text-link" href="#contact">Let’s talk <span aria-hidden="true">↗</span></a>
      </div>
      <div class="hero-meta">
        <div class="portrait-frame">
          <img src="../components/images/profilePic.png" alt="Portrait of Phille" />
        </div>
        <div>
          <strong>Phille, 19</strong>
          <span>Frontend developer</span>
        </div>
      </div>
    </div>

    <aside class="hero-panel" aria-label="Profile and skills">
      <div class="panel-topline">
        <span>Currently learning & building</span>
        <span class="panel-spark" aria-hidden="true">✳</span>
      </div>
      <div class="skills-grid">
        <div v-for="skill in skills" :key="skill.name" class="skill-card">
          <img v-if="skill.image" :src="skill.image" :alt="`${skill.name} logo`" />
          <span v-else class="skill-letter" aria-hidden="true">{{ skill.name.charAt(0) }}</span>
          <span>{{ skill.name }}</span>
        </div>
      </div>
      <div class="panel-note">
        <span class="note-mark" aria-hidden="true">✦</span>
        <div>
          <strong>Curious by nature</strong>
          <p>
            Eager to contribute to innovative projects and collaborate with teams to deliver
            high-quality web solutions.
          </p>
        </div>
      </div>
      <span class="panel-index" aria-hidden="true">01 / 04</span>
    </aside>
  </section>
</template>

<style scoped>
.hero {
  min-height: min(760px, calc(100svh - 74px));
  padding: clamp(68px, 9vw, 118px) 0 clamp(76px, 10vw, 128px);
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(340px, 0.85fr);
  align-items: center;
  gap: clamp(50px, 8vw, 116px);
}

.hero-copy {
  max-width: 620px;
}

.eyebrow {
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 0 0 26px;
  color: var(--muted);
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.04em;
}

.availability-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #64a77b;
  box-shadow: 0 0 0 4px rgba(100, 167, 123, 0.14);
}

h1 {
  margin: 0;
  font-family: var(--font-display);
  font-size: clamp(3.35rem, 7.1vw, 6.35rem);
  font-weight: 700;
  letter-spacing: -0.075em;
  line-height: 1.02;
}

h1 span {
  color: var(--accent);
}

.hero-description {
  max-width: 510px;
  margin: 26px 0 0;
  color: var(--muted);
  font-size: clamp(0.98rem, 1.2vw, 1.08rem);
  line-height: 1.85;
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 28px;
  margin-top: 34px;
}

.button {
  display: inline-flex;
  min-height: 50px;
  align-items: center;
  justify-content: center;
  gap: 14px;
  padding: 0 20px;
  border-radius: 7px;
  font-size: 0.88rem;
  font-weight: 700;
  transition: transform 180ms ease, background 180ms ease;
}

.button:hover {
  transform: translateY(-2px);
}

.button-primary {
  color: white;
  background: var(--ink);
}

.button-primary:hover {
  background: var(--accent-dark);
}

.text-link {
  color: var(--ink);
  font-size: 0.88rem;
  font-weight: 700;
}

.text-link span {
  padding-left: 5px;
  color: var(--accent);
}

.hero-meta {
  display: flex;
  align-items: center;
  gap: 13px;
  margin-top: clamp(46px, 7vw, 78px);
}

.portrait-frame {
  width: 46px;
  height: 46px;
  overflow: hidden;
  border: 2px solid white;
  border-radius: 50%;
  background: var(--soft-surface);
  box-shadow: 0 0 0 1px var(--line);
}

.portrait-frame img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero-meta strong,
.hero-meta span {
  display: block;
}

.hero-meta strong {
  font-size: 0.85rem;
}

.hero-meta span {
  color: var(--muted);
  font-size: 0.77rem;
}

.hero-panel {
  position: relative;
  padding: clamp(22px, 3vw, 34px);
  overflow: hidden;
  border: 1px solid rgba(220, 225, 219, 0.8);
  border-radius: 16px;
  background:
    radial-gradient(ellipse at 100% 0%, rgba(200, 93, 67, 0.1), transparent 46%),
    var(--surface);
  box-shadow: 0 24px 70px rgba(39, 49, 42, 0.08);
}

.panel-topline {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: var(--muted);
  font-size: 0.76rem;
  font-weight: 600;
}

.panel-spark {
  color: var(--accent);
  font-size: 1.35rem;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 10px;
  margin-top: 24px;
}

.skill-card {
  min-height: 91px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border: 1px solid var(--line);
  border-radius: 9px;
  background: #fbfcfa;
  color: var(--ink);
  font-size: 0.7rem;
  font-weight: 600;
  transition: transform 180ms ease, border-color 180ms ease;
}

.skill-card:hover {
  transform: translateY(-3px);
  border-color: rgba(200, 93, 67, 0.5);
}

.skill-card img,
.skill-letter {
  width: 27px;
  height: 27px;
  object-fit: contain;
}

.skill-letter {
  display: grid;
  place-items: center;
  border-radius: 7px;
  color: var(--accent-dark);
  background: #f5e8e3;
  font-family: var(--font-display);
  font-size: 0.92rem;
  font-weight: 800;
}

.panel-note {
  display: flex;
  align-items: flex-start;
  gap: 13px;
  margin-top: 20px;
  padding: 17px 15px;
  border-radius: 9px;
  background: var(--soft-surface);
}

.note-mark {
  color: var(--accent);
  font-size: 1.1rem;
}

.panel-note strong {
  font-size: 0.79rem;
}

.panel-note p {
  margin: 4px 0 0;
  color: var(--muted);
  font-size: 0.73rem;
  line-height: 1.6;
}

.panel-index {
  position: absolute;
  right: 34px;
  bottom: 11px;
  color: #a7afa8;
  font-size: 0.62rem;
  letter-spacing: 0.12em;
}

@media (max-width: 800px) {
  .hero {
    min-height: auto;
    grid-template-columns: 1fr;
    gap: 48px;
    padding: 74px 0 88px;
  }

  .hero-panel {
    max-width: 560px;
  }
}

@media (max-width: 480px) {
  .hero {
    gap: 38px;
    padding-top: 62px;
  }

  h1 {
    font-size: clamp(3rem, 15vw, 4.1rem);
  }

  .hero-description {
    font-size: 0.94rem;
  }

  .hero-actions {
    gap: 18px;
  }

  .button {
    min-height: 46px;
    gap: 8px;
    padding: 0 13px;
    font-size: 0.8rem;
  }

  .text-link {
    font-size: 0.8rem;
  }

  .hero-panel {
    padding: 20px 16px 27px;
  }

  .skill-card {
    min-height: 78px;
  }
}
</style>
