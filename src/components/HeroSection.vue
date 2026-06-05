<template>
  <section id="hero" class="hero">
    <div class="hero-bg">
      <div class="gradient-orb orb-1"></div>
      <div class="gradient-orb orb-2"></div>
      <div class="gradient-orb orb-3"></div>
    </div>
    
    <div class="hero-content">
      <div class="hero-text" v-motion-slide-left>
        <div class="badge">
          <span class="badge-dot"></span>
          Available for opportunities
        </div>
        
        <h1 class="hero-title">
          Hi, I'm <span class="gradient-text">Hema R</span>
        </h1>
        
        <h2 class="hero-subtitle">
          Electronics & Communication Engineer
        </h2>
        
        <p class="hero-description">
          Aspiring engineer with a passion for innovation, problem-solving, and creating 
          impactful solutions. Specialized in AI, Web Development, and Data Visualization.
        </p>
        
        <div class="hero-buttons">
          <button class="btn-primary" @click="scrollToProjects">
            View Projects
            <ArrowRight class="icon" :size="18" />
          </button>
          <a href="https://github.com/Hema6363" target="_blank" class="btn-secondary">
            <Github :size="18" />
            GitHub
          </a>
        </div>

        <div class="hero-stats">
          <div class="stat">
            <span class="stat-number">8.2</span>
            <span class="stat-label">CGPA</span>
          </div>
          <div class="stat-divider"></div>
          <div class="stat">
            <span class="stat-number">5+</span>
            <span class="stat-label">Major Projects</span>
          </div>
          <div class="stat-divider"></div>
          <div class="stat">
            <span class="stat-number">5+</span>
            <span class="stat-label">Tech Stack</span>
          </div>
        </div>
      </div>
      
      <div class="hero-image" v-motion-slide-right>
        <div class="image-container">
          <div class="image-glow"></div>
          <div class="profile-image">
            <div class="placeholder-image">
              <img src="/profile1.jpeg" alt="Hema R" class="profile-img" />
            </div>
          </div>
          <div class="floating-card card-1">
            <Code :size="20" />
            <span>Developer</span>
          </div>
          <div class="floating-card card-2">
            <Cpu :size="20" />
            <span>Engineer</span>
          </div>
          <div class="floating-card card-3">
            <Brain :size="20" />
            <span>AI Enthusiast</span>
          </div>
        </div>
      </div>
    </div>

    <div class="scroll-indicator">
      <div class="mouse">
        <div class="wheel"></div>
      </div>
      <span>Scroll to explore</span>
    </div>
  </section>
</template>

<script setup>
import { ArrowRight, Github, Code, Cpu, Brain } from 'lucide-vue-next'

const scrollToProjects = () => {
  document.getElementById('projects').scrollIntoView({ behavior: 'smooth' })
}
</script>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
  padding: 100px 20px 50px;
}

.hero-bg {
  position: absolute;
  inset: 0;
  overflow: hidden;
}
.profile-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}

.gradient-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.5;
  animation: float 6s ease-in-out infinite;
}

.orb-1 {
  width: 400px;
  height: 400px;
  background: var(--primary);
  top: -100px;
  right: -100px;
  animation-delay: 0s;
}

.orb-2 {
  width: 300px;
  height: 300px;
  background: var(--secondary);
  bottom: -50px;
  left: -50px;
  animation-delay: 2s;
}

.orb-3 {
  width: 200px;
  height: 200px;
  background: var(--accent);
  top: 50%;
  left: 30%;
  animation-delay: 4s;
}

.hero-content {
  max-width: 1200px;
  width: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
  position: relative;
  z-index: 1;
}

.badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 50px;
  font-size: 0.875rem;
  color: var(--primary);
  margin-bottom: 1.5rem;
}

.badge-dot {
  width: 8px;
  height: 8px;
  background: #22c55e;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

.hero-title {
  font-size: 4rem;
  font-weight: 800;
  line-height: 1.1;
  margin-bottom: 1rem;
}

.hero-subtitle {
  font-size: 1.5rem;
  color: var(--gray);
  font-weight: 500;
  margin-bottom: 1.5rem;
}

.hero-description {
  font-size: 1.125rem;
  color: var(--gray);
  line-height: 1.7;
  margin-bottom: 2rem;
  max-width: 500px;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  margin-bottom: 3rem;
}

.hero-buttons .btn-secondary {
  display: flex;
  align-items: center;
  gap: 8px;
  text-decoration: none;
}

.icon {
  margin-left: 4px;
}

.hero-stats {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.stat {
  display: flex;
  flex-direction: column;
}

.stat-number {
  font-size: 2rem;
  font-weight: 700;
  color: var(--light);
}

.stat-label {
  font-size: 0.875rem;
  color: var(--gray);
}

.stat-divider {
  width: 1px;
  height: 40px;
  background: rgba(255, 255, 255, 0.1);
}

/* Hero Image */
.hero-image {
  display: flex;
  justify-content: center;
  align-items: center;
}

.image-container {
  position: relative;
  width: 400px;
  height: 400px;
}

.image-glow {
  position: absolute;
  inset: -20px;
  background: var(--gradient);
  border-radius: 50%;
  opacity: 0.3;
  filter: blur(40px);
  animation: pulse-glow 3s ease-in-out infinite;
}

.profile-image {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  overflow: hidden;
  border: 4px solid rgba(255, 255, 255, 0.1);
  position: relative;
  background: var(--dark);
  display: flex;
  align-items: center;
  justify-content: center;
}

.placeholder-image {
  width: 100%;
  height: 100%;
  background: var(--gradient);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 6rem;
  font-weight: 800;
  color: white;
}

.floating-card {
  position: absolute;
  background: var(--glass);
  backdrop-filter: blur(10px);
  padding: 12px 20px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  animation: float 3s ease-in-out infinite;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
}

.card-1 {
  top: 20px;
  right: -20px;
  animation-delay: 0s;
  color: var(--primary);
}

.card-2 {
  bottom: 80px;
  left: -30px;
  animation-delay: 1s;
  color: var(--secondary);
}

.card-3 {
  bottom: 20px;
  right: 20px;
  animation-delay: 2s;
  color: var(--accent);
}

.scroll-indicator {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  color: var(--gray);
  font-size: 0.875rem;
}

.mouse {
  width: 24px;
  height: 40px;
  border: 2px solid var(--gray);
  border-radius: 12px;
  position: relative;
}

.wheel {
  width: 4px;
  height: 8px;
  background: var(--gray);
  border-radius: 2px;
  position: absolute;
  top: 8px;
  left: 50%;
  transform: translateX(-50%);
  animation: scroll 1.5s infinite;
}

@keyframes scroll {
  0% { opacity: 1; transform: translateX(-50%) translateY(0); }
  100% { opacity: 0; transform: translateX(-50%) translateY(12px); }
}

@media (max-width: 968px) {
  .hero-content {
    grid-template-columns: 1fr;
    text-align: center;
    gap: 3rem;
  }

  .hero-title {
    font-size: 3rem;
  }

  .hero-description {
    margin-left: auto;
    margin-right: auto;
  }

  .hero-buttons {
    justify-content: center;
  }

  .hero-stats {
    justify-content: center;
  }

  .image-container {
    width: 300px;
    height: 300px;
  }

  .floating-card {
    display: none;
  }
}
</style>