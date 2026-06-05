<template>
  <footer class="footer">
    <div class="footer-content">
      <div class="footer-brand">
        <span class="logo-text">Hema<span class="dot">.</span></span>
        <p>Electronics & Communication Engineer</p>
      </div>
      
      <div class="footer-links">
        <a href="#hero">Home</a>
        <a href="#about">About</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </div>
      
      <div class="footer-social">
        <a 
          v-for="social in socials" 
          :key="social.name"
          :href="social.url"
          target="_blank"
          :title="social.name"
        >
          <component :is="social.icon" :size="20" />
        </a>
      </div>
    </div>
    
    <!-- <div class="footer-bottom">
      <p>© {{ new Date().getFullYear() }} Hema R. All rights reserved.</p>
      <p class="made-with">Made with Vue.js & ❤️</p>
    </div> -->
  </footer>
</template>

<script setup>
import { Github, Linkedin, Code2, Mail } from 'lucide-vue-next'
import { markRaw } from 'vue'

const socials = [
  { name: 'GitHub', url: 'https://github.com/Hema6363', icon: markRaw(Github) },
  { name: 'LinkedIn', url: 'https://www.linkedin.com/in/hema-r-gowda-08b0142a7/', icon: markRaw(Linkedin) },
  { name: 'LeetCode', url: 'https://leetcode.com/u/HemaRgowda', icon: markRaw(Code2) },
  { name: 'Email', url: 'mailto:hemarangegowda2004@gmail.com', icon: markRaw(Mail) }
]
</script>

<style scoped>
.footer {
  padding: 4rem 20px 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 2rem;
  padding-bottom: 2rem;
}

.footer-brand .logo-text {
  font-size: 1.8rem;
  font-weight: 800;
  color: var(--light);
}

.dot {
  color: var(--secondary);
}

.footer-brand p {
  color: var(--gray);
  font-size: 0.9rem;
  margin-top: 0.5rem;
}

.footer-links {
  display: flex;
  gap: 2rem;
}

.footer-links a {
  color: var(--gray);
  text-decoration: none;
  transition: color 0.3s ease;
}

.footer-links a:hover {
  color: var(--light);
}

.footer-social {
  display: flex;
  gap: 1rem;
}

.footer-social a {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.05);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--gray);
  transition: all 0.3s ease;
}

.footer-social a:hover {
  background: var(--primary);
  color: white;
  transform: translateY(-3px);
}

.footer-bottom {
  max-width: 1200px;
  margin: 0 auto;
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
  color: var(--gray);
  font-size: 0.875rem;
}

.made-with {
  color: var(--primary);
}

@media (max-width: 768px) {
  .footer-content {
    flex-direction: column;
    text-align: center;
  }

  .footer-links {
    flex-wrap: wrap;
    justify-content: center;
  }

  .footer-bottom {
    flex-direction: column;
    text-align: center;
  }
}
</style>