<script setup>
import Contact from './components/contact.vue'
import Experience from './components/experience.vue'
import SideBar from './components/sideBar.vue'
import Projects from './components/templateComponent.vue'
import HomeView from './views/HomeView.vue'
</script>

<template>
  <SideBar />
  <main>
    <HomeView />
    <Projects />
    <Experience />
    <Contact />
  </main>
  <footer class="site-footer">
    <a class="footer-mark" href="#home">Phille<span>.</span></a>
    <p>Designed and built with care.</p>
    <a href="#home">Back to top ↑</a>
  </footer>
</template>

<style>
main {
  width: min(100% - 48px, 1120px);
  margin: 0 auto;
}

.site-footer {
  width: min(100% - 48px, 1120px);
  margin: 0 auto;
  padding: 28px 0 36px;
  border-top: 1px solid var(--line);
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: var(--muted);
  font-size: 0.8rem;
}

.site-footer p {
  margin: 0;
}

.footer-mark {
  color: var(--ink);
  font-size: 1rem;
  font-weight: 750;
}

.footer-mark span {
  color: var(--accent);
}

.site-footer a:last-child {
  color: var(--ink);
}

@media (max-width: 600px) {
  main,
  .site-footer {
    width: min(100% - 36px, 1120px);
  }

  .site-footer {
    gap: 12px;
    flex-wrap: wrap;
  }

  .site-footer p {
    order: 1;
    width: 100%;
  }
}
</style>
