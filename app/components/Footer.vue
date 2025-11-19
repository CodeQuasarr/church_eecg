<script setup lang="ts">

</script>

<template>

  <footer class="footer">
    <div class="footer-container">
      <div class="footer-main">
        <div class="footer-brand">
          <div class="logo">
            <div class="logo-mark">
              <svg viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M20 4L20 36M12 12L28 12M12 20L28 20M12 28L28 28" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
                <circle cx="20" cy="20" r="18" stroke="currentColor" stroke-width="1"/>
              </svg>
            </div>
            <span class="logo-text">Sanctuaire</span>
          </div>
          <p class="brand-description">
            Une communauté de foi vivante dédiée à partager l'amour de Dieu avec tous ceux qui cherchent la paix et la spiritualité.
          </p>
        </div>

        <div class="footer-links">
          <div class="link-group">
            <h4>Navigation</h4>
            <a href="#accueil">Accueil</a>
            <a href="#apropos">Notre Histoire</a>
            <a href="#services">Services</a>
            <a href="#ministeres">Ministères</a>
            <a href="#contact">Contact</a>
          </div>

          <div class="link-group">
            <h4>Services</h4>
            <p>Dimanche: 10h00</p>
            <p>Mercredi: 19h00</p>
            <p>Vendredi: 18h30</p>
            <p>Samedi: 15h00</p>
          </div>

          <div class="link-group">
            <h4>Contact</h4>
            <p>123 Avenue de la Paix</p>
            <p>75001 Paris, France</p>
            <p>+33 1 23 45 67 89</p>
            <p>contact@sanctuaire.fr</p>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <div class="copyright">
          <p>&copy; 2025 Sanctuaire. Tous droits réservés.</p>
        </div>
        <div class="footer-verse">
          <p>"Je suis la lumière du monde" - Jean 8:12</p>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: var(--primary);
  color: white;
  padding: 80px 0 32px;
  position: relative;
}

.footer::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.1), transparent);
}

.footer-container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 48px;
}

.footer-main {
  display: grid;
  grid-template-columns: 1.2fr 1.8fr;
  gap: 80px;
  padding-bottom: 64px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  margin-bottom: 32px;
}

.footer-brand {
  max-width: 400px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 14px;
  margin-bottom: 20px;
}

.logo-mark {
  width: 42px;
  height: 42px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.logo-mark svg {
  width: 100%;
  height: 100%;
  stroke: var(--accent);
}

.logo-text {
  font-family: 'Cormorant Garamond', serif;
  font-size: 24px;
  font-weight: 600;
  color: white;
}

.brand-description {
  font-size: 15px;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.6);
}

.footer-links {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 48px;
}

.link-group h4 {
  font-size: 16px;
  font-weight: 600;
  color: white;
  margin-bottom: 20px;
}

.link-group a {
  display: block;
  font-size: 14px;
  color: rgba(255, 255, 255, 0.6);
  text-decoration: none;
  margin-bottom: 12px;
  transition: all 0.3s ease;
}

.link-group a:hover {
  color: var(--accent);
  padding-left: 6px;
}

.link-group p {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 12px;
}

.footer-bottom {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

.copyright p {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.5);
}

.footer-verse p {
  font-size: 14px;
  font-style: italic;
  color: var(--accent);
}

@media (max-width: 1024px) {
  .footer-container {
    padding: 0 32px;
  }

  .footer-main {
    grid-template-columns: 1fr;
    gap: 48px;
  }

  .footer-links {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .footer {
    padding: 60px 0 24px;
  }

  .footer-container {
    padding: 0 24px;
  }

  .footer-main {
    padding-bottom: 48px;
  }

  .footer-links {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .footer-bottom {
    flex-direction: column;
    text-align: center;
  }
}
</style>