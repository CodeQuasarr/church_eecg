<script setup lang="ts">

</script>

<template>
  <section class="about" id="apropos">
    <div class="about-container">
      <div class="about-grid">
        <div class="about-content">
          <div class="section-tag">Notre Histoire</div>
          <h2 class="section-title">
            Une Communauté<br/>
            Fondée sur la Foi
          </h2>
          <div class="section-description">
            <p>
              Depuis plus de trois décennies, le Sanctuaire se dresse comme un phare de foi et d'espérance dans notre communauté. Notre mission est de créer un espace où chacun peut approfondir sa relation avec Dieu, grandir spirituellement et servir avec passion.
            </p>
            <p>
              Nous croyons en l'importance d'une foi vivante, ancrée dans l'Évangile et exprimée à travers l'amour, le service et la communauté. Chaque personne qui franchit nos portes est accueillie avec chaleur et respect, quelle que soit son histoire.
            </p>
          </div>

          <div class="features-grid">
            <div class="feature-card">
              <div class="feature-icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M12 2L2 7L12 12L22 7L12 2Z"/>
                  <path d="M2 17L12 22L22 17"/>
                  <path d="M2 12L12 17L22 12"/>
                </svg>
              </div>
              <h3>Enseignement Biblique</h3>
              <p>Messages ancrés dans les Écritures pour nourrir votre foi</p>
            </div>

            <div class="feature-card">
              <div class="feature-icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <circle cx="12" cy="12" r="10"/>
                  <path d="M12 6V12L16 14"/>
                </svg>
              </div>
              <h3>Adoration Vivante</h3>
              <p>Moments authentiques de louange et de communion</p>
            </div>

            <div class="feature-card">
              <div class="feature-icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M17 21V19C17 17.9391 16.5786 16.9217 15.8284 16.1716C15.0783 15.4214 14.0609 15 13 15H5C3.93913 15 2.92172 15.4214 2.17157 16.1716C1.42143 16.9217 1 17.9391 1 19V21"/>
                  <circle cx="9" cy="7" r="4"/>
                  <path d="M23 21V19C22.9993 18.1137 22.7044 17.2528 22.1614 16.5523C21.6184 15.8519 20.8581 15.3516 20 15.13"/>
                  <path d="M16 3.13C16.8604 3.3503 17.623 3.8507 18.1676 4.55231C18.7122 5.25392 19.0078 6.11683 19.0078 7.005C19.0078 7.89317 18.7122 8.75608 18.1676 9.45769C17.623 10.1593 16.8604 10.6597 16 10.88"/>
                </svg>
              </div>
              <h3>Communauté Solidaire</h3>
              <p>Un réseau de soutien et d'entraide</p>
            </div>

            <div class="feature-card">
              <div class="feature-icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                  <path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z"/>
                </svg>
              </div>
              <h3>Croissance Spirituelle</h3>
              <p>Programmes pour tous les âges et étapes de vie</p>
            </div>
          </div>
        </div>

        <div class="about-visual">
          <div class="visual-card">
            <div class="visual-placeholder">
              <svg width="120" height="120" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="0.5">
                <circle cx="12" cy="12" r="10"/>
                <path d="M12 6V12L16 14"/>
              </svg>
              <p>Image de la communauté</p>
            </div>
          </div>

          <div class="stats-card">
            <div class="stat-item">
              <div class="stat-value">30+</div>
              <div class="stat-text">Années d'Histoire</div>
            </div>
            <div class="stat-item">
              <div class="stat-value">800+</div>
              <div class="stat-text">Membres Actifs</div>
            </div>
            <div class="stat-item">
              <div class="stat-value">15</div>
              <div class="stat-text">Ministères</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  padding: 140px 0;
  background: white;
  position: relative;
}

.about-container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 48px;
}

.about-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 80px;
  align-items: start;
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
  margin-bottom: 32px;
  letter-spacing: -0.5px;
}

.section-description {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin-bottom: 48px;
}

.section-description p {
  font-size: 17px;
  line-height: 1.8;
  color: var(--text-light);
  font-weight: 400;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
}

.feature-card {
  padding: 28px;
  background: #fafafa;
  border-radius: 12px;
  border: 1px solid rgba(0, 0, 0, 0.04);
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.feature-card:hover {
  background: white;
  border-color: rgba(61, 108, 186, 0.3);
  transform: translateY(-4px);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.06);
}

.feature-icon {
  width: 52px;
  height: 52px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: white;
  border-radius: 10px;
  margin-bottom: 20px;
  color: var(--secondary);
  border: 1px solid rgba(0, 0, 0, 0.04);
  transition: all 0.3s ease;
}

.feature-card:hover .feature-icon {
  background: var(--accent);
  color: white;
  border-color: var(--accent);
}

.feature-card h3 {
  font-size: 18px;
  font-weight: 600;
  color: var(--primary);
  margin-bottom: 8px;
}

.feature-card p {
  font-size: 14px;
  line-height: 1.6;
  color: var(--text-muted);
}

.about-visual {
  display: flex;
  flex-direction: column;
  gap: 24px;
  position: sticky;
  top: 120px;
}

.visual-card {
  background: #fafafa;
  border-radius: 16px;
  padding: 48px;
  border: 1px solid rgba(0, 0, 0, 0.04);
  aspect-ratio: 4/3;
  display: flex;
  align-items: center;
  justify-content: center;
}

.visual-placeholder {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 20px;
  opacity: 0.3;
}

.visual-placeholder svg {
  color: var(--secondary);
}

.visual-placeholder p {
  font-size: 14px;
  color: var(--text-muted);
  font-weight: 500;
}

.stats-card {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  background: var(--primary);
  border-radius: 16px;
  padding: 32px;
}

.stat-item {
  text-align: center;
}

.stat-value {
  font-family: 'Cormorant Garamond', serif;
  font-size: 40px;
  font-weight: 700;
  color: var(--accent);
  line-height: 1;
  margin-bottom: 8px;
}

.stat-text {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.7);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  font-weight: 500;
}

@media (max-width: 1024px) {
  .about {
    padding: 100px 0;
  }

  .about-container {
    padding: 0 32px;
  }

  .about-grid {
    grid-template-columns: 1fr;
    gap: 60px;
  }

  .about-visual {
    position: static;
  }

  .features-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .about {
    padding: 80px 0;
  }

  .about-container {
    padding: 0 24px;
  }

  .stats-card {
    grid-template-columns: 1fr;
    gap: 20px;
  }

  .visual-card {
    padding: 32px;
  }
}
</style>