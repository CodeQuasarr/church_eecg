<script setup lang="ts">

</script>

<template>
  <section class="services" id="services">
    <div class="services-container">
      <div class="services-header">
        <div class="section-tag">Nos Services</div>
        <h2 class="section-title">Rejoignez-Nous pour un Moment de Recueillement</h2>
      </div>

      <div class="services-grid">
        <div class="service-card primary">
          <div class="service-header">
            <div class="service-icon">
              <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="10"/>
                <path d="M12 6V12L16 14"/>
              </svg>
            </div>
            <div class="service-badge">Service Principal</div>
          </div>

          <h3>Culte du Dimanche</h3>
          <p class="service-time">10h00 - 12h30</p>
          <p class="service-description">Célébration, louange et enseignement pour toute la famille dans une atmosphère d'adoration contemporaine</p>
          <div class="service-features">
            <span>Louange en Direct</span>
            <span>Enseignement Biblique</span>
            <span>École du Dimanche</span>
          </div>

          <h3 class="pt-10">Culte du Vendredi</h3>
          <p class="service-time">18h00 - 20h00</p>
          <p class="service-description">Célébration, louange et enseignement pour toute la famille dans une atmosphère d'adoration contemporaine</p>
          <div class="service-features">
            <span>Louange en Direct</span>
            <span>Enseignement Biblique</span>
            <span>École du Dimanche</span>
          </div>
        </div>

        <div class="service-card">
          <div class="service-header">
            <div class="service-icon">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M12 2L12 22M17 7L7 17M7 7L17 17"/>
              </svg>
            </div>
          </div>
          <h3>Forte réunion de Prière</h3>
          <p class="service-time">Chaque matin 05h - 06h</p>
          <p class="service-description">Temps d'intercession et de prière collective pour nos besoins</p>
        </div>

        <div class="service-card">
          <div class="service-header">
            <div class="service-icon">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M17 21V19C17 16.7909 15.2091 15 13 15H5C2.79086 15 1 16.7909 1 19V21"/>
                <circle cx="9" cy="7" r="4"/>
                <path d="M23 21V19C23 16.7909 21.2091 15 19 15H17"/>
                <path d="M16 3.13C17.8395 3.59 19.3 5.23285 19.3 7.2C19.3 9.16715 17.8395 10.81 16 11.27"/>
              </svg>
            </div>
          </div>
          <h3>Groupe de Jeunes</h3>
          <p class="service-time">Samedi 14h00 & 18h30</p>
          <p class="service-description">Activités, échanges et croissance spirituelle pour les jeunes</p>
        </div>

        <div class="service-card">
          <div class="service-header">
            <div class="service-icon">
              <svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M4 19.5A2.5 2.5 0 016.5 17H20"/>
                <path d="M6.5 2H20V22H6.5A2.5 2.5 0 014 19.5V4.5A2.5 2.5 0 016.5 2Z"/>
                <path d="M8 7H16"/>
                <path d="M8 11H16"/>
              </svg>
            </div>
          </div>
          <h3>Étude Biblique</h3>
          <p class="service-time">Samedi 15h00</p>
          <p class="service-description">Approfondissement de la Parole en petits groupes</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.services {
  padding: 140px 0;
  background: #fafafa;
  position: relative;
}

.services-container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 48px;
}

.services-header {
  max-width: 700px;
  margin-bottom: 64px;
}

.section-tag {
  display: inline-block;
  padding: 6px 16px;
  background: rgba(61, 108, 186, 0.1);
  color: var(--secondary);
  border-radius: 100px;
  font-size: 13px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 24px;
}

.section-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(38px, 5vw, 56px);
  font-weight: 600;
  line-height: 1.2;
  color: var(--primary);
  letter-spacing: -0.5px;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.service-card {
  padding: 36px;
  background: white;
  border-radius: 16px;
  border: 1px solid rgba(0, 0, 0, 0.06);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
}

.service-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 4px;
  height: 0;
  background: var(--accent);
  border-radius: 16px 0 0 0;
  transition: height 0.3s ease;
}

.service-card:hover::before {
  height: 100%;
}

.service-card.primary {
  grid-row: span 2;
  background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
  color: white;
  border: none;
}

.service-card.primary::before {
  background: var(--accent);
}

.service-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 48px rgba(0, 0, 0, 0.08);
  border-color: rgba(61, 108, 186, 0.3);
}

.service-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 24px;
}

.service-icon {
  width: 64px;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.03);
  border-radius: 12px;
  color: var(--secondary);
  transition: all 0.3s ease;
}

.service-card.primary .service-icon {
  background: rgba(255, 255, 255, 0.1);
  color: var(--accent);
}

.service-card:hover .service-icon {
  background: var(--accent);
  color: white;
}

.service-card.primary:hover .service-icon {
  background: var(--accent);
  color: white;
}

.service-badge {
  padding: 4px 12px;
  background: var(--accent);
  color: white;
  border-radius: 6px;
  font-size: 11px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.service-card h3 {
  font-size: 24px;
  font-weight: 600;
  color: var(--primary);
  margin-bottom: 12px;
}

.service-card.primary h3 {
  color: white;
  font-size: 32px;
  margin-bottom: 16px;
}

.service-time {
  font-size: 15px;
  font-weight: 600;
  color: var(--accent);
  margin-bottom: 16px;
}

.service-description {
  font-size: 15px;
  line-height: 1.6;
  color: var(--text-light);
  margin-bottom: 24px;
}

.service-card.primary .service-description {
  color: rgba(255, 255, 255, 0.85);
  font-size: 16px;
  margin-bottom: 32px;
}

.service-features {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.service-features span {
  padding: 6px 14px;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 6px;
  font-size: 13px;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.9);
}

@media (max-width: 1024px) {
  .services {
    padding: 100px 0;
  }

  .services-container {
    padding: 0 32px;
  }

  .services-grid {
    grid-template-columns: 1fr;
  }

  .service-card.primary {
    grid-row: span 1;
  }
}

@media (max-width: 768px) {
  .services {
    padding: 80px 0;
  }

  .services-container {
    padding: 0 24px;
  }
}
</style>
