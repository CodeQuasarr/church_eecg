<script setup lang="ts">

definePageMeta({
  layout: 'default',
  title: 'Sanctuaire - Accueil',
  meta: [
    {
      name: 'description',
      content: 'Bienvenue au Sanctuaire, une communauté de foi vivante dédiée à partager l\'amour de Dieu avec tous ceux qui cherchent la paix et la spiritualité.'
    },
    {
      name: 'keywords',
      content: 'église, sanctuaire, foi, spiritualité, communauté, services religieux, ministères, événements religieux, Paris'
    }
  ]
})


onMounted(() => {
  if (typeof window !== 'undefined') {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible')
        }
      })
    }, { threshold: 0.1 })

    document.querySelectorAll('[data-aos]').forEach(el => {
      observer.observe(el)
    })
  }
})

</script>

<template>
  <div>
    <section class="hero" id="accueil">
      <div class="hero-background">
        <div class="video-overlay"></div>
        <div class="gradient-mesh"></div>
      </div>

      <div class="hero-container">
        <div class="hero-content">
          <div class="hero-badge" data-aos="fade-down">
            <div class="badge-dot"></div>
            <span>Bienvenue au Sanctuaire</span>
          </div>

          <h1 class="hero-title" data-aos="fade-up" data-aos-delay="100">
            Un Lieu de Paix<br/>
            <span class="title-highlight">& de Spiritualité</span>
          </h1>

          <p class="hero-description" data-aos="fade-up" data-aos-delay="200">
            Rejoignez une communauté de foi où chacun trouve sa place dans un environnement d'amour, de soutien et de croissance spirituelle
          </p>

          <div class="hero-actions" data-aos="fade-up" data-aos-delay="300">
            <a href="#services" class="btn btn-primary">
              <span>Nos Services</span>
              <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
                <path d="M4 10H16M16 10L11 5M16 10L11 15" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </a>
            <a href="#contact" class="btn btn-secondary">
              <span>Nous Contacter</span>
            </a>
          </div>

          <div class="hero-stats" data-aos="fade-up" data-aos-delay="400">
            <div class="stat">
              <div class="stat-number">30+</div>
              <div class="stat-label">Années d'Existence</div>
            </div>
            <div class="stat-divider"></div>
            <div class="stat">
              <div class="stat-number">800+</div>
              <div class="stat-label">Fidèles</div>
            </div>
            <div class="stat-divider"></div>
            <div class="stat">
              <div class="stat-number">15</div>
              <div class="stat-label">Ministères Actifs</div>
            </div>
          </div>
        </div>
      </div>

      <div class="scroll-indicator">
        <span>Découvrir</span>
        <div class="scroll-line"></div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  background: var(--primary);
}

.hero-background {
  position: absolute;
  inset: 0;
  background: linear-gradient(165deg, #2b0c5a 0%, #3d6cba 100%);
}

.video-overlay {
  position: absolute;
  inset: 0;
  background:
      radial-gradient(circle at 20% 30%, rgba(178, 35, 37, 0.15) 0%, transparent 50%),
      radial-gradient(circle at 80% 70%, rgba(61, 108, 186, 0.2) 0%, transparent 50%);
  opacity: 0.6;
}

.gradient-mesh {
  position: absolute;
  inset: 0;
  background-image:
      repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(255, 255, 255, 0.01) 2px, rgba(255, 255, 255, 0.01) 4px),
      repeating-linear-gradient(90deg, transparent, transparent 2px, rgba(255, 255, 255, 0.01) 2px, rgba(255, 255, 255, 0.01) 4px);
  opacity: 0.3;
}

.hero-container {
  max-width: 1440px;
  width: 100%;
  margin: 0 auto;
  padding: 120px 48px 80px;
  position: relative;
  z-index: 2;
}

.hero-content {
  max-width: 800px;
}

[data-aos] {
  opacity: 0;
  transform: translateY(30px);
  transition: all 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

[data-aos].visible {
  opacity: 1;
  transform: translateY(0);
}

[data-aos="fade-down"] {
  transform: translateY(-30px);
}

[data-aos="fade-down"].visible {
  transform: translateY(0);
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 8px 20px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 100px;
  backdrop-filter: blur(10px);
  margin-bottom: 32px;
  font-size: 14px;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.9);
  letter-spacing: 0.5px;
}

.badge-dot {
  width: 8px;
  height: 8px;
  background: var(--accent);
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.6;
    transform: scale(1.2);
  }
}

.hero-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(48px, 8vw, 92px);
  font-weight: 600;
  line-height: 1.1;
  color: white;
  margin-bottom: 32px;
  letter-spacing: -1px;
}

.title-highlight {
  display: block;
  background: linear-gradient(135deg, #b22325 0%, #ff6b6d 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 700;
}

.hero-description {
  font-size: clamp(17px, 2vw, 20px);
  line-height: 1.8;
  color: rgba(255, 255, 255, 0.7);
  margin-bottom: 48px;
  max-width: 650px;
  font-weight: 400;
}

.hero-actions {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
  margin-bottom: 80px;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 16px 32px;
  border-radius: 8px;
  font-size: 15px;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  letter-spacing: 0.3px;
  position: relative;
  overflow: hidden;
}

.btn::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
  transform: translateX(-100%);
  transition: transform 0.6s;
}

.btn:hover::before {
  transform: translateX(100%);
}

.btn-primary {
  background: var(--accent);
  color: white;
  box-shadow: 0 4px 20px rgba(178, 35, 37, 0.3);
}

.btn-primary:hover {
  background: #d63437;
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(178, 35, 37, 0.45);
}

.btn-secondary {
  background: rgba(255, 255, 255, 0.05);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(10px);
}

.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
}

.hero-stats {
  display: flex;
  align-items: center;
  gap: 48px;
  padding: 32px 0;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.stat-number {
  font-size: 36px;
  font-weight: 700;
  color: var(--accent);
  line-height: 1;
  font-family: 'Cormorant Garamond', serif;
}

.stat-label {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.6);
  text-transform: uppercase;
  letter-spacing: 1px;
  font-weight: 500;
}

.stat-divider {
  width: 1px;
  height: 40px;
  background: rgba(255, 255, 255, 0.1);
}

.scroll-indicator {
  position: absolute;
  bottom: 48px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  color: rgba(255, 255, 255, 0.5);
  font-size: 12px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 1.5px;
  z-index: 2;
}

.scroll-line {
  width: 1px;
  height: 60px;
  background: linear-gradient(to bottom, rgba(255, 255, 255, 0.5), transparent);
  position: relative;
  overflow: hidden;
}

.scroll-line::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 30px;
  background: var(--accent);
  animation: scrollDown 2s infinite;
}

@keyframes scrollDown {
  0% {
    transform: translateY(-100%);
    opacity: 0;
  }
  50% {
    opacity: 1;
  }
  100% {
    transform: translateY(200%);
    opacity: 0;
  }
}

@media (max-width: 768px) {
  .hero-container {
    padding: 100px 24px 60px;
  }

  .hero-title {
    margin-bottom: 24px;
  }

  .hero-description {
    margin-bottom: 32px;
  }

  .hero-actions {
    flex-direction: column;
    margin-bottom: 60px;
  }

  .btn {
    width: 100%;
    justify-content: center;
  }

  .hero-stats {
    flex-wrap: wrap;
    gap: 32px;
  }

  .stat-divider {
    display: none;
  }

  .scroll-indicator {
    display: none;
  }
}
</style>