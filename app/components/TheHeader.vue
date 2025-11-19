<script setup lang="ts">

const isScrolled = ref(false)
const menuOpen = ref(false)

const navLinks = [
  { href: '#accueil', label: 'Accueil' },
  { href: '#apropos', label: 'Notre Histoire' },
  { href: '#services', label: 'Services' },
  { href: '#affiches', label: 'Événements' },
  { href: '#ministeres', label: 'Ministères' },
  { href: '#contact', label: 'Contact' }
]

const handleScroll = () => {
  isScrolled.value = window.scrollY > 20
}

const toggleMenu = () => {
  menuOpen.value = !menuOpen.value
}

const closeMenu = () => {
  menuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})

</script>

<template>
  <div>

    <header class="header" :class="{ scrolled: isScrolled }">
      <div class="header-container">
        <NuxtLink to="/" class="logo">
          <div class="logo-mark">
            <svg viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M20 4L20 36M12 12L28 12M12 20L28 20M12 28L28 28" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
              <circle cx="20" cy="20" r="18" stroke="currentColor" stroke-width="1"/>
            </svg>
          </div>
          <span class="logo-text">Sanctuaire</span>
        </NuxtLink>

        <nav class="nav" :class="{ active: menuOpen }">
          <a href="#accueil" class="nav-link" @click="closeMenu">Accueil</a>
          <a href="#apropos" class="nav-link" @click="closeMenu">Notre Histoire</a>
          <a href="#services" class="nav-link" @click="closeMenu">Services</a>
          <a href="#affiches" class="nav-link" @click="closeMenu">Événements</a>
          <a href="#ministeres" class="nav-link" @click="closeMenu">Ministères</a>
          <a href="#contact" class="nav-link" @click="closeMenu">Contact</a>
          <NuxtLink to="/don" class="btn-donate" @click="closeMenu">Faire un Don</NuxtLink>
        </nav>

        <button class="menu-toggle" @click="toggleMenu" :class="{ active: menuOpen }">
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </header>
  </div>
</template>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  background: transparent;
  border-bottom: 1px solid transparent;
}

.header.scrolled {
  background: rgba(255, 255, 255, 0.98);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.03);
}

.header-container {
  max-width: 1440px;
  margin: 0 auto;
  padding: 0 48px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 90px;
  transition: height 0.4s ease;
}

.header.scrolled .header-container {
  height: 75px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 14px;
  text-decoration: none;
  position: relative;
  z-index: 10;
}

.logo-mark {
  width: 42px;
  height: 42px;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.logo-mark svg {
  width: 100%;
  height: 100%;
  stroke: var(--accent);
  transition: all 0.4s ease;
}

.logo:hover .logo-mark svg {
  transform: rotate(90deg);
}

.header.scrolled .logo-mark svg {
  stroke: var(--primary);
}

.logo-text {
  font-family: 'Cormorant Garamond', serif;
  font-size: 24px;
  font-weight: 600;
  letter-spacing: 0.5px;
  color: white;
  transition: color 0.4s ease;
}

.header.scrolled .logo-text {
  color: var(--primary);
}

.nav {
  display: flex;
  align-items: center;
  gap: 40px;
}

.nav-link {
  font-size: 15px;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.9);
  text-decoration: none;
  position: relative;
  letter-spacing: 0.3px;
  transition: all 0.3s ease;
}

.header.scrolled .nav-link {
  color: var(--text);
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -6px;
  left: 0;
  width: 0;
  height: 1px;
  background: var(--accent);
  transition: width 0.3s ease;
}

.nav-link:hover {
  color: var(--accent);
}

.nav-link:hover::after {
  width: 100%;
}

.btn-donate {
  padding: 10px 24px;
  background: var(--accent);
  color: white;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.3s ease;
  letter-spacing: 0.3px;
}

.btn-donate:hover {
  background: #d63437;
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(178, 35, 37, 0.4);
}

.menu-toggle {
  display: none;
  flex-direction: column;
  gap: 6px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 10px;
  z-index: 10;
}

.menu-toggle span {
  width: 26px;
  height: 2px;
  background: white;
  transition: all 0.3s ease;
  border-radius: 2px;
}

.header.scrolled .menu-toggle span {
  background: var(--primary);
}

.menu-toggle.active span:nth-child(1) {
  transform: rotate(45deg) translate(7px, 7px);
}

.menu-toggle.active span:nth-child(2) {
  opacity: 0;
}

.menu-toggle.active span:nth-child(3) {
  transform: rotate(-45deg) translate(7px, -7px);
}

@media (max-width: 1024px) {
  .header-container {
    padding: 0 32px;
  }

  .nav {
    gap: 32px;
  }
}

@media (max-width: 768px) {
  .header-container {
    padding: 0 24px;
    height: 70px;
  }

  .header.scrolled .header-container {
    height: 65px;
  }

  .menu-toggle {
    display: flex;
  }

  .nav {
    position: fixed;
    top: 70px;
    left: 0;
    right: 0;
    background: rgba(255, 255, 255, 0.98);
    backdrop-filter: blur(20px);
    flex-direction: column;
    padding: 40px 24px;
    gap: 24px;
    transform: translateY(-100%);
    opacity: 0;
    visibility: hidden;
    transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    border-bottom: 1px solid rgba(0, 0, 0, 0.05);
  }

  .nav.active {
    transform: translateY(0);
    opacity: 1;
    visibility: visible;
  }

  .nav-link {
    color: var(--text);
    font-size: 16px;
  }

  .btn-donate {
    width: 100%;
    text-align: center;
  }
}
</style>