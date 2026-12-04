<template>
  <header class="site-header">
    <nav class="navigation" aria-label="Main navigation">
      <a class="brand" href="#home" aria-label="Phille, home">PHILLE<span>.</span></a>
      <div class="nav-links">
        <a href="#work">Projects</a>
        <a href="#experience">Experience</a>
        <a class="nav-contact" href="#contact">Let’s talk <span aria-hidden="true">↗</span></a>
      </div>
    </nav>
  </header>
</template>

<style scoped>
.site-header {
  position: sticky;
  z-index: 10;
  top: 0;
  border-bottom: 1px solid rgba(220, 225, 219, 0.8);
  background: rgba(247, 248, 245, 0.9);
  backdrop-filter: blur(16px);
}

.navigation {
  width: min(100% - 48px, 1120px);
  height: 74px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand {
  font-family: var(--font-display);
  font-size: 1.05rem;
  font-weight: 800;
  letter-spacing: 0.12em;
}

.brand span {
  color: var(--accent);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: clamp(20px, 4vw, 48px);
  color: var(--muted);
  font-size: 0.88rem;
  font-weight: 600;
}

.nav-links a {
  transition: color 180ms ease;
}

.nav-links a:hover {
  color: var(--ink);
}

.nav-links .nav-contact {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  color: var(--accent-dark);
}

@media (max-width: 600px) {
  .navigation {
    width: min(100% - 36px, 1120px);
    height: 66px;
  }

  .nav-links {
    gap: clamp(12px, 4vw, 20px);
    font-size: 0.76rem;
  }

  .nav-links a:nth-child(2) {
    display: none;
  }
}
</style>
